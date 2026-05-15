# PayInvoice — USDC Payments on Arc

A minimal frontend that sends USDC payments on Arc Testnet via a custom on-chain payment contract.

## How it works

1. Connect MetaMask (Arc Testnet)
2. Enter recipient address, amount in USDC, and a memo (e.g. invoice number)
3. Approve USDC spending → Pay

Each payment emits a `PaymentSent` event on-chain with the memo, making it a primitive
for freelancer invoicing, B2B payments, or any USDC-denominated transaction with metadata.

## Contracts

- **PayInvoice** (Arc Testnet): `0x3E2805F4770c97719965d4D1bA937ED06A1DBdB9`
- **USDC** (Arc Testnet): `0x3600000000000000000000000000000000000000`

Block explorer: https://testnet.arcscan.app/address/0x3E2805F4770c97719965d4D1bA937ED06A1DBdB9

## Stack

- Pure HTML + JavaScript (no build step)
- [Viem](https://viem.sh) for chain interactions
- MetaMask for signing
- Deployed on [Arc Testnet](https://docs.arc.network) — Circle's stablecoin-native L1

## Live demo

[Add your Vercel URL here once deployed]

## Local dev

```bash
npx serve
# open http://localhost:3000
```
