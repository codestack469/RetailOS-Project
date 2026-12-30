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
- F08. Proposed role split. The salesman records sales and views stock. The owner manages products, receipts, minimums and adjustments. Confirm exchange permissions with the owner before implementation.
- F09. Proposed for review. Record a physical count, compare it with the recorded quantity and save an adjustment with a reason. Reject a missing reason without changing stock.

## Acceptance examples

- F01: Creating the same product, size and colour combination twice leaves one variant.
- F02: Receiving three units adds three to the balance and creates one movement. A negative receipt creates none.
- F03: Selling two from five leaves three. Selling six from five leaves five and creates no sale.
- F04: Returning one size and issuing another records both movements. If the replacement is unavailable, neither is saved.
- F05: A history entry identifies the variant, quantity, time and reason. Corrections add a new entry.
- F06: A variant with two units and a minimum of three appears in the low stock list. At three units it does not.
- F07: A period report counts sales and returns within the chosen dates. Define the shop time zone and whether unsold products appear before implementation.
- F08: Confirm the role list with the owner and record examples of allowed and unavailable actions.
- F09: A count of seven against nine records a difference of minus two once the owner supplies a reason.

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
