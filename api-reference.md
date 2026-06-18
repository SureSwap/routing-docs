---
layout: default
title: API Reference
nav_order: 3
---

# API Reference

SureRoute provides a RESTful JSON API for interacting with the routing engine.

## `GET /v1/route` (Quotes)

Returns the mathematically optimal route between two tokens.

**Query Parameters:**
- `from_token` (String): Source address.
- `from_chain` (Integer): Source Chain ID.
- `to_token` (String): Destination address.
- `to_chain` (Integer): Destination Chain ID.
- `amount` (String): Amount in base units.

## `POST /v1/build` (Execution)

Converts a quote into a strict state machine of execution steps.

**Body Payload:**
```json
{
  "from_token": "0x...",
  "from_chain": 42161,
  "to_token": "0x...",
  "to_chain": 42161,
  "amount": "1000000000",
  "slippage_bps": 50,
  "fee": {
    "recipient": "0xFeeRecipientAddress",
    "bps": 20,
    "on_destination": false
  },
  "wallets": {
    "evm": "0xYourWalletAddress"
  }
}
```

The response will contain an array of `steps` (like `approve_erc20`, `evm_transaction`, or `solana_instruction`). Client applications must iterate over these steps sequentially, executing them on the appropriate blockchains. If a fee was configured, the response will also include `fee_amount` and `fee_token` fields denoting the final output tokens routed to the `recipient`.
