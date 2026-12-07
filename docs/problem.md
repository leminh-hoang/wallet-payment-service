# Problem statement

<!-- AI-added: wording fixed by AI from Hoang's own decisions (2026-11-30 to 2026-12-02). Items marked "AI-added" below are the only things not stated by him in the discussion; he reviews them. -->

## Overview

An online wallet. Users can top up, transfer money to other users, withdraw to a bank, and view their balance and history. Each user has one VND wallet. A separate system wallet is the counterparty of every top-up and withdrawal.

Top-up and withdrawal use a mock bank gateway.

## Users

- **Wallet owner:** uses the app to manage their money and send money to other people.
- **Operation admin:** reviews end-of-day activity and compares it with bank reports (automated reconciliation comes later).

## What users can do

- Top up
- P2P transfer
- Withdraw
- View balance
- View history

## Out of scope

- Notifications
- AI assistant
- Automated reconciliation with the bank (later)
- Pay-later or any credit: the wallet is prepaid <!-- AI-added: reason: credit needs scoring, limits, debt collection and usually a licence. -->

## Money rules

1. **No floating point.** Binary floating point cannot represent decimal values such as 0.1 exactly, so amounts use `BigDecimal` in code and an exact decimal type in the database.
2. **The ledger is append-only.** If something is wrong, add a new entry that reverses it. Never edit or delete an entry.
3. **The ledger is the source of truth.** The balance is calculated from it: `balance = credits - debits`.
4. **Each entry amount is positive.** The direction is given by CREDIT or DEBIT. CREDIT increases a wallet's balance and DEBIT decreases it, for all wallets.
5. **Double entry.** In every transaction, total credits equal total debits. So the sum of all wallet balances is always zero.
6. **A user wallet balance never goes below zero.** The request is rejected with "insufficient funds". This applies to user wallets only, not to the system wallet.
7. **Every API that moves money** (top-up, transfer, withdrawal) **requires an `Idempotency-Key`.**
8. **The check and the debit happen in one database transaction with the source wallet row locked,** so two concurrent transfers cannot both pass the balance check. <!-- AI-added: wording; Hoang said "lock the wallet row". -->

## What the balances mean

- A user wallet balance is the money the platform owes the wallet owner. The real money is held by the platform.
- The system wallet is the counterparty, so its balance equals the negative of the sum of all user wallet balances. This negative balance is not a debt.

## Idempotency

The key is scoped per user and stored together with a hash of the request. The hash covers the method and path, destination wallet, amount and currency. It does not cover the key, timestamps or headers. The source wallet comes from the token, so it is not in the hash.

| Same key, and ... | Result |
|---|---|
| same hash, first request finished | return the stored result of the first request; no new entry |
| different hash | `422`; no new entry |
| same hash, first request still processing | `409` |

A unique constraint on (user, key) decides which of two concurrent requests wins. Locking the wallet row is a separate mechanism: it protects the balance from lost updates.
