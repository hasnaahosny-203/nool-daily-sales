# SPEC: Daily Sales Summary

## What it does
Reads orders.csv and prints, for each day, the number of paid orders,
the revenue in EGP, and the best-selling product by quantity.

## Input
orders.csv (UTF-8): order_id, date, customer, product, qty, unit_price, status
- date format: YYYY-MM-DD
- qty: whole number, 1 or more
- unit_price: decimal number, 0 or more

## Output
One line per day, oldest first:
`2026-11-28 | orders: 2 | revenue: 31.50 EGP | best: pen`

## Rules
1. Only rows with status "paid" count (compared after strip + lower-case).
2. Revenue = sum of qty x unit_price, Decimal, shown with 2 decimals, half-up.
3. A day that has rows but no paid orders still appears:
   `orders: 0 | revenue: 0.00 EGP | best: -`
4. Best seller = highest total qty among paid rows of that day.
   Tie -> the product name that comes first alphabetically.
5. A row with a bad qty, unit_price, or date is NOT dropped silently:
   print `WARNING order_id=<id>: <reason>`, skip the row, continue,
   and exit with code 1 at the end.
6. Empty file (or header only): print nothing, exit code 0.
7. Customer names may be Arabic; the file is read as UTF-8 (utf-8-sig).
8. The file path comes from the command line, not hard-coded.

## Edge cases
- Customer names in Arabic
- A day with only refunded orders
- A tie for best seller
- unit_price = "abc"
- Date written as 30/11/2026
- Empty file
- Rows in the file are not in date order

## Checks (input -> expected)
1. Two paid rows on 2026-11-28: pen qty 2 @ 10.50 and pen qty 1 @ 10.50
   -> `orders: 2 | revenue: 31.50 EGP | best: pen`
2. 2026-11-29 has only one row, status refunded, qty 1 @ 100.00
   -> `orders: 0 | revenue: 0.00 EGP | best: -`
3. A paid day with notebook qty 3 and pen qty 3 -> best: notebook
4. Row with unit_price "abc" -> warning with its order_id, other rows
   still printed, exit code 1
5. Row with date 30/11/2026 -> warning with its order_id, exit code 1
6. Empty file -> no output, exit code 0
7. File rows in order 12-03, 12-01, 12-02 -> printed 12-01, 12-02, 12-03
8. One paid row, qty 1 @ 0.125 -> revenue: 0.13 EGP (not 0.12)