⚡ ACID Compliance
This database fully supports ACID properties, ensuring your data stays safe, consistent, and reliable — even when things go wrong (crashes, concurrent users, failed operations).

🔵 Atomicity — "All or Nothing"
Every transaction is treated as a single unit. Either all operations in a transaction succeed, or none of them are applied.
Example: Transferring money between two bank accounts — the debit and the credit either both happen, or neither does. You'll never lose money to a half-finished transaction.
sqlBEGIN;
  UPDATE accounts SET balance = balance - 500 WHERE id = 1;
  UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT; -- Both updates apply together, or neither does

🟢 Consistency — "Valid Data, Always"
A transaction can only bring the database from one valid state to another. All defined rules, constraints, and relationships are always enforced.
Example: If a column has a NOT NULL constraint or a foreign key rule, no transaction can violate it — the database will reject it before any change is saved.
sql-- This will fail if user_id doesn't exist in the users table
INSERT INTO orders (user_id, total) VALUES (9999, 150.00);
-- ERROR: Foreign key constraint violated

🟡 Isolation — "Transactions Don't Interfere"
Concurrent transactions execute as if they were running one at a time. One transaction's in-progress changes are invisible to others until committed.
Example: Two users booking the last seat on a flight at the same time — isolation ensures only one of them succeeds, not both.
sql-- User A and User B both run this simultaneously
-- Isolation ensures only one gets the last ticket
UPDATE seats SET reserved = TRUE WHERE id = 42 AND reserved = FALSE;

🔴 Durability — "Committed = Permanent"
Once a transaction is committed, it stays committed — even if the server crashes immediately after. Data is written to persistent storage before success is confirmed.
Example: After you receive a COMMIT confirmation, your data is safe even if the power goes out a millisecond later.
sqlCOMMIT; -- After this, your changes survive crashes, restarts, and failures
