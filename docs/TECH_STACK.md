# Technology comparison

The owner chose Next.js for the frontend, MongoDB for storage and JavaScript for the backend. No dependencies have been installed yet.

## Frontend

Next.js uses React and provides routing and page rendering. Use it for the stock dashboard, forms and reports. Plain HTML and JavaScript require less setup but more manual coordination of views.

Source [Next.js App Router](https://nextjs.org/docs/app).

## Backend

Use JavaScript on Node.js. Express remains a proposed way to organize the API. Next.js route handlers are another option if the owner prefers one application to deploy. A separate Express API would make the boundary explicit but adds deployment work.

Source [Express routing](https://expressjs.com/en/guide/routing/).

## Storage

MongoDB stores documents in collections. Propose separate collections for products, variants, sales, exchanges, counts and movements. Related writes can use a transaction on a supported deployment. Plan for a replica set or supported managed deployment when using multi-document transactions.

A relational database offers explicit table relationships. MongoDB is the owner's choice. Verify the stock rules and report queries with the proposed model before implementation.

Sources [MongoDB transactions](https://www.mongodb.com/docs/manual/core/transactions/), [Node.js driver](https://www.mongodb.com/docs/drivers/node/current/).

## Database client

The official MongoDB Node.js driver is a candidate. Mongoose is another option for defining application schemas. The owner has not chosen a client. Compare validation, transaction support and maintenance before adding a dependency.

## Decision evidence

The choices above reflect owner direction and documentation review. No performance or deployment experiment has run. After dependency approval, verify a sale, an exchange and competing sales against the selected database setup.

Start with manual refresh. Revisit additional services if a measured need arises.
