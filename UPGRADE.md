# Upgrades

## 1.x to 2.0

Every implementation of `PcComponentes\Transaction\Driver\TransactionalConnection`
must add `public function isTransactionActive(): bool`. Return whether the
underlying connection currently has an active transaction. Update any test
doubles that implement the interface as well.

Use 2.0.1 or later for the corrected rollback behavior. In 2.0.0, handling an
exception can call `rollBack()` twice when a transaction is active. Starting
with 2.0.1, the middleware rolls back only if `isTransactionActive()` returns
`true`.

If you are upgrading from 1.0.0, also apply the changes introduced in 1.0.1.
Pass a single `TransactionalConnection` to `TransactionMiddleware` and remove
references to the `TransactionalConnections` collection. Update the return types
of `beginTransaction()`, `commit()`, and `rollBack()` from `bool` to `void`.

If you are upgrading from before 1.1.0, review handlers for messages extending
`PcComponentes\Ddd\Application\Query`. These messages pass through the middleware
without opening a transaction.

## 2.x to 2.5

- **PHP.** The library now requires `^8.3`. Support for PHP 7.4 and 8.0–8.2 has
  been dropped.
- **Symfony Messenger.** The new constraint is `^5.4 || ^6.4 || ^7.4 || ^8.1`.
  Support for Messenger 4.4, 5.0–5.3, 6.0–6.3, and 7.0–7.3 has been dropped.
