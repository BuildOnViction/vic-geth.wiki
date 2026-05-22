## Architecture

### Master Overview — How Everything Connects

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           VIC-GETH NODE ARCHITECTURE                                 │
│                                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐ │
│  │                        INITIALIZATION (Flow 1)                                  │ │
│  │  eth.New() → posv engine + miner + txpool.IsSigner + hooks wiring              │ │
│  └──────────────────────────────────┬──────────────────────────────────────────────┘ │
│                                     │                                                │
│  ┌──────────────────────────────────▼──────────────────────────────────────────────┐ │
│  │                     TRANSACTION LAYER (Flows 3, 4, 5)                           │ │
│  │                                                                                 │ │
│  │  User Txs ──────────┐                                                          │ │
│  │  VRC25 Txs (Flow 4)─┤──► TxPool (Flow 3) ──► pending map ──► NewTxsEvent      │ │
│  │  Special Txs (Flow 5)┘   │ validate         │ promote      │                   │ │
│  │                           │ gas bypass       │ fast-track    │                   │ │
│  │                           │ IsSigner check   │ for specials  │                   │ │
│  └───────────────────────────┼─────────────────┼──────────────┼────────────────────┘ │
│                              │                  │              │                      │
│  ┌───────────────────────────┼──────────────────┼──────────────▼────────────────────┐ │
│  │                     MINING LAYER (Flow 2)    │              │                    │ │
│  │                                              │              │                    │ │
│  │  chainHeadEvent / timer ──► commitNewWork    │    BROADCAST LAYER (Flow 6)      │ │
│  │    │                          │              │              │                    │ │
│  │    │  turnCheck (POSV)        ▼              │    txBroadcastLoop()             │ │
│  │    │  ├─ IsMyTurn?      fetch pending ◄──────┘      │                           │ │
│  │    │  └─ Hop delay      │                           ▼                           │ │
│  │    │                    ▼                    BroadcastTransactions               │ │
│  │    │  commitSpecialTxs FIRST                 (√peers propagate + announce)      │ │
│  │    │  commitTransactions (local → remote)                                       │ │
│  │    │  FinalizeAndAssemble → Seal                                                │ │
│  │    │         │                                                                  │ │
│  │    │         ▼                                                                  │ │
│  │    │  resultLoop: selfAttest? → write/broadcast ──► minedBroadcastLoop()       │ │
│  │    │         │                                       BroadcastBlock              │ │
│  │    │         └─ signHook (Flow 5) ──► creates BlockSigner + Randomize txs       │ │
│  └────┼─────────────────────────────────────────────────────────────────────────────┘ │
│       │                                                                              │
│  ┌────▼─────────────────────────────────────────────────────────────────────────────┐ │
│  │                     P2P IMPORT LAYER (Flow 7)                                    │ │
│  │                                                                                  │ │
│  │  Peer block ──► Fetcher.importBlock()                                           │ │
│  │    ├─ waitAndVerify (future block retry)                                        │ │
│  │    ├─ M2 attestation hook (sign if assigned)                                    │ │
│  │    ├─ insertChain → chainHeadEvent ──► triggers mining (Flow 2)                 │ │
│  │    └─ signHook (Flow 5) ──► submit BlockSigner + Randomize txs                 │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                      │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐ │
│  │                     EPOCH GOVERNANCE (Flows 8, 9)                                │ │
│  │                                                                                  │ │
│  │  Every 900 blocks:                                                              │ │
│  │    ├─ Penalty check (Flow 8): count blocks mined → penalize inactive nodes     │ │
│  │    ├─ Comeback check: scan xsign txs → unpenalize active signers                 │ │
│  │    └─ Randomize (Flow 9): decrypt secrets → seed M2 shuffle for next epoch      │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### Flow Relationships

```
Flow 1 (Init) ─────────► wires all hooks + callbacks
       │
       ├──► Flow 3 (TxPool) ◄── receives txs from:
       │        │                  ├─ User/RPC (normal + VRC25)
       │        │                  ├─ P2P relay (remote txs)
       │        │                  └─ Flow 5 (sign/randomize hooks)
       │        │
       │        ├──► Flow 4 (VRC25) — special validation path within pool
       │        │
       │        └──► feeds into Flow 2 (Mining) — pending txs for block building
       │
       ├──► Flow 2 (Mining) ─── produces sealed blocks
       │        │                  ├─ triggers Flow 6 (broadcast block)
       │        │                  └─ triggers Flow 5 (sign own block)
       │        │
       │        └──► Flow 6 (Broadcast) — propagates txs + blocks to peers
       │
       ├──► Flow 7 (P2P Import) ── receives blocks from peers
       │        │                     ├─ M2 attestation (double validation)
       │        │                     ├─ chainHeadEvent → re-triggers Flow 2
       │        │                     └─ triggers Flow 5 (sign imported block)
       │
       └──► Flows 8+9 (Epoch) ── at epoch boundaries
                ├─ Flow 8 (Penalty) — enforced during engine.Prepare()
                └─ Flow 9 (Randomize) — triggered by Flow 5 after each sign
```

---

### Flow 1: Miner Start → First Block

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ eth.New() [eth/backend.go]                                                       │
│                                                                                  │
│ 1. posv.New(config, db) → engine                                                │
│ 2. miner.New(config, chainConfig, engine, eth, mux) → miner                    │
│    └─ newWorker() → spawns 4 goroutines:                                        │
│       ├─ mainLoop()      — processes newWorkCh, chainSideCh, txsCh              │
│       ├─ newWorkLoop()   — timer + event → sends to newWorkCh                   │
│       ├─ taskLoop()      — receives tasks → engine.Seal()                       │
│       └─ resultLoop()    — receives sealed blocks → write/broadcast             │
│                                                                                  │
│ 3. setupPosvFetcherHook()                                                       │
│    ├─ fetcher.SetPOSVAppendAttestorHook(posvPropagatedBlockAppendAttestor)      │
│    └─ fetcher.SetPOSVSignBlockHook(posvPropagatedBlockSignHook)                 │
│                                                                                  │
│ 4. setupPosvMinerHook()                                                         │
│    ├─ miner.SetPosvSelfAttestHook(posvMinedBlockSelfAttest)                     │
│    └─ miner.SetPosvSignBlockHook(posvPropagatedBlockSignHook)                   │
│                                                                                  │
│ 5. miner.Start() → startCh ← struct{}{}                                        │
│    └─ newWorkLoop receives startCh → commit(false, commitInterruptNewHead)      │
│       └─ newWorkCh ← &newWorkReq{interrupt, noempty, timestamp}                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### Flow 2: New Chain Head → commitNewWork (Block Building)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ newWorkLoop [miner/worker.go:354]                                                │
│                                                                                  │
│ Triggers:                                                                        │
│   • chainHeadCh ← core.ChainHeadEvent     (new block imported)                  │
│   • startCh ← struct{}{}                   (miner started)                       │
│   • timer.C                                (recommit interval, default 3s)       │
│                                                                                  │
│ On trigger:                                                                      │
│   interrupt old work → newWorkCh ← newWorkReq                                   │
│                                                                                  │
│ POSV special: timer.C → always commit (out-of-turn retry)                       │
│ Non-POSV:    timer.C → only commit if newTxs > 0                                │
└──────────────────────────────────────┬──────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ mainLoop [miner/worker.go:452]                                                   │
│                                                                                  │
│ case req := <-w.newWorkCh:                                                      │
│     w.commitNewWork(req.interrupt, req.noempty, req.timestamp)                   │
└──────────────────────────────────────┬──────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ commitNewWork [miner/worker.go:949]                                              │
│                                                                                  │
│ isPosv := w.chainConfig.Posv != nil                                             │
│                                                                                  │
│ ┌─── POSV Guards (only when isPosv) ────────────────────────────────────────┐   │
│ │                                                                            │   │
│ │  1. Dedup: posvLastParentCommitHash == parent.Hash()? → return            │   │
│ │                                                                            │   │
│ │  2. turnCommitNewWorkWithPosv(parent.Header())  [worker_posv.go:28]       │   │
│ │     ├─ !isRunning() → return true (update pending state only)             │   │
│ │     ├─ engine.(*posv.Posv).IsMyTurn(coinbase, parent, validators)         │   │
│ │     │   └─ returns (inTurn, myIdx, parentIdx, nValidators, err)           │   │
│ │     ├─ IF inTurn → return true (seal immediately)                         │   │
│ │     └─ IF !inTurn:                                                        │   │
│ │         ├─ Hop(nValidators, parentIdx, myIdx) → h (ring distance)         │   │
│ │         ├─ gap = posvWaitPeriod(10s) * h                                  │   │
│ │         ├─ Near epoch? gap = posvWaitPeriodCheckpoint(20s) * h             │   │
│ │         ├─ waited = time.Since(parentHeader.Time)                         │   │
│ │         └─ gap > waited? → return false (wait more, timer will retry)     │   │
│ │                                                                            │   │
│ └────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  3. Build header:                                                               │
│     ├─ GasLimit: isPosv ? VictionGasLimit(fixed) : CalcGasLimit(dynamic)        │
│     ├─ Coinbase: w.coinbase (if running)                                        │
│     └─ engine.Prepare(chain, header)                                            │
│         └─ Sets: Difficulty, Extra(validators on epoch), Posv(position)          │
│                                                                                  │
│  4. makeCurrent(parent, header) → create environment (state, signer, etc.)      │
│                                                                                  │
│  5. Fork state mutations (isPosv only):                                         │
│     ├─ TIPSigning fork: DeleteAddress(BlockSigner contract)                     │
│     ├─ Atlas fork: ApplyVIPVRC25Upgrade                                         │
│     └─ Saigon fork: ApplySaigonHardFork                                        │
│                                                                                  │
│  6. Uncle processing (!isPosv only):                                            │
│     ├─ commitUncles(localUncles), commitUncles(remoteUncles)                    │
│     └─ Empty block pre-commit (sealing in advance)                              │
│                                                                                  │
│  7. Epoch block guard (isPosv): number%epoch==0 → commit + return (no txs)      │
│                                                                                  │
│  8. Fetch pending txs from TxPool                                               │
│                                                                                  │
│  9. Special txs (isPosv only):  [worker_posv.go:101]                            │
│     ├─ GetCheckpointHeader → ExtractValidators → signers map                    │
│     ├─ ExtractSpecialTransactionsForPosv(signer, pending, signers)              │
│     └─ commitSpecialTransactions(specialTxs, coinbase, nil)                     │
│         ├─ Validate BlockSigner: payload length, block number range             │
│         ├─ Validate nonce == state nonce                                        │
│         └─ commitTransaction → core.ApplyTransaction                            │
│                                                                                  │
│ 10. Commit normal txs: local → remote (TransactionsByPriceAndNonce)             │
│                                                                                  │
│ 11. w.commit(uncles, fullTaskHook, true, tstart) → FinalizeAndAssemble          │
│     └─ taskCh ← &task{receipts, state, block}                                  │
│        └─ posvLastParentCommitHash.Store(block.ParentHash())                    │
└──────────────────────────────────────┬──────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ taskLoop [miner/worker.go:554]                                                   │
│                                                                                  │
│ case task := <-w.taskCh:                                                        │
│   ├─ Reject duplicate sealHash                                                  │
│   ├─ Interrupt previous sealing                                                 │
│   └─ engine.Seal(chain, block, resultCh, stopCh)                                │
│       └─ Sign Extra[len-65:] with validator key (secp256k1)                     │
│          sealed block → resultCh                                                │
└──────────────────────────────────────┬──────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ resultLoop [miner/worker.go:601]                                                 │
│                                                                                  │
│ case block := <-w.resultCh:                                                     │
│                                                                                  │
│   ┌─ Step 1: Self-attest (M1==M2?) ────────────────────────────────────────┐    │
│   │  posvSelfAttestHook(block):                                             │    │
│   │    ├─ Recover creator from seal                                         │    │
│   │    ├─ creator != etherbase? → skip (propagated path will handle)        │    │
│   │    ├─ GetCreatorAttestorPairs → pairs[creator] == eb?                   │    │
│   │    ├─ YES → sign PosvRLP(header) → header.Attestor = sig(65B)          │    │
│   │    │        block = block.WithSeal(newHeader), hash changes             │    │
│   │    └─ NO → block unchanged, posvSelfAttested = false                    │    │
│   └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│   ┌─ Step 2: M1-only guard ────────────────────────────────────────────────┐    │
│   │  IF Posv != nil && block.Number >= epoch && !posvSelfAttested:          │    │
│   │    ├─ broadcast (NewMinedBlockEvent) — P2P to M2                        │    │
│   │    ├─ posvSignBlockHook(block) — submit vote tx                         │    │
│   │    └─ continue (DO NOT write to local chain)                            │    │
│   │                                                                         │    │
│   │  WHY? Block hash will change when M2 attests. Writing M1-only          │    │
│   │  block would cause forced reorg when attested block arrives.            │    │
│   └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│   ┌─ Step 3: Full write (self-attested or pre-epoch) ──────────────────────┐    │
│   │  ├─ WriteBlockWithState(block, receipts, logs, state)                   │    │
│   │  ├─ broadcast (NewMinedBlockEvent)                                      │    │
│   │  ├─ unconfirmed.Insert(block.Number, block.Hash, creator)               │    │
│   │  └─ posvSignBlockHook(block) — submit vote tx                           │    │
│   └─────────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### Flow 3: Transaction Pool — Admission & Special Handling

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ BlockFetcher.importBlock() [eth/fetcher/block_fetcher.go]                        │
│                                                                                  │
│  1. Parent check:                                                               │
│     ├─ parent = getBlock(block.ParentHash())                                    │
│     ├─ nil && posvHook? → sleep(150ms) → retry                                 │
│     └─ still nil → abort (orphan)                                               │
│                                                                                  │
│  2. waitAndVerify(block):                                                       │
│     ├─ nil error → OK                                                           │
│     ├─ ErrFutureBlock → sleep(until block.Time) → retry (max 3x)               │
│     ├─ ErrNoValidatorSignature → needHook = true                                │
│     └─ other error → drop peer                                                  │
│                                                                                  │
│  3. Attestor hook check:                                                        │
│     IF (needHook OR Attestor empty) AND posvAppendAttestorHook != nil:          │
│                                                                                  │
│     ┌─ applyPOSVAttestorHook(block) ───────────────────────────────────────┐    │
│     │  posvAttestBlock() [eth/posv_fetcher_hook.go:58]:                     │    │
│     │    ├─ block.Number <= epoch? → skip                                   │    │
│     │    ├─ Attestor already set (65B)? → skip                              │    │
│     │    ├─ Author(header) → creator address                                │    │
│     │    ├─ GetCheckpointHeader → GetCreatorAttestorPairs → pairs           │    │
│     │    ├─ pairs[creator] != myEtherbase? → return (block, false, nil)     │    │
│     │    │   └─ Non-M2: broadcastBlock(original) + RETURN (no import)       │    │
│     │    └─ pairs[creator] == myEtherbase? → I AM M2:                       │    │
│     │        ├─ Sign PosvRLP(header) → header.Attestor = sig(65B)           │    │
│     │        ├─ block.WithSeal(newHeader) → new hash                        │    │
│     │        └─ return (attestedBlock, true, nil)                            │    │
│     └──────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│     IF attested:                                                                │
│       importBlock = attestedBlock                                                │
│       waitAndVerify(importBlock) — re-verify (hash changed)                     │
│                                                                                  │
│  4. broadcastBlock(importBlock, true) — fast propagate to peers                 │
│                                                                                  │
│  5. insertChain([importBlock]) — write to local chain DB                        │
│                                                                                  │
│  6. broadcastBlock(importBlock, false) — announce hash to peers                 │
│                                                                                  │
│  7. posvSignBlockHook(importBlock) → submit BlockSigner vote tx                 │
│     └─ posvRandomizeHook(block, eb, wallet, nonce+1)                            │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### Flow 4: BlockSigner Vote (Sign Hook)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ posvPropagatedBlockSignHook(block) [eth/posv_fetcher_hook.go:194]                │
│                                                                                  │
│ Called from:                                                                     │
│   • Fetcher (after successful import)                                           │
│   • resultLoop (after seal, both M1-only and full-write paths)                  │
│                                                                                  │
│  Guards:                                                                        │
│  ├─ cfg.Posv == nil || cfg.Viction == nil → skip                                │
│  ├─ !IsTIPSigning(block.Number) → skip (pre-fork: no lasting effect)            │
│  ├─ IsTIP2019 && block%MergeSignRange(15) != 0 → skip (spam reduction)         │
│  ├─ Etherbase empty → skip                                                     │
│  └─ Snapshot signers check:                                                     │
│      ├─ engine.GetSnapshot(blockchain, block.Header())                          │
│      ├─ snap.Signers[eb] ? → continue                                          │
│      └─ NOT in signers → skip                                                  │
│                                                                                  │
│  NOTE: Uses snapshot Signers (all staked masternodes) NOT checkpoint             │
│  validators (active only). Penalized nodes remain in snapshot →                 │
│  can still submit sign txs for comeback.                                        │
│                                                                                  │
│  Execution:                                                                     │
│  ├─ nonce = blockchain.State().GetNonce(eb) ← post-import state                │
│  ├─ tx = blocksigner.CreateTxSign(block.Number, block.Hash, nonce, contract)    │
│  ├─ txSigned = wallet.SignTx(account, tx, chainID)                              │
│  ├─ txPool.AddLocal(txSigned)                                                   │
│  │   └─ ErrReplaceUnderpriced / ErrAlreadyKnown → OK (duplicate trigger)       │
│  └─ posvRandomizeHook(block, eb, wallet, nonce+1)                               │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### Flow 5: Penalty & Comeback (Epoch Boundary)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ Penalty Check — at each epoch checkpoint (block%epoch==0)                        │
│                                                                                  │
│ Triggered by: engine.Prepare(chain, header) [consensus/posv/posv.go:423]        │
│ Calls: PosvGetPenalties → PenalizeValidatorsTIPSigning                          │
│                                                                                  │
│  ┌─ Step 1: Count blocks mined per validator in epoch ─────────────────────┐    │
│  │  Walk backwards from checkpoint: parentHash chain                        │    │
│  │  For each block: Author(header) → count per validator                    │    │
│  │  Penalty if: count == 0 OR count < ValidatorMinBlockPerEpochCount        │    │
│  └──────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  ┌─ Step 2: Comeback check ────────────────────────────────────────────────┐    │
│  │  comebackLength = (PenaltyEpochCount + 1) * Epoch                       │    │
│  │  comebackCheckpoint = currentBlock - comebackLength                      │    │
│  │                                                                          │    │
│  │  Read penalties from header at comebackCheckpoint                        │    │
│  │  Filter: only nodes still in current validator set → comebacks[]         │    │
│  │                                                                          │    │
│  │  Scan last PenaltyComebackBlockCount blocks:                             │    │
│  │    For each block with signing txs:                                      │    │
│  │      ├─ tx.From == comeback node?                                        │    │
│  │      ├─ tx.Data contains valid block hash (on SignInterval boundary)?    │    │
│  │      └─ YES → remove from comebacks (comeback SUCCESS)                   │    │
│  │                                                                          │    │
│  │  Remaining comebacks → added to penalties (comeback FAILED)              │    │
│  └──────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  Result: penalties[] encoded into header.Penalties field                         │
│  Penalized nodes removed from active validator set in header.Extra              │
│  BUT remain in snapshot.Signers → can still submit sign txs (sign hook passes) │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### Flow 6: Randomize Protocol (per epoch)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│ posvRandomizeHook [eth/posv_randomize_hook.go:33]                                │
│                                                                                  │
│ Called after each BlockSigner tx submission (nonce+1)                            │
│                                                                                  │
│ Epoch timeline (example: epoch=900, commit=800, reveal=850, finale=900):        │
│                                                                                  │
│   Block 0─────────────799  800─────────849  850──────────900                    │
│   │     Normal mining    │  Commit phase  │  Reveal phase │                     │
│   │  (sign only, no rnd) │  (setSecret)   │  (setOpening) │                     │
│                                                                                  │
│  Commit phase (blockInEpoch in [CommitNthBlock, RevealNthBlock)):                │
│  ├─ Already committed? (chainDb.Has("randomizeKey")) → skip                    │
│  ├─ key = GenerateRandomizeKey() — 32 chars random                              │
│  ├─ BuildSecretTx(nonce, contract, epoch, key):                                 │
│  │   ├─ secretNumber = rand.Intn(epoch)                                         │
│  │   ├─ encrypted = EncryptAesCfb(key, fmt.Sprint(secretNumber))                │
│  │   └─ ABI: setSecret(bytes32[]) — selector 0x34d38600                        │
│  ├─ Sign + AddLocal(tx)                                                         │
│  └─ chainDb.Put("randomizeKey", key) — persist for reveal phase                │
│                                                                                  │
│  Reveal phase (blockInEpoch in [RevealNthBlock, FinaleNthBlock]):                │
│  ├─ key = chainDb.Get("randomizeKey")                                           │
│  │   └─ empty/error → skip (never committed or already revealed)                │
│  ├─ BuildOpeningTx(nonce, contract, key):                                       │
│  │   └─ ABI: setOpening(bytes32) — selector 0xe11f5ba2, payload=raw key        │
│  ├─ Sign + AddLocal(tx)                                                         │
│  └─ chainDb.Delete("randomizeKey") — done for this epoch                       │
│                                                                                  │
│  After epoch boundary:                                                          │
│    Contract holds: secrets[] + openings[] from all validators                   │
│    → Decrypt each secret with its opening → sum all                             │
│    → Seed deterministic shuffle → M2 attestor pairs for next epoch              │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Component Interactions

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│  eth.Ethereum (backend)  [eth/backend.go]                                        │
│                                                                                   │
│  Khởi tạo (line 203-234):                                                        │
│  ├── txPool.IsSigner = func(addr) → checkpoint → validators → indexOf            │
│  ├── setupPosvFetcherHook() → fetcher.SetPOSVAppendAttestorHook(posvAttest...)   │
│  │                          → fetcher.SetPOSVSignBlockHook(posvSign...)           │
│  └── setupPosvMinerHook()  → miner.SetPosvSelfAttestHook(posvMinedBlockSelf...)  │
│                             → miner.SetPosvSignBlockHook(posvSign...)             │
│                                                                                   │
│  ┌─────────────────────────┐  ┌──────────────────────────────────────────────┐   │
│  │  consensus/posv/posv.go │  │  miner/worker.go                             │   │
│  │                         │  │                                              │   │
│  │  Author(header)         │  │  commitNewWorkWithPosv()                     │   │
│  │   └─ ecrecover seal sig │  │   ├─ turnCheck → IsMyTurn + Hop             │   │
│  │                         │  │   ├─ Prepare(header)                         │   │
│  │  Prepare(chain, header) │  │   ├─ commitSpecialTransactions               │   │
│  │   ├─ Difficulty = N     │  │   ├─ commitTransactions                      │   │
│  │   ├─ Extra = validators │  │   └─ commit → FinalizeAndAssemble            │   │
│  │   └─ Posv = position    │  │                                              │   │
│  │                         │  │  resultLoop()                                │   │
│  │  Seal(block)            │  │   ├─ selfAttestHook                          │   │
│  │   ├─ recently check (2) │  │   ├─ M1-only guard (no write, broadcast)    │   │
│  │   └─ sign Extra[-65:]   │  │   └─ full write + signHook                   │   │
│  │                         │  │                                              │   │
│  │  VerifyHeader(header)   │  │  Hop(len, pre, cur) int                      │   │
│  │   └─ 10s timeout (gap)  │  │   └─ ring distance for wait calculation     │   │
│  └─────────────────────────┘  └──────────────────────────────────────────────┘   │
│                                                                                   │
│  ┌─────────────────────────┐  ┌──────────────────────────────────────────────┐   │
│  │  core/tx_pool_viction   │  │  eth/fetcher/block_fetcher.go                │   │
│  │                         │  │                                              │   │
│  │  posvValidateGasPrice   │  │  importBlock():                              │   │
│  │   └─ bypass if signer   │  │   ├─ parent retry (150ms)                   │   │
│  │                         │  │   ├─ waitAndVerify (future block retry)      │   │
│  │  posvTryPromoteSpecial  │  │   ├─ applyPOSVAttestorHook                  │   │
│  │   └─ direct to pending  │  │   ├─ insertChain                            │   │
│  │                         │  │   └─ posvSignBlockHook                       │   │
│  │  promoteSpecialTx       │  │                                              │   │
│  │   └─ replace normal tx  │  │  Hooks (set by backend):                     │   │
│  │       at same nonce     │  │   • posvAppendAttestorHook                   │   │
│  └─────────────────────────┘  │   • posvSignBlockHook                        │   │
│                                └──────────────────────────────────────────────┘   │
│                                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────────┐   │
│  │  eth/posv_fetcher_hook.go + eth/posv_randomize_hook.go                     │   │
│  │                                                                            │   │
│  │  posvAttestBlock(block)                                                    │   │
│  │   ├─ Author → creator                                                     │   │
│  │   ├─ GetCheckpointHeader → GetCreatorAttestorPairs → pairs[creator]        │   │
│  │   ├─ IF assigned==eb → sign PosvRLP(header) → header.Attestor             │   │
│  │   └─ block.WithSeal(newHeader) → new hash                                 │   │
│  │                                                                            │   │
│  │  posvPropagatedBlockSignHook(block)                                        │   │
│  │   ├─ IsTIPSigning + MergeSignRange(15) guard                              │   │
│  │   ├─ validator check (checkpoint)                                          │   │
│  │   ├─ blockchain.State().GetNonce(eb) ← NOT pool.Nonce()                    │   │
│  │   ├─ CreateTxSign(blockNum, blockHash, nonce, contract)                    │   │
│  │   ├─ wallet.SignTx → txPool.AddLocal                                       │   │
│  │   └─ posvRandomizeHook(block, eb, wallet, nonce+1)                         │   │
│  │                                                                            │   │
│  │  posvRandomizeHook(block, eb, wallet, nonce)                               │   │
│  │   ├─ ShouldSendSecret? → GenerateKey → EncryptAesCfb → BuildSecretTx      │   │
│  │   │   → signAndSubmit → chainDb.Put(key)                                  │   │
│  │   └─ ShouldSendOpening? → chainDb.Get(key) → BuildOpeningTx               │   │
│  │       → signAndSubmit → chainDb.Delete(key)                                │   │
│  └────────────────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### Epoch Timeline (900 blocks)

```
Block trong epoch:  0                     800        850        900 (checkpoint)
                    │                      │          │          │
                    │  Normal blocks       │  Commit  │  Reveal  │  Epoch block
                    │  (user txs + sign)   │  phase   │  phase   │  (no user txs)
                    │                      │          │          │
                    ▼                      ▼          ▼          ▼
Transactions:    sign(15th)            sign+secret  sign+opening  none (state only)
                    │                      │          │          │
                    └──────────────────────┴──────────┴──────────┘
                                                                 │
                                          At epoch block:        │
                                          • Finalize writes new validator set
                                          • NewAttestors = shuffled M2 pairs
                                          • Difficulty = len(validators)
```

---