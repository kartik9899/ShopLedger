**TICKET 2 · WHAT IS BROKEN**

Order History should be newest first, but #1004 (30/01/2022) and #1001 (28/12/2021) appear above #1008 (15/03/2022), and date-range filters return wrong results. In Customer Khata, Meera Joshi owes ₹1,232.01 (Settled ₹1,200); recording a ₹500 settlement turns Total Settled into 1200500 and Balance Due into -₹1,198,067.99.

Your module: lib/orders.js (list only), lib/dates.js, lib/ledger.js, routes/customers.js

My ticket: Order history sorting and date filter are broken, and Khata settlements corrupt customer balances.
Characterization-test step ONLY: do not fix anything.

Scope: create only test/orders-ledger.test.js; you may read lib/orders.js (list only), lib/dates.js, lib/ledger.js, routes/customers.js; routes/orders.js, lib/store.js (read it, but never call it in tests). Edit nothing else.

Rules: node:test and node:assert, no new dependencies; in-memory data only, never read or write data/db.json; pin what the code does TODAY, including behaviour that looks wrong, and start those test names with “CURRENT BEHAVIOUR:”.

Cover: (a) orders.list with mixed dates such as 15/03/2022, 30/01/2022 and 28/12/2021, in default order and with from/to filters passed as YYYY-MM-DD (what the date picker sends); (b) dates.normalizeDateKey; (c) ledger.recordSettlement for a customer with totalSettled 1200 and balance ₹1,232.01, once with a numeric amount (500) and once with a string amount ("500", what a JSON request body can carry). Also pin what happens with 0, negative and non-numeric amounts.

Run node --test and show the output; every test must pass. Finish with a table: test name | what it pins | looks wrong (yes/no).

After the characterization tests pass, continue with the fix task:

My ticket: Order history sorting and date filter are broken, and Khata settlements corrupt customer balances.
Correct behaviour: orders sorted newest first by real date; from/to filters correct for DD/MM/YYYY data; settlement amounts treated as numbers and invalid amounts rejected, so Meera’s balance becomes ₹732.01.

1. Record checksums of data/db.json and package-lock.json (or its absence). Make a temporary copy of this ZIP-extracted project using commands appropriate to my OS. Exclude node_modules. Install dependencies and run the COPY on an available port. Reproduce the bug there; never mutate the original data/db.json.
2. Add a test for the correct behaviour in test/orders-ledger.test.js. Run it and show it failing.
3. Make the smallest fix, only in lib/orders.js (list only), lib/dates.js, lib/ledger.js, routes/customers.js. No refactors or new dependencies. Ask if another source file is necessary.
4. Update only characterization tests recording the old behaviour; explain which and why.
5. Run node --test in the workshop folder; all tests must pass. Compare data/db.json and package-lock.json against checksums recorded before this step; keep both unchanged.
6. Review the changes, address findings, and verify the fixed behaviour in the temporary copy. Stop the temporary server when finished.
