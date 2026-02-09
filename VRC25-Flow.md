The VRC25 (also referred to as TRC21 in the codebase) transaction flow is designed to abstract gas fees from the user, allowing them to pay transaction fees in the token they are transferring rather than the native VIC token. The Issuer of the token pays the actual VIC gas fees to the network.
1. High-Level Concept
*   User: Pays fee in Tokens (transferred to Issuer).
*   Issuer: Pays gas in VIC (deducted from their deposit).
*   Network: Validates that the Issuer has deposited enough VIC and the User holds enough Tokens.
2. End-to-End Flow
A. Setup (Prerequisites)
1.  Token Registration: A token is deployed and registered as a VRC25/TRC21 token.
2.  Issuer Deposit: The token issuer deposits VIC into the VRC25 Issuer Smart Contract (TRC21IssuerSMC at 0x8c0faeb5C6bEd2129b8674F262Fd45c4e9468bee). This deposit acts as a "gas tank" for all users of that token.
3.  Fee Configuration: The issuer sets a minFee (in tokens) in the token's state.
B. Transaction Submission
1.  Creation: A user creates a standard Ethereum-like transaction.
    *   To: Address of the VRC25 Token Contract.
    *   Data: Standard ERC20 function call (e.g., transfer(to, amount)).
    *   Gas Price: Set to 0 or ignored (replaced by common.TRC21GasPrice internally).
2.  Detection: The node identifies it as a VRC25 transaction if:
    *   The To address is a registered VRC25 token.
    *   The network block number is past the TIPTRC21FeeBlock fork.
C. Validation (Transaction Pool)
Before validation, the node checks core/tx_pool.go:
1.  Issuer Check: Calls state.GetTRC21FeeCapacityFromStateWithToken to verify the Issuer has enough VIC deposited in TRC21IssuerSMC to cover the max gas cost.
2.  User Check: Calls state.ValidateTRC21Tx.
    *   It reads the minFee from the token state.
    *   It checks if User Token Balance >= Transfer Amount + minFee.
    *   Note: The user does not need VIC.
3.  Outcome: If both checks pass, the transaction is accepted into the pool.
D. Execution (State Transition)
When the transaction is included in a block (core/state_transition.go & core/state_processor.go):
1.  Gas Calculation:
    *   The system calculates the VIC cost: Gas Limit * TRC21GasPrice.
2.  Gas Deduction (VIC):
    *   Instead of deducting VIC from the User, the system calls st.vrc25PayGas.
    *   This deducts the calculated VIC amount from the Issuer's balance inside the TRC21IssuerSMC.
3.  EVM Execution (Token Transfer):
    *   The EVM executes the transaction data (e.g., token.transfer(...)).
    *   Successful Case: The token contract's logic runs. It is the responsibility of the token contract code to transfer the minFee amount of tokens from the User to the Issuer. The protocol assumes the contract handles this.
    *   Failed Case: If the EVM execution reverts (fails), the token transfer inside the contract won't happen. To protect the Issuer (who already paid VIC), the protocol intervenes via state.PayFeeWithTRC21TxFail:
        *   It manually accesses the Token's state storage.
        *   It forcibly transfers minFee tokens from the User to the Issuer to compensate them for the wasted gas.
4.  Gas Refund (VIC):
    *   If the transaction used less gas than the limit, st.vrc25RefundGas is called.
    *   The unused VIC is refunded back to the Issuer's balance in TRC21IssuerSMC.
