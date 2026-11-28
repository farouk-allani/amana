# Evidence run on preprod

Registry `cfcf4817d0f3996332be23dea75574093063db341170ffa7c8954da676a65681`, run on 2026-11-28 with `npm run evidence -- preprod`.

21 steps: 14 transactions with real zero-knowledge proofs, and 7 refusals. A refusal is a call the circuit rejected while it was executing locally, so no proof was produced and nothing reached the chain. Each refusal is recorded with the circuit's own assertion message.

One funded test wallet paid every fee; the participants are separate Amana identities, not separate wallets. In real use each participant pays from its own wallet ([AUD-13](../AUDIT.md#aud-13)).

| # | Who | What | Circuit | Result |
|---|---|---|---|---|
| 1 | Operator | Deploy a protocol 3 registry | `deploy` | [dee3a32080…](https://preprod.midnightexplorer.com/transactions/dee3a32080437ffe32fa76817562e3a91d26f006daa6c939361dd7c69b257e2f) · block 3,620,345 |
| 2 | Operator | Activate the registry with the key committed at deployment | `claimAuthority` | [7f24d0b26d…](https://preprod.midnightexplorer.com/transactions/7f24d0b26d747d897f7b16cba15297e5040d4a4099420a91567a06b604749f0c) · block 3,620,349 |
| 3 | Operator | Admit institution A | `registerLender` | [bdf8f0dbc6…](https://preprod.midnightexplorer.com/transactions/bdf8f0dbc68a09400d53a615e55480ff7ca4d04edae8da163ffef0dc191e6999) · block 3,620,353 |
| 4 | Operator | Admit institution B | `registerLender` | [14f73a9cac…](https://preprod.midnightexplorer.com/transactions/14f73a9caceedc64a9ce80f74a24b8431c0bcdd5e4c8b14330df82a25cd67033) · block 3,620,356 |
| 5 | Institution A | Issue 8 on-time of 8 over 24 months to the borrower's A-pseudonym | `issueAttestation` | [a2accd1565…](https://preprod.midnightexplorer.com/transactions/a2accd15658f5d32f119582718cac3e4a54319f6c3347e94062d479e91abd301) · block 3,620,360 |
| 6 | Institution B | Issue 6 on-time of 7 over 24 months to the borrower's B-pseudonym | `issueAttestation` | [67d8281bb0…](https://preprod.midnightexplorer.com/transactions/67d8281bb0e6cdb6d3326b0a8c02a6c6c72bafd32bd265ee7701255215a3b727) · block 3,620,364 |
| 7 | Verifier | Commit a check: at least 14 on-time repayments in 24 months | `createCheck` | [8152183f15…](https://preprod.midnightexplorer.com/transactions/8152183f15640f5884d5b2ac3246ca9e81b3b8e3dc9369214aa188120cbf2119) · block 3,620,368 |
| 8 | Outsider | Answer the borrower's check | `proveCreditStanding` | **Refused**, no transaction: `check is for a different borrower` |
| 9 | Borrower | Prove 8 + 6 clears 14, revealing neither institution nor total | `proveCreditStanding` | [e29cc91c2a…](https://preprod.midnightexplorer.com/transactions/e29cc91c2a09efb46a81f11f0ab32e13318c9c2b35295008c63bdfb83e8dd8c0) · block 3,620,378 |
| 10 | Borrower | Answer the same check a second time | `proveCreditStanding` | **Refused**, no transaction: `check has already been answered` |
| 11 | Verifier | Commit a stricter check: at least 15 | `createCheck` | [36428be855…](https://preprod.midnightexplorer.com/transactions/36428be8551a2f46fe7726ee6936ae27c508dae36c32d72b93d26a7d003d1815) · block 3,620,382 |
| 12 | Borrower | Inflate institution A's record from 8 to 9 to reach 15 | `proveCreditStanding` | **Refused**, no transaction: `attestation is not live in the registry` |
| 13 | Operator | Withdraw institution B | `removeLender` | [b0d13fc0d6…](https://preprod.midnightexplorer.com/transactions/b0d13fc0d6c29270e38a0e8685131f297a71a14a3142615ca096256e95faa74f) · block 3,620,386 |
| 14 | Institution B | Issue another record after withdrawal | `issueAttestation` | **Refused**, no transaction: `not a registered lender` |
| 15 | Operator | Void a record of institution A, which is still admitted | `revokeOrphanedAttestation` | **Refused**, no transaction: `the issuer is still admitted and alone may revoke` |
| 16 | Operator | Void institution B's record | `revokeOrphanedAttestation` | [cba3fd2837…](https://preprod.midnightexplorer.com/transactions/cba3fd2837f4a96e8879493193233296605bc11c2e439c9e70a2459cf8dfd184) · block 3,620,390 |
| 17 | Verifier | Commit a fresh check at 14 | `createCheck` | [dd25a90d65…](https://preprod.midnightexplorer.com/transactions/dd25a90d65aff15d0b9509bf045422ae664ac7f130d759bc73f925c6e85e6862) · block 3,620,394 |
| 18 | Borrower | Present the voided record from institution B | `proveCreditStanding` | **Refused**, no transaction: `attestation is not live in the registry` |
| 19 | Operator | Offer the registry to a successor key | `proposeAuthority` | [067f4ed029…](https://preprod.midnightexplorer.com/transactions/067f4ed029e2fa89e878ba7eb3a8d04d0c886883f93046f42eec4930b7b2c6a1) · block 3,620,398 |
| 20 | Successor | Accept the registry | `acceptAuthority` | [aabc128a8b…](https://preprod.midnightexplorer.com/transactions/aabc128a8b15822a31bfb8e1fbb309a3d6123703bdc3d880118cc5d8f83ccb02) · block 3,620,402 |
| 21 | Former operator | Admit an institution after handing over | `registerLender` | **Refused**, no transaction: `only the authority may register lenders` |

Re-check the chain side with `npm run verify:onchain -- preprod`. The preprod indexer is hosted by Blockfrost, so set `BLOCKFROST_PREPROD_PROJECT_ID` to the id of a free Blockfrost project for preprod first. The transaction hashes above come from the public indexer, not from the run's own log.
