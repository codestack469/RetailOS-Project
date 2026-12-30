# Engineering practices

- Keep stock rules in one business module. Use names such as quantity and availableQuantity.
- Validate required fields and whole quantities at the server boundary.
- Save a sale, its lines and movements together. Record corrections as new movements.
- Keep interface states clear. A sale form shows pending, success or a useful error and preserves inputs after failure.
- Use consistent names for product and variant references.
- Review changes and explain the rules before committing.

## Verification plan

For each requirement, cover success and failure. For example, selling six from five must leave stock at five. Check that an exchange rolls back both movements when replacement stock is unavailable. Check competing sales and restoration from backup.

No application commands are configured yet. Record actual commands and results when implementation exists.
