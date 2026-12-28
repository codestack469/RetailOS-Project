# Technology comparison

All choices below are proposals. No dependencies have been installed.

| Layer | Options | Proposed choice | Reason and trade-off |
|---|---|---|---|
| Interface | Plain HTML and JavaScript, React with Vite | React with Vite | Interactive stock forms and lists, with added build setup |
| Backend | Node with Express, a framework such as Django | Node with Express | JavaScript experience may help, with more conventions to choose |
| Language | JavaScript, TypeScript | TypeScript | Explicit types can clarify data shapes, with a compilation step |
| Storage | PostgreSQL, SQLite | PostgreSQL | Related records and transactions, with a separate database service to manage |
| Data access | SQL directly, Prisma | Prisma | Schema and generated client, with an additional tool to learn |

## Evidence to collect

Confirm experience, hosting cost and setup needs with the owner. Compare alternatives using the same criteria. Try a stock movement transaction after stack approval. Record results and revisit choices if setup or deployment exceeds the project budget.

## Draft frontend matrix

These are illustrative ratings from 1 to 5. The owner should review them. They have no measured evidence yet.

| Criterion | Weight | React with Vite | Plain HTML and JavaScript |
|---|---:|---:|---:|
| Interactive dashboard | 40% | 5 | 3 |
| Setup simplicity | 25% | 3 | 5 |
| Current familiarity | 25% | 3 | 3 |
| Public page rendering | 10% | 2 | 3 |
| Weighted total | 100% | 3.7 | 3.5 |

Multiply each rating by its weight and add the results. If setup simplicity rises to 40% and dashboard fit falls to 25%, the scores become 3.4 and 3.8. The recommendation depends on how much setup matters. Confirm familiarity and priorities before choosing.
