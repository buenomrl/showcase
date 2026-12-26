[← All projects](../README.md)

# BRDevStudio Loja

Point of sale, inventory, customers and cash register for retail stores. It keeps selling without internet.

![BRDevStudio Loja](../img/loja.webp)

## How offline sales work

```mermaid
flowchart LR
    A[Sale at the counter] --> B[Saved on the computer]
    B --> C[Queue]
    C -->|connection is back| D[Server]
```

1. The sale is saved on the computer first, so the counter never waits for the server.
2. When the connection returns, the queue is sent in the order the sales happened.
3. Each sale has a unique ID, so sending it twice does not duplicate it.

## Decisions worth mentioning

- **Inventory works like a bank statement.** The system records every stock movement instead of only the final number, so two registers selling at the same time still add up.
- **Blind cash closing.** The expected amount only appears after the cash is counted.
- **Different access** for sales staff, managers and owners.
- **Tested rules.** Sales rules and the sync engine have automated tests, and the database functions run against an in-memory PostgreSQL.

## Stack

React, TypeScript, Vite, PWA, Dexie (IndexedDB), Supabase (PostgreSQL) and Vitest.
