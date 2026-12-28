# Architecture and data

## Proposed request path

The owner enters a sale in the browser. The server validates the inputs and the available quantity. The database saves the sale and stock movement together. The response confirms the saved record and the screen refreshes the quantity. If saving fails, show the error and preserve the input. If the response is lost, provide a way to check the recorded transaction before retrying.

## Proposed data model

| Entity | Key | Links and rules |
|---|---|---|
| Product | id | Required name |
| Variant | id | Product reference, unique size and colour per product, nonnegative minimum |
| Stock movement | id | Variant reference, signed quantity, reason, timestamp, related transaction |
| Sale | id | Timestamp and sale lines |
| Sale line | id | Sale and variant references, positive quantity |
| Exchange | id | Returned and replacement variant references and quantities |
| Count | id | Variant reference, counted quantity, time and explanation if accepted |

Stock can be calculated from movements. If a stored balance is added, update it in the same transaction as the movement. Concurrent sales must not both spend the same available units. Preserve movement history when correcting an error by recording a compensating movement.

A product has many variants. A variant has many movements. Decide how to link actors and exchanges when access and exchange rules are agreed. Avoid deleting records referenced by history.

## Worked journey

A jeans variant starts with ten units. A sale of two leaves eight. An exchange returning one unit of that variant and issuing one of another size leaves nine in the first variant and reduces the second by one. Show the movements beside their transaction references.

If the sale quantity is missing, preserve the form and show a field error. If stock is insufficient, show the available quantity and save nothing. If the database save fails, roll back the sale and movement. If confirmation is lost, let the owner check the transaction before retrying. A stable request identifier could prevent duplicate saves on retry.
