# Network Hardfork History
The following table lists the major protocol upgrades (hardforks) applied to the Viction Mainnet.

| Hardfork Name | Block Height | Purpose |
| :--- | :--- | :--- |
| TIP2019 | 1,050,000 | Consensus Optimization: Adjusted the logic for signature merging and checkpoint verification. |
| TIPSigning | 3,000,000 | Storage Cleanup: Deleted the legacy BlockSigners contract address from the state to optimize validator set management. |
| TIPRandomize | 3,464,000 | Security: Introduced randomization into the Proof-of-Stake Voting (PoSV) checkpoint selection to prevent consensus gaming. |
| BlackListHF | 9,349,100 | Security Response: Implemented a protocol-level blacklist to freeze funds associated with specific security incidents. |
| TIPTRC21Fee | 13,523,400 | VRC25 Standardization: Enforced a standard TRC21GasPrice for token transactions to ensure predictable costs for Issuers. |
| TIPTomoX | 20,581,700 | DEX Protocol: Activated the core TomoX decentralized exchange logic directly within the client/consensus engine. |
| TIPTomoXLending | 21,430,200 | DeFi: Expanded TomoX to support decentralized lending markets. |
| TIPTomoXCancellationFee| 30,915,660 | Anti-Spam: Introduced fees for cancelling orders on the TomoX DEX to prevent order book manipulation spam. |
| Saigon | 86,158,494 | Ecosystem Funding: Implemented periodic minting (20M VIC) to the Ecosystem Fund to sustain long-term development. |
| Atlas | 97,705,094 | VRC25 Upgrade: Major refactor of VRC25 validation logic and update of Issuer minCap to 1 Wei for better flexibility. |