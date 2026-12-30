> **The judged FOIA Bounty Escrow build is Sunshine Escrow: https://github.com/ezduzit501/sunshine-escrow.**
> It has the full contract (open a request, pledge, deliver, confirm, refund if unanswered), 20 tests,
> a deploy script and the web app at https://sunshine-escrow.vercel.app. This repo holds the first
> 48-line prototype and its testnet record (`contract.json`), kept for transparency only. Its refund
> pays the last sender, which is one reason it was replaced.

# FOIA Bounty Escrow

<img src="media-generation-logo-pro-0-7ecd6ecf-0da8-4c0b-9f8a-574f185046c7.webp" alt="FOIA Bounty Escrow logo" width="180">

**Fund the records. Release on delivery.**

The public funds a public records request into one Soroban escrow. When the documents are delivered, the admin releases value to the requester account set at deployment. If they never arrive, the admin can refund the last sender.

Stellar testnet proof of concept, built during Stellar Hacks: Full Orbit by James Hensley, Reclaimed Ventures. No real money, and no court, agency, facility, or mainnet integration is claimed.

## Judge quickstart (60 seconds)

1. Open `public/index.html` in a browser, or serve the folder: `python3 -m http.server --directory public 8000` then visit `http://localhost:8000`.
2. Run the simulation: deposit, then release part and refund the rest. It is labeled simulation only, sends nothing, and connects no wallet. State rules mirror the contract code.
3. Click **Verify on Stellar Expert** on the page, or open the contract directly: https://stellar.expert/explorer/testnet/contract/CAUOHUHOTFDBRQ55DUJZMH5IOJFBPRRR6NFJ5YJP4N3ID23W5SZUTBU5
4. Cross check the hashes below against `contract.json` in this repo.
5. Read the whole contract. It is one file: `contracts/foia-bounty-escrow/src/lib.rs`.

## Testnet proof

| Item | Value |
|---|---|
| Network | Stellar testnet |
| Contract ID | `CAUOHUHOTFDBRQ55DUJZMH5IOJFBPRRR6NFJ5YJP4N3ID23W5SZUTBU5` |
| Explorer | https://stellar.expert/explorer/testnet/contract/CAUOHUHOTFDBRQ55DUJZMH5IOJFBPRRR6NFJ5YJP4N3ID23W5SZUTBU5 |
| Upload tx | [e6107a1eb427...](https://stellar.expert/explorer/testnet/tx/e6107a1eb4276ac201ce3c9463f7f5cd12fed21f0c1d185139987b9d9eba9d5d) |
| Deploy tx | [5a8c0b082d81...](https://stellar.expert/explorer/testnet/tx/5a8c0b082d8117494fa89dc21f7c9325102ccbdeb2592e9fb006669b20439151) |
| Deposit tx | [f47444eab85d...](https://stellar.expert/explorer/testnet/tx/f47444eab85dcf3c9221a287db04e5517961a05f43414407c445850ad8166faa) |
| Release tx | [49b0207f047b...](https://stellar.expert/explorer/testnet/tx/49b0207f047b8b3fc42a3d846a9cb2f60eb50bc0a6ced508727080b65d4c2048) |
| Receipts in `contract.json` | 1 |

No refund transaction is listed in `contract.json`. Refund exists in the contract code and in the front end simulation. It is not claimed as executed on testnet.

## How it works

```mermaid
flowchart LR
    A["Public funder"] -->|"deposit(from, amount, receipt_hash)<br/>sender authorizes"| C["FOIA Bounty Escrow contract<br/>held / paid / receipts"]
    C -->|"release(amount)<br/>admin authorizes"| B["Records requester"]
    C -->|"refund(amount)<br/>admin authorizes"| A
    C -->|"held() paid() receipts()<br/>anyone reads"| P["Public proof"]
```

Constructor: `__constructor(admin, token, beneficiary)`. The token and beneficiary are fixed at deployment.

| Function | Who authorizes | Effect |
|---|---|---|
| `deposit(from, amount, receipt_hash)` | Sender | Pulls `amount` into the contract. `held` rises, `receipts` rises by 1, last sender and last receipt hash stored. Returns receipt count. |
| `release(amount)` | Admin | Sends `amount` to the beneficiary. `held` falls, `paid` rises. Asserts `0 < amount <= held`. |
| `refund(amount)` | Admin | Sends `amount` to the last sender. `held` falls. `paid` and `receipts` unchanged. |
| `held()` / `paid()` / `receipts()` | Anyone | Read only totals. |

Storage keys (instance storage): `admin`, `token`, `benef`, `held`, `paid`, `count`, `last`, `sender`.

## Why

Records requests stall when nobody wants to front the cost alone, and funders have no clean way to see money held, paid out, or returned. This escrow makes those three numbers public from one contract ID. Born from a real FOIA investigation.

## Front end

One static page, no build step, no external assets beyond `media-generation-logo-pro-0-7ecd6ecf-0da8-4c0b-9f8a-574f185046c7.webp`: `public/index.html`.

- Dark, oversized type, one signal color.
- Interactive deposit, release, and refund simulation, clearly labeled as simulation, with held, paid, refunded, and receipts state. Refunded is page only, because the contract has no refunded getter.
- Contract ID with copy button, explorer link, and upload, deploy, deposit, and release transaction links from `contract.json`.
- Honest scope section on the page itself, so the limits travel with the demo.

## Build and test

```sh
stellar contract build
cargo test
```

Honest note on tests: there is no `test.rs` test suite in this repo, so `cargo test` proves compilation, not behavior. Behavior proof for this submission is the testnet deposit and release transactions above.

## Video

60 second demo file: `demo-60s.mp4`. Script and shot list: `VIDEO.md`. No YouTube or Vimeo link is claimed in this README. Video is optional for this hackathon.

## Repo layout

```text
contracts/foia-bounty-escrow/src/lib.rs   the contract
contract.json                   contract ID and testnet transaction hashes
public/index.html               one page demo and simulation
media-generation-logo-pro-0-7ecd6ecf-0da8-4c0b-9f8a-574f185046c7.webp                logo
demo-60s.mp4                    60 second demo video
VIDEO.md                        video script
```

## Honest scope and known limits

- No agency, newsroom, court, or mainnet integration is claimed. The beneficiary is one address set in the constructor.
- The contract cannot see documents and does not verify delivery. The admin makes that call off chain, so the admin is trusted in this proof of concept.
- Only the last sender and last receipt hash are stored. There is no per request or per funder ledger in this version.
- A refund goes to the last sender only, not pro rata to every funder. That is a known limit of this version.

## Next steps, not yet built

- Per funder and per request accounting, instead of one last sender.
- Events on deposit, release, and refund, so indexers do not need to poll totals.
- A real test suite in `test.rs` covering authorization, over release, and refund paths.
- Wallet connected front end against testnet, replacing the simulation.

## Repo

`ezduzit501/foia-bounty-escrow`. Companion stronger front end and contract source: `ezduzit501/sunshine-escrow`, live at https://sunshine-escrow.vercel.app. The deployed testnet contract proof in this README is the FOIA Bounty Escrow contract above, not a claim that the Sunshine Escrow contract is deployed.

## Organizer checklist

- Public repo with full source: this repo. Contract source is in `contracts/foia-bounty-escrow/src/lib.rs`, front end source is `public/index.html`, and proof data is in `contract.json`.
- Who it is for: public-records requesters, community funders, reporters, and researchers who need escrow held until records are delivered.
- How it works: see "How it works" above.
- Stellar proof: contract `CAUOHUHOTFDBRQ55DUJZMH5IOJFBPRRR6NFJ5YJP4N3ID23W5SZUTBU5` on Stellar testnet. Upload, deploy, deposit, and release transaction hashes are in the table above and in `contract.json`.
- Live link: no public live demo link is claimed for this repo. Run the one-page front end locally with the command below. The front end is a labeled simulation, it sends nothing and connects no wallet.
- Video: `demo-60s.mp4` is in this repo and `VIDEO.md` is the script. No YouTube or Vimeo link is claimed in this README. Video is optional for this hackathon.
- Unfinished or mocked: testnet only, no real money, front end simulation is mocked, refund is in contract code and simulation but no refund transaction is claimed, admin is trusted, and no court, agency, facility, newsroom, or mainnet integration is claimed. See "Honest scope and known limits" above.

## How to run

Environment variables: none required. No secrets are needed to read the code, run the front end, or verify the testnet proof.

```bash
# Front end demo, from the repo root
python3 -m http.server --directory public 8000
# open http://localhost:8000

# Contract build and compile check
stellar contract build
cargo test
```
