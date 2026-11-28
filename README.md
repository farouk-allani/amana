# Amana

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/amana-lockup-light.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/amana-lockup-dark.png">
    <img src="docs/assets/amana-lockup-dark.png" alt="Amana" width="325">
  </picture>
</p>

[![Verify](https://github.com/farouk-allani/amana/actions/workflows/verify.yml/badge.svg)](https://github.com/farouk-allani/amana/actions/workflows/verify.yml)
[![On-chain evidence](https://github.com/farouk-allani/amana/actions/workflows/onchain.yml/badge.svg)](https://github.com/farouk-allani/amana/actions/workflows/onchain.yml)
![Compact](https://img.shields.io/badge/Compact-0.23%E2%80%930.27-d9a441)
![Circuits](https://img.shields.io/badge/circuits-10-4ea882)
![Tests](https://img.shields.io/badge/tests-141%20passing-4ea882)
![Network](https://img.shields.io/badge/Midnight-preprod-8b5cf6)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)

**Portable private repayment history on Midnight.** (Arabic أمانة, "a trust placed in someone's hands.")

> **Live on Midnight Preprod, ledger 9, protocol 3.** Preprod is the test network Midnight recommends before mainnet. Registry `cfcf4817d0f3996332be23dea75574093063db341170ffa7c8954da676a65681`, deployed and run end to end with real proofs on 28 November, after the ledger 9 hard fork: [14 transactions and 7 refusals](docs/evidence/preprod-run.md). A borrower [proved on chain](https://preprod.midnightexplorer.com/transactions/e29cc91c2a09efb46a81f11f0ab32e13318c9c2b35295008c63bdfb83e8dd8c0) that 8 + 6 on-time repayments from two institutions clear a threshold of 14, revealing neither institution nor the total. Forged counts, a voided record, an outsider answering someone else's check and a withdrawn institution issuing were all refused by the circuit, so nothing was sent. Re-check the chain side with no wallet using `npm run verify:onchain -- preprod` (26 checks against [the recorded evidence](docs/evidence/preprod.json)). Preprod's indexer is hosted by Blockfrost, so this needs the id of a free Blockfrost project for Preprod in `BLOCKFROST_PREPROD_PROJECT_ID`.
>
> **Earlier runs.** The same 21 steps ran on Preprod under ledger 8 on 18 October (registry `1da3be974772f4c2c0adc93bda3caa37a04a31cdaa4bdd670b0b928709ef0f28`, [run and evidence](docs/evidence/ledger-8/preprod-run.md)); it still exists on chain after the fork. The first run was on preview, recorded on 6 October: registry `663c23414094c13a26ca98f476923a1d8b32bd631b9a83e3a3ad2a91df7d1c1e` ([run](docs/evidence/preview-run.md)). Midnight has since reset the preview network, so that registry no longer exists and `npm run verify:onchain` reports the reset instead of checking it. CI re-checks the Preprod registry on every push and daily. Repeat the whole run on a funded test wallet with `npm run evidence` (preview) or `npm run evidence -- preprod`.

**Demo video:** [youtu.be/icJiG_0mlUI](https://youtu.be/icJiG_0mlUI) · **Pitch deck:** [Wave 3, 19 slides, PDF](docs/amana-deck.pdf)

**Try it with no wallet:** [amana-rust.vercel.app/#try](https://amana-rust.vercel.app/#try). The compiled contract runs in your browser: a borrower clears a lender's question without revealing her records, and six attempts to cheat are refused by the contract's own asserts. No zero-knowledge proof is built and nothing is sent to a network there; the run with real proofs is the Preprod one above.

**Hosted build with a wallet:** [amana-rust.vercel.app](https://amana-rust.vercel.app/). It needs what any Midnight DApp needs on your side: the Lace Midnight Preview wallet on the preview network with a funded wallet, and a proof server running locally on `:6300` (see [Deploy to preview](#deploy-to-preview)). The hosted build is configured for preview, where the recorded registry was lost in the network reset, so **Deploy a new registry** of your own to drive all four roles.

<p align="center">
  <img src="docs/assets/amana-app-showcase.png" alt="Amana: the borrower's repayment passport, the review before proving, and the lender's receipt" width="1100">
</p>

A borrower proves they cleared a repayment bar, such as *"at least 14 on-time repayments in the last 24 months"*, without revealing which institutions lent to them, how much they borrowed, their real repayment total, or how many records they used. The protocol creates no reusable public identifier for the borrower.

---

## The problem

Tunisia has six licensed microfinance companies operating nationally: Enda Tamweel, Taysir Microfinance, Baobab Tunisie, CFE Tunisie (DAAM), Advans Tunisie and Zitouna Tamkeen, alongside a network of microcredit associations under the regulator's supervision ([ACM register](https://www.financini.org.tn/organismList.php?a=t&v=1)). Enda alone runs [80 branches across all 24 governorates](https://www.bio-invest.be/en/investments/enda-tamweel-1), reported 502,523 active clients and 544,030 active loans at the end of 2024, and has served well over a million Tunisians across its lifetime. Taysir reported 38,654 active clients over the same period. Zitouna Tamkeen has financed [around 14,000 income-generating projects](https://www.isdb.org/economic-empowerment/success-stories/zitouna-tamkeen-1st-economic-empowerment-institution-in-north-africa) through 19 branches and two mobile units.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/market-landscape-dark.png">
    <img src="docs/assets/market-landscape-light.png" alt="The six licensed microfinance companies in Tunisia: Enda Tamweel, Taysir Microfinance, Baobab Tunisie, CFE Tunisie (DAAM), Advans Tunisie, Zitouna Tamkeen" width="880">
  </picture>
</p>
<p align="center"><sub>Marks belong to their owners. Market reference only; no partnership or endorsement implied.</sub></p>

Six institutions, overlapping territories, and a borrower who repays one of them faithfully for three years walks into any of the other five and is underwritten as a stranger.

The obvious fix is a shared database of good borrowers. It has been proposed for decades and it does not exist, for a reason that has nothing to do with engineering: an institution's reliable repayers *are* its book. Publishing a list of who pays on time is publishing an acquisition target list for every competitor. No institution will do it, and no amount of database design changes that.

The regulator's system closes half the gap. Under [ACM Note 34](https://www.acm.gov.tn/Fr/telecharger.php?code=245), person, contract, closure and write-off flows to the Centrale des Risques de la Microfinance move in real time or by day-end. Balances and repayment schedules report monthly, due within ten days after the reporting cutoff. So the fact that a loan *exists* travels in a day, while the fact that it is *being repaid on time* can be up to forty days stale at the moment a second institution decides.

## The solution

Amana moves the evidence without moving the data. The issuing institution publishes an opaque 32-byte commitment under its own registry key: no borrower, no amount, no count, no interval. The borrower holds the credential. When a second institution asks a question, the borrower answers that specific question with a zero-knowledge proof, and the verifier learns exactly one new fact: the bar was cleared.

When the borrower proves, the issuer discloses nothing, not even that it was involved. Issuance itself is visible: the chain shows which institution filed each commitment, and when ([AUD-06](docs/AUDIT.md#aud-06)). The verifier gains a current, cryptographically authenticated, issuer-backed fact. The borrower's own record becomes portable property instead of a competitor's asset.

```mermaid
flowchart LR
  OP["Registry operator<br/>(association or regulator)"]
  ISS["Issuing institution"]
  BOR["Borrower"]
  VER["Verifying institution"]
  LED[("Midnight ledger")]

  OP -->|admits issuer key| LED
  ISS -->|"commitment hash only"| LED
  ISS -.->|"credential, off chain"| BOR
  VER -->|"commits threshold + window"| LED
  BOR -->|"zero-knowledge proof"| LED
  LED -->|"cleared / not cleared"| VER

  classDef chain fill:#151b2e,stroke:#d9a441,color:#eef1f8
  class LED chain
```

Selective disclosure is not a privacy feature bolted onto this product. It is the only structure under which the counterparty ever agrees to participate.

## The application

A borrower's repayment passport, with the three institutions' consoles around it. Before any proof, the borrower sees exactly what the lender will learn beside what stays with them, and the lender's answer arrives as a receipt that states the bar and nothing more. Keys, hashes and leaf indexes sit behind "Technical details". Each transaction shows its real stages as the proof is built, approved in Lace, submitted and confirmed. Private data is encrypted in the browser under a passphrase, with encrypted backups.

<table>
  <tr>
    <td width="33%"><img src="docs/assets/app-borrower.png" alt="Borrower's repayment passport: 14 on-time repayments provable, from two live records shown as cards, one revoked record"></td>
    <td width="33%"><img src="docs/assets/app-consent.png" alt="Review before proving: the lender's question, the records the proof will use, and what the lender learns beside what stays with the borrower"></td>
    <td width="33%"><img src="docs/assets/app-verifier.png" alt="Verifier's result as a paper receipt: cleared, at least 14 on-time repayments between Nov 2024 and Oct 2026, and what it does not reveal"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Borrower</b> · records as cards, and the total they can prove</sub></td>
    <td align="center"><sub><b>Before proving</b> · what the lender learns, what stays with you</sub></td>
    <td align="center"><sub><b>Verifying institution</b> · a receipt with the bar, not the margin</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="docs/assets/app-proving.png" alt="A proof in progress, shown as five stages: preparing, building the zero-knowledge proof, confirming in Lace, submitting, waiting for confirmation"></td>
    <td width="33%"><img src="docs/assets/app-issuing.png" alt="Issuing institution: the record form beside a preview of the card the borrower will hold, and what is published on chain"></td>
    <td width="33%"><img src="docs/assets/app-registry.png" alt="Registry operator: counters, who operates the registry, and the admitted institutions"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Proving</b> · the real stages, not a spinner</sub></td>
    <td align="center"><sub><b>Issuing institution</b> · the chain receives one fingerprint</sub></td>
    <td align="center"><sub><b>Registry operator</b> · admits and withdraws institutions</sub></td>
  </tr>
</table>

<sub>Screens shown with the development sample registry: fictional institutions, nothing on chain. To look around without a wallet, run <code>npm run ui</code> and choose <i>Preview with sample data</i> (development builds only).</sub>

## What the verifier sees

| | |
|---|---|
| Lender A issues | 8 on-time of 8 scheduled, Jan 2025 to Dec 2025 |
| Lender B issues | 6 on-time of 7 scheduled, Jan 2025 to Dec 2025 |
| Verifier asks | ≥ 14 on-time, inside Oct 2024 to Sep 2026 |
| Ledger records | **cleared · threshold 14 · window 2024-10 → 2026-09 · nullifier 0x4f2a…9c31** |

The verifier learns the bar was cleared. It does not learn that the answer was exactly 14, that two institutions contributed, or which two. A borrower with 40 on-time repayments answering the same check publishes a byte-identical public transcript, and [there is a test for that](#quality-evidence).

Amana proves a narrow positive statement. It is not a credit score, an affordability assessment, or a claim that the borrower has no other debt.

## The check protocol

The verifier sets the terms and commits them on chain *before* the borrower proves anything, so a borrower can never weaken a threshold and a stranger can never answer someone else's check.

```mermaid
sequenceDiagram
    participant V as Verifying institution
    participant B as Borrower
    participant L as Midnight ledger

    V->>V: draft check ID from verifier key + nonce
    V-->>B: check ID (existing authenticated channel)
    B->>B: derive response key from secret + check ID
    B-->>V: response key
    V->>L: createCheck(id, recipient, threshold, window)
    Note over L: terms committed, immutable
    L-->>B: committed terms, read-only
    B->>B: select live credentials, build proof
    B->>L: proveCreditStanding(id)
    Note over L: verifies holder binding, liveness,<br/>interval containment, distinct lenders
    L-->>V: cleared · threshold · window · nullifier
```

An observer holding perfectly valid credentials of their own still cannot consume a check addressed to someone else, because the recipient binding fails. Authenticating the response-key exchange is the verifier's responsibility, and the protocol binds a wallet rather than a civil identity.

## Why Midnight

The product lives in the split between the two ledgers.

| Public ledger | Private witnesses |
|---|---|
| Registry authority, admitted lender keys | Borrower's secret key |
| Commitments, Merkle roots since the last revocation, leaf to issuer map | Per-lender borrower pseudonyms |
| Verifier keys, check IDs, thresholds, windows | Repayment counts and reporting intervals |
| Results, nullifiers, aggregate counters | Contributing lender identities, slot flags |

Three design decisions carry the whole thing:

**Per-lender pseudonyms.** A borrower's identifier at an institution is `H("amana:subject:", sk, lenderKey)`. Two institutions comparing their entire books cannot discover they share a customer, yet the circuit, which knows the secret, still aggregates across them. Unlinkable in public, aggregable in private.

**Revocation by leaf overwrite.** An issuer voids a credential by overwriting its leaf with the tree default, so every path through it stops verifying. No public revoked-set is consulted, so revocation leaks nothing about the borrower. The tree is a `HistoricMerkleTree`: a proof built against any root since the last revocation is accepted, so other institutions issuing cannot race a borrower's proof out of validity. Every revocation clears that history, because a past root that still contains the voided leaf would let it keep proving.

**Uniform proof shape.** Every proof performs exactly four live-root checks whether the borrower used one credential or four, so the number of institutions behind an answer never leaks. This is why `checkRoot` runs *before* the short-circuit: making a ledger read conditional on a witness would leak the borrower's credential count, and Compact's disclosure analysis correctly rejects it.

## Contract guarantees

Ten circuits in [`contract/src/amana.compact`](contract/src/amana.compact), protocol version 3. The [self-audit](docs/AUDIT.md) records what was reviewed, what was fixed and what remains.

| Circuit | Guarantee |
|---|---|
| `claimAuthority` | Only the key committed at deployment can activate the registry, once. Knowing the address does not let a stranger front-run it. |
| `proposeAuthority`, `acceptAuthority` | The authority offers the registry to a new key, and nothing changes until that key proves control and accepts. A mistyped key cannot strand the registry. |
| `registerLender` | Only the authority admits an issuer. |
| `removeLender` | Only the authority withdraws one. A withdrawn institution can no longer issue or revoke. |
| `issueAttestation` | Admitted issuer, key bound to the record, on-time ≤ scheduled, valid interval. Returns the allocated leaf index. |
| `revokeAttestation` | Only the original issuer can void a leaf it issued. Clears the root history. |
| `revokeOrphanedAttestation` | The authority voids a record whose issuer has been withdrawn, and only such a record. Clears the root history. |
| `createCheck` | Verifier-owned ID, non-zero recipient, positive threshold, valid immutable window. |
| `proveCreditStanding` | Existing unanswered check, bound holder, live membership, full-interval containment, distinct lenders, sufficient count. |

At most one summary per lender may contribute, so reissuing a cumulative snapshot under a fresh nonce cannot inflate a total. Counts are assertions by trusted issuers: zero-knowledge proves a credential is authentic and unrevoked, never that the underlying repayment occurred.

## Packages

| Package | What it is |
|---|---|
| `contract/` | Compact source, generated circuits, witness providers, an in-memory simulator, and 40 circuit tests |
| `api/` | `AmanaAPI`, a framework-agnostic service layer over the circuits, with 23 integration tests |
| `amana-ui/` | Four-role React application: Registry Operator, Issuing Institution, Borrower, Verifying Institution |
| `docs/` | [Privacy and trust boundaries](docs/PRIVACY.md), [go to market](docs/GO-TO-MARKET.md) |

## Quick start

Node 22.17+, Compact CLI 0.5.1, compiler 0.36.1, language 0.28, compact-runtime 0.21, Midnight.js 5, wallet SDK 2. Install the CLI from the [pinned release](https://github.com/midnightntwrk/compact/releases/tag/compact-v0.5.1), then `compact update 0.36.1`. That toolchain targets ledger 9, which mainnet (6 November 2026), preview (7 November, reset) and Preprod (9 November) all run; a 0.31.x build targets ledger 8 and no longer deploys. CI also compiles the contract with the newest Compact release.

```sh
npm ci
npm run compact      # compiles ten circuits, generates proving/verifying keys
npm run typecheck
npm test             # 141 tests
npm run build
```

`npm run ci` runs all five in the order [GitHub Actions runs them](.github/workflows/verify.yml), on a clean Ubuntu runner with a checksum-pinned compiler.

Midnight does not support Windows natively. On Windows the compile script invokes WSL and the Linux user's `~/.local/bin/compact`; set `AMANA_WSL_DISTRO` if your distribution is not named `Ubuntu`. Node handles the remaining builds natively. For a fast syntax and disclosure-analysis pass without key generation, use `npm run compact:check --workspace=contract`.

## Deploy to preview

Amana reads the indexer and proof-server endpoints from the connected wallet's own configuration, so there are no network URLs to set. The network id is the only setting that has to match.

1. **Start a local proof server** and leave it running:

   ```sh
   docker run -p 6300:6300 midnightntwrk/proof-server:9.0.2
   ```

   Version 9.0.2 is a ledger 9 build, matching what preview, Preprod and mainnet run since the November 2026 hard fork. It serves every network, so it takes no network flag. The 8.1.x images are ledger 8 builds and cannot prove for the live networks any more.

2. **Point Lace at it.** Settings » Midnight » proof server » `Local (http://localhost:6300)`. Set the wallet to the preview network. A local prover is currently the only option Lace supports, which is also the right choice: the prover sees the witnesses.

3. **Fund the wallet.** In Lace, choose Receive and copy the **Unshielded** address, not the Dust or Cardano one, then request from the [preview faucet](https://midnight-tmnight-preview.nethermind.dev/). Register the tNIGHT for dust generation; DUST accrues over the following hours and is what pays fees.

4. **Configure and run:**

   ```sh
   cp amana-ui/.env.example amana-ui/.env.local   # VITE_NETWORK_ID=preview
   npm run ui
   ```

5. **Deploy.** Leave the address field blank and choose *Deploy a new registry*, then approve in Lace. The address appears in the masthead and is remembered; every other actor joins by pasting it.

Valid network ids are `preview`, `preprod`, `mainnet` and `undeployed`. The retired `testnet-02` endpoints no longer resolve, and a wrong id surfaces as an indexer connection failure rather than a clear error.

## How to evaluate this submission

The fastest honest path from a clean clone to seeing the privacy property hold:

1. **Confirm the technical gate**, about two minutes. `npm ci && npm run compact` compiles ten circuits and writes proving keys under `contract/src/managed/`.
2. **Check the live registry**, about ten seconds. `npm run verify:onchain` reads the deployed contract through the public preview indexer, and `npm run verify:onchain -- preprod` reads the Preprod one through Blockfrost. Each checks it field by field: the authority, the admitted institutions, which institution issued each leaf, the counters, the recorded transactions and their blocks, plus invariants any honest registry must satisfy, such as one leaf per issued record and every answer matching the terms its verifier committed. The run logs ([Preprod](docs/evidence/preprod-run.md), [preview](docs/evidence/preview-run.md)) show what each of those transactions did, and every refusal the circuit made.
3. **Run the adversarial suite**, about fifteen seconds. `npm test`. The interesting cases are not the happy path: `rejects squatting a known verifier ID even with its nonce`, `prevents a credentialed observer intercepting a public check`, `does not let a recent final payment make lifetime counts recent`, and `has an identical public transcript for one or four records`.
4. **Drive the four roles.** Use separate browser profiles for operator, lender A, lender B, borrower and verifier. Role tabs inside one profile share an identity, so switching tabs does not create a second lender. Deploy a registry, activate it, admit both lender keys, issue 8/8 and 6/7 with matching intervals, run the five-step protocol at threshold 14, and read the result. To see every screen first without a wallet, `npm run ui` and choose *Preview with sample data*; it is fictional and held in memory.
5. **Break it.** Revoke lender A's leaf as lender A. The borrower's wallet marks the credential not live and a fresh check at 14 can no longer be answered. The circuit-level regression that bypasses the UI is `rejects a revoked witness but retains a historical accepted check`.

A monthly period is `(UTC year − 1970) × 12 + UTC month index`. September 2026 is period 680, and a 24-month window ending there is 657 to 680.

## Quality evidence

**127 passing tests.** 78 run against compiled circuits rather than mocks; 9 exercise the on-chain verifier against hand-built registry snapshots; 40 cover the interface's encrypted storage and its handling of transactions.

- **52 circuit tests** covering authority front-running and two-step handover, issuer withdrawal and voiding of its records, proofs in flight across issuance and revocation, issuer impersonation, inflated counts, reversed intervals, ID squatting, term rewriting, check interception by a credentialed outsider, lifetime-count laundering, double-counted leaves, overlapping same-lender snapshots, revocation, and wrong-index liveness.
- **26 API integration tests** covering the full lifecycle, governance pre-checks that refuse before a transaction is paid for, wallet liveness on public revocation events, duplicate and malformed credential rejection, private-state cleanup after transaction failure, and operation serialization so concurrent issuance cannot overwrite pending witnesses.
- **A privacy property written as a regression test.** `has an identical public transcript for one or four records satisfying the same check` executes the compiled circuit twice against the same ledger and check, once with one contributing credential and once with four, then asserts the complete public transcripts and public inputs are equal while the private transcripts differ.
- **40 interface tests.** Encrypted storage: nothing private is stored in clear, a wrong passphrase opens nothing, a value moved between registries is refused, data left in clear by earlier versions is sealed, a backup restores in another browser under a different passphrase, and plaintext export is refused. Also the plain-language explanation of wallet, proof-server, network and circuit failures, and the reporting of each transaction stage.
- **9 evidence-check tests** for `verify:onchain`. A matching registry passes, and later public activity counts as growth rather than failure. A withdrawn institution's records awaiting voiding are not a violation. A changed authority, broken leaf accounting, an answer with altered terms, a shrunken counter or a misplaced transaction each fail.

Circuit tests execute generated Compact circuits against the local runtime. API tests simulate providers and finalization; they do not submit transactions or generate cryptographic proofs.

## Known limits

Stated plainly, because a privacy product that hides its own weaknesses is not offering privacy.

- **Issuer trust is the root.** Zero-knowledge proves a credential is authentic, bound to the holder and live. It cannot prove a real repayment happened. Registry admission and issuer audit remain required controls.
- **Capacity.** Tree depth 10 gives 1,024 lifetime issuance positions and revocation does not free them. Four lenders per proof, 16-bit thresholds.
- **Storage.** Identity keys and records are encrypted in the browser under a passphrase, with encrypted backups ([AUD-02](docs/AUDIT.md#aud-02)). While unlocked they are readable by code running in the page, a forgotten passphrase cannot be reset, and recovery depends on keeping a backup file; there is no split-key or social recovery yet.
- **Metadata.** Indexers see requests and IP addresses. Cryptographic unlinkability does not survive timing correlation, a small anonymity set, or an institution that already knows its customer through KYC.
- **No trusted clock.** The verifier chooses the upper window bound; the chain asserts no date.
- **Governance.** One authority key at a time, handed over in two steps but with no multi-party control. Withdrawing an institution voids its records one public transaction per leaf. No check expiry or per-verifier quota.

Full analysis in [docs/PRIVACY.md](docs/PRIVACY.md); every finding with its status in [docs/AUDIT.md](docs/AUDIT.md).

## Roadmap

**Wave 2, done so far.** Protocol version 3: the authority can withdraw an institution and void its records, and can hand the registry to a new key in two steps. Proofs in flight survive other institutions issuing. A published [self-audit](docs/AUDIT.md). A scripted run with real proofs, including the first credit check answered on chain: on preview, then on Preprod through Blockfrost, with the on-chain evidence of both re-checked daily in CI. Private data encrypted in the browser under a passphrase, with encrypted backups ([AUD-02](docs/AUDIT.md#aud-02)).

**Wave 2, next.** A split-key or social-recovery path, so that a lost phone and a lost backup file do not turn a borrower back into a stranger.

**Measured, not yet quantified.** Every derived value here (commitments, pseudonyms, nullifiers, response keys) lands in ledger state, so `persistentHash` is the correct primitive. It is the non-circuit-optimised one, though, and a single proof evaluates it around ten times. Proving time on consumer hardware needs a number, and it decides the next two items.

**Wave 3.** Private issuer-set membership, which hides issuance volume and makes withdrawal instant ([AUD-06](docs/AUDIT.md#aud-06)). A larger tree or sharding, with benchmarks. Proving a *minimum count of distinct lenders* privately, since pairwise distinctness exists today but a minimum-count claim does not. Policy-banded disclosure, scoped verifier view keys, and an integration evaluation against synthetic institutional exports. An exploration of a loan-stacking signal: nullifiers are unlinkable by design, so counting a borrower's open checks needs an epoch-scoped construction that trades a bounded amount of unlinkability for it, and whether that trade is acceptable is a question for risk staff, not for the circuit.

## Ecosystem attribution

Built on [Midnight](https://midnight.network) for the Midnight Buildathon on AKINDO, using the Compact language and compiler, `@midnight-ntwrk/compact-runtime`, the midnight-js provider suite, the Lace wallet DApp connector, and the Midnight proof server. Structure follows the patterns in Midnight's [example DApps](https://github.com/midnightntwrk).

Topics: `midnightntwrk` `midnight` `compact` `zero-knowledge` `privacy` `fintech` `microfinance`

## License

Apache-2.0, see [LICENSE](LICENSE). All Midnight-related code in this repository is Apache-2.0 licensed.
