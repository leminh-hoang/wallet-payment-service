# Domain model

<!-- AI-added: Mermaid and wording written by AI from Hoang's decisions on 2026-12-07. Column types and the USER columns are AI-added (see notes below); he reviews them. -->

## Entities and relations

```mermaid
erDiagram
    USER |o--o| WALLET : owns
    USER ||--o{ IDEMPOTENCY_KEY : sends
    WALLET ||--o{ LEDGER_ENTRY : has
    TRANSACTION ||--o{ LEDGER_ENTRY : has
    IDEMPOTENCY_KEY |o--o| TRANSACTION : creates

    USER {
        bigint id PK
        varchar email UK
        timestamp created_at
    }
    WALLET {
        bigint id PK
        bigint user_id FK "nullable; NULL for the system wallet"
        varchar type "USER or SYSTEM"
        varchar currency "VND"
        timestamp created_at
    }
    TRANSACTION {
        bigint id PK
        varchar type "TOP_UP, TRANSFER or WITHDRAWAL"
        varchar status "PENDING, SUCCEEDED, FAILED or EXPIRED"
        timestamp created_at
    }
    LEDGER_ENTRY {
        bigint id PK
        bigint wallet_id FK
        bigint transaction_id FK
        varchar direction "CREDIT or DEBIT"
        numeric amount "always positive"
        timestamp created_at
    }
    IDEMPOTENCY_KEY {
        bigint id PK
        bigint user_id FK
        varchar key
        varchar request_hash
        varchar status
        int response_code
        text response_body
        bigint transaction_id FK "nullable"
        timestamp created_at
        timestamp expires_at
    }
```

## Constraints and notes

- **One wallet per user:** `UNIQUE (wallet.user_id)`. PostgreSQL allows many NULLs in a unique column, so a partial unique index on `wallet` where `type = 'SYSTEM'` makes sure there is only one system wallet.
- **Idempotency key scope:** `UNIQUE (idempotency_key.user_id, key)`. This constraint decides the winner when two requests with the same key arrive at the same time.
- **`transaction_id` is nullable** on `IDEMPOTENCY_KEY`: there is no transaction yet while the request is processing, and none at all if the request fails validation.
- **Double entry is not shown by the diagram.** "0..n entries" would allow a transaction with one entry. The service writes all entries of a transaction in one database transaction, with total credits equal to total debits.
- **No `balance` column on `WALLET`.** The balance is calculated from the ledger, with an index on `ledger_entry(wallet_id)`. It keeps one source of truth, so nothing can drift. If reading the balance becomes slow (measured), add a cached `balance` column updated in the same database transaction, plus a scheduled check that it equals the ledger sum.
## Transaction states

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> SUCCEEDED : finished with no error / gateway confirms
    PENDING --> FAILED : gateway rejects / error while processing
    PENDING --> EXPIRED : status check - gateway does not know the reference
    PENDING --> PENDING : gateway timeout or still processing - check again later
    SUCCEEDED --> [*]
    FAILED --> [*]
    EXPIRED --> [*]
```

- **A gateway timeout does not mean failure.** The result is unknown: the bank may already have moved the money. Marking it FAILED could let the user retry and be paid twice, so the transaction stays PENDING.
- **Status check:** a scheduled job finds transactions that have been PENDING for too long and asks the gateway for the result, using `transaction.id` as the reference. Success → SUCCEEDED, rejected → FAILED, reference unknown (the request never reached the gateway, for example the server stopped before calling it) → EXPIRED, no answer → stays PENDING.
- **P2P transfer** does not call the gateway. It goes from PENDING to SUCCEEDED or FAILED inside one database transaction.
- SUCCEEDED, FAILED and EXPIRED are final.
- **Open question (for the withdrawal story):** while a withdrawal is PENDING, is the money already debited or held in the user's wallet? If not, the user could spend it twice. <!-- AI-added: raised by AI, not decided yet. -->

## Notes

- <!-- AI-added: column types (bigint, varchar, numeric, ...), USER columns (id, email, created_at) and the name `IDEMPOTENCY_KEY` are placeholders chosen by AI; exact types are decided in the Flyway migration stories. -->
