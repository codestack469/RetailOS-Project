# Decision log

## D01 — Release scope
- Date: 2026-12-26
- Status: proposed for owner review
- Owner: shop owner
- Context: one clothing section is manageable for a resume project.
- Alternatives: cover all clothing sections immediately, or start with jeans.
- Choice: start with jeans and the stock journey.
- Consequence: other shop operations remain outside V1.
- Revisit when: the core journey works in a real week of use.

## D02 — Application stack
- Date: 2026-12-26
- Status: accepted.
- Owner: shop owner
- Alternatives: see [technology comparison](TECH_STACK.md).
- Choice: Next.js frontend, separate Express backend using JavaScript, MongoDB storage and the official MongoDB Node.js driver.
- Rationale: see the comparisons and assumptions in TECH_STACK.md.
- Consequence: the team must plan MongoDB transactions, application validation and deployment of the API.
- Revisit when: deployment needs or stock transaction experiments reveal a limitation.

## D03 — Save target
- Date: 2026-12-26
- Status: proposed
- Owner: shop owner
- Alternatives: agree a slower target after measuring the shop workflow.
- Choice: 95 of 100 sales confirmed within two seconds under an agreed workload.
- Consequence: workload and measurement setup remain open.
- Revisit when: the owner defines a realistic workload.
