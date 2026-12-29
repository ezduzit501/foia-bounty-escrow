# FOIA Bounty Escrow

Fund the records. Release on delivery.

The public funds a public records request into escrow. Money releases to the requester when the agency hands over the documents, or refunds if it never delivers. Born from a real FOIA investigation.

## Contract
- Network: Stellar testnet
- Contract ID: `CAUOHUHOTFDBRQ55DUJZMH5IOJFBPRRR6NFJ5YJP4N3ID23W5SZUTBU5`
- Explorer: https://stellar.expert/explorer/testnet/contract/CAUOHUHOTFDBRQ55DUJZMH5IOJFBPRRR6NFJ5YJP4N3ID23W5SZUTBU5
- Functions: deposit(from, amount, receipt_hash), release(amount), refund(amount), held(), paid(), receipts()

## Front end
One page in `public/index.html`. Open it, contract ID is shown, demo flow is deposit, receipt, release.

## Video
60-second demo script in `VIDEO.md`.

## Honest scope
Testnet proof of concept built during Stellar Hacks: Full Orbit by James Hensley, Reclaimed Ventures. No real money, no facility, court, agency, or mainnet integration claimed.
