# Architecture and data

## Proposed responsibilities

The browser displays stock, collects inputs and shows the result. The server applies stock rules and coordinates database writes. PostgreSQL is proposed for persistent records. The database is the source of the recorded balance.

## Proposed sale journey

1. The user selects a variant and enters a positive whole quantity.
2. The browser submits the sale to POST /sales and shows a pending state.
3. The server checks the input and available stock inside the stock update operation.
4. The database saves the sale, its lines and the stock movements in one transaction.
5. The server returns the saved sale number. The browser shows confirmation and refreshes stock.

If input is invalid, keep the form and show the field error. If stock is insufficient, save nothing and display the current quantity. If a write fails, roll back the whole transaction. If confirmation is lost, check the sale using its stable request identifier before retrying. Reusing that identifier should return the original result.

## Proposed data model

| Entity | Primary key | References and constraints |
|---|---|---|
| Product | id | Required style name |
| Variant | id | product_id references Product, unique product_id with size and colour, minimum at least zero |
| Sale | id | Timestamp, unique request identifier |
| Sale line | id | sale_id and variant_id references, positive whole quantity |
| Exchange | id | Timestamp, returned and replacement variant references and positive quantities |
| Stock movement | id | variant_id reference, signed nonzero quantity, reason, timestamp, related sale, exchange or count reference |
| Count | id | variant_id reference, nonnegative counted quantity, timestamp, explanation for adjustment |

One product has many variants. One sale has many lines. Each variant has many movements. A sale line or exchange can produce movements linked to its source record. Decide how to identify the actor when the owner agrees on roles.

## Stock rules

The balance is the sum of signed movements. Opening stock is recorded once. Receipts add units and sales subtract units. Exchanges add returned units and subtract replacement units. Counts record the observed quantity and any explained difference. Confirm how to handle returned items that cannot be sold.

Related writes must succeed together. Prevent two concurrent sales from both taking the last unit by checking and updating stock within a coordinated database transaction. The exact method remains to be selected and verified. If a balance is stored separately, update it in the same transaction as the movement.

Retain referenced records and correct mistakes with a new movement. Decide the rules for cancellations and returns before implementation.

## Worked example

A variant starts with ten units. A sale of two leaves eight. An exchange returns one of those units and issues one of another size. The first variant now has nine and the other has one fewer. The history links both exchange movements to the same exchange.

## Open design decisions

- Represent receipts and opening stock as movements with distinct reasons. Decide which receipt details the owner needs.
- Agree whether an exchange must reference an earlier sale and how to handle unsellable returns.
- Define report dates in the shop time zone. Decide whether zero sales count toward slow sellers.
- Decide how to handle a count while sales are still being recorded. A count needs a clear point in time to calculate its difference.
- Agree on a request identifier for each write and how a user finds a saved record after a lost reply.
