**TICKET 3 · WHAT IS BROKEN**

The last sellable unit cannot be sold: A2 Gir Cow Ghee 500ml (DRY-001) has 1 sellable but Qty 1 fails with “is out of stock (1 sellable available)”. Same for Byadgi Chilli Powder (SPC-001, physical 4, reserved 3). Cancelling Pending Order #1007 sets CANCELLED, but its items are never returned to stock.

Your module: lib/inventory.js, and lib/orders.js (cancel only)

My ticket: Cannot sell the last sellable unit in stock, and cancelling an order never restores stock.
Characterization-test step ONLY: do not fix anything.

Scope: create only test/inventory.test.js; you may read lib/inventory.js, and lib/orders.js (cancel only); routes/orders.js, routes/products.js, lib/store.js (read it, but never call it in tests). Edit nothing else.

Rules: node:test and node:assert, no new dependencies; in-memory data only, never read or write data/db.json; pin what the code does TODAY, including behaviour that looks wrong, and start those test names with “CURRENT BEHAVIOUR:”.

Cover: (a) inventory.check with sellable 1 and qty 1, qty 2 and qty 0, plus a product with stock 4 and reserved 3; (b) inventory.reserve then orders.cancel on a pending order in an in-memory db: record stock and reserved for the product before the order, after reserve and after cancel. Build line items exactly as routes/orders.js stores them.

Run node --test and show the output; every test must pass. Finish with a table: test name | what it pins | looks wrong (yes/no).

After the characterization tests pass, continue with the fix task:

My ticket: Cannot sell the last sellable unit in stock, and cancelling an order never restores stock.
Correct behaviour: a customer can buy exactly the remaining sellable quantity (never more); cancelling an order returns its items to stock, exactly once.

1. Record checksums of data/db.json and package-lock.json (or its absence). Make a temporary copy of this ZIP-extracted project using commands appropriate to my OS. Exclude node_modules. Install dependencies and run the COPY on an available port. Reproduce the bug there; never mutate the original data/db.json.
2. Add a test for the correct behaviour in test/inventory.test.js. Run it and show it failing.
3. Make the smallest fix, only in lib/inventory.js, and lib/orders.js (cancel only). No refactors or new dependencies. Ask if another source file is necessary.
4. Update only characterization tests recording the old behaviour; explain which and why.
5. Run node --test in the workshop folder; all tests must pass. Compare data/db.json and package-lock.json against checksums recorded before this step; keep both unchanged.
6. Review the changes, address findings, and verify the fixed behaviour in the temporary copy. Stop the temporary server when finished.
