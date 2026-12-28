# Requirements

## Problem

The owner currently uses paper bills and has no reliable view of remaining stock. The owner reports difficulty spotting shortages. Unrecorded movements are a concern whose extent is unknown. Verify the frequency and impact through a week of counts and movement records.

## Functional requirements

- F01. The owner can create a product and its size and colour variants. A duplicate combination is rejected without creating a second variant.
- F02. The owner can record opening stock once per variant and receive additional units. Positive whole quantities create dated movements. Invalid quantities create no movement.
- F03. A sale records a variant and quantity and reduces available stock. Reject quantities above available stock without changing stock.
- F04. An exchange records returned and replacement variants and quantities. Both movements must succeed together. Reject a replacement with insufficient stock.
- F05. The owner can view dated movements for each variant, including the reason and related sale or exchange. Each recorded stock change must be explainable.
- F06. The owner can set a minimum for each variant and view variants below their minimum. Reject negative minimums.
- F07. The owner can view top and slow sellers for a selected period. Proposed measure is units sold minus returns, grouped by product. Agree how to treat products with zero sales.
- F08. The salesman has limited access. The owner must define permitted actions before implementation.
- F09. Proposed for review. Record a physical count and an explained adjustment so differences can be reconciled.

## Nonfunctional requirements

These targets are proposed for owner review. They have not been measured.

- N01 Performance. Aim for 95 of 100 sales to confirm within two seconds of submission. Measure on the shop device with the expected number of products and active users. Agree those numbers before testing.
- N02 Reliability. A failed save must leave no partial sale or stock movement. Simulate a failure during the save and check both records afterward.
- N03 Stock consistency. When two sales compete for the last unit, only one may succeed. Run both requests together and check the final quantity and movement history.
- N04 Usability. After a short demonstration, the owner should be able to record a sale and find its history without help. Observe one attempt and record any points of confusion.
- N05 Recovery. Restore a backup into a separate database and compare product quantities and movement counts with the backup source. Agree how often to back up before shop use.
- N06 Maintainability. Keep stock rules in one shared module. Check that a change to a stock rule can be verified with focused automated tests.

## Scope

Success means a week of real use produces a physical count matching recorded stock or a recorded explanation for each difference.

Deferred are suppliers, customer profiles, employee management, GST billing, barcodes, multiple shops and forecasting.
