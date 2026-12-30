# Technology comparison

All choices are proposed. No dependencies have been installed or measured in this project. The comparisons below use documentation and assumptions about a small shop. Confirm the owner's experience, device and hosting budget before accepting them.

## Interface

React provides components and state for forms and lists. Vite provides the development server and production build. Plain HTML and JavaScript need less setup but require manual coordination of changing views.

Propose React with Vite for the stock dashboard. Reconsider if the interface stays very small.

Sources [React quick start](https://react.dev/learn), [Vite guide](https://vite.dev/guide/).

## Backend and language

Node runs JavaScript on the server. Express maps requests to handlers. Django provides more built in conventions and administration, with a Python backend to maintain. Propose Node with Express if JavaScript familiarity is confirmed.

TypeScript checks types during development. JavaScript has less build setup. Propose TypeScript for shared shapes such as sale lines and movements. Runtime input still needs validation.

Sources [Node introduction](https://nodejs.org/learn/getting-started/introduction-to-nodejs), [Express routing](https://expressjs.com/en/guide/routing/), [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html), [Django overview](https://www.djangoproject.com/start/overview/).

## Storage

PostgreSQL supports related tables and transactions. SQLite is simpler to run locally and can suit a small single application. A shared server introduces deployment work but fits the proposed owner and salesman workflow.

Propose PostgreSQL if both users need concurrent access. Reconsider SQLite if the shop needs a local single device setup and simplicity dominates.

Sources [PostgreSQL transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html), [SQLite use cases](https://www.sqlite.org/whentouse.html).

## Data access

Prisma provides a schema and generated data client. Direct SQL gives explicit control over queries and requires more handwritten mapping. Propose Prisma if its transaction and query support fits the stock rules. Verify concurrent sales with the chosen implementation before relying on it.

Source [Prisma transactions](https://www.prisma.io/docs/orm/fundamentals/transactions).

## Draft frontend matrix

Illustrative ratings from 1 to 5. These are assumptions for review, not measurements.

| Criterion | Weight | React with Vite | Plain HTML and JavaScript |
|---|---:|---:|---:|
| Interactive dashboard | 40% | 5 | 3 |
| Setup simplicity | 25% | 3 | 5 |
| Current familiarity | 25% | 3 | 3 |
| Public page rendering | 10% | 2 | 3 |
| Weighted total | 100% | 3.7 | 3.5 |

Multiply ratings by weights and add. With dashboard fit at 25% and setup at 40%, scores become 3.4 and 3.8. Confirm the ratings with the owner.

## Other comparisons

| Decision | Criteria | Proposed option | Alternative | Evidence still needed |
|---|---|---|---|---|
| Backend | Familiarity and setup | Node with Express | Django | Confirm language experience and setup effort |
| Storage | Shared access and operation | PostgreSQL | SQLite | Confirm device layout and hosting budget |
| Data access | Query control and maintenance | Prisma | Direct SQL | Compare a sale transaction and its concurrency behaviour |
| Language | Type feedback and build effort | TypeScript | JavaScript | Compare a sale data model and setup effort |

These comparisons are qualitative. After stack approval, record experiment results and revisit any choice that fails the stock rules or exceeds the budget.

## Additional tools

Start with one application and manual refresh. Revisit caching, live updates or separate services only if measured needs justify them.
