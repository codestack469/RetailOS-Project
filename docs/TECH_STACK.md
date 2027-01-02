# Technology comparison

The owner chose Next.js for the frontend, a separate Express backend using JavaScript and MongoDB for storage. No dependencies have been installed yet.

## Frontend

Next.js uses React and provides routing and page rendering. Use it for the stock dashboard, forms and reports. Plain HTML and JavaScript require less setup but more manual coordination of views.

Source [Next.js App Router](https://nextjs.org/docs/app).

## Backend

The owner chose a separate Express API using JavaScript on Node.js. Next.js calls the API to record sales and read stock. This keeps backend responsibilities in their own application and requires deploying both applications. Next.js route handlers were considered as an alternative.

Source [Express routing](https://expressjs.com/en/guide/routing/).

## Storage

MongoDB stores documents in collections. Propose separate collections for products, variants, sales, exchanges, counts and movements. Related writes can use a transaction on a supported deployment. Plan for a replica set or supported managed deployment when using multi-document transactions.

A relational database offers explicit table relationships. MongoDB is the owner's choice. Verify the stock rules and report queries with the proposed model before implementation.

Sources [MongoDB transactions](https://www.mongodb.com/docs/manual/core/transactions/), [Node.js driver](https://www.mongodb.com/docs/drivers/node/current/).

## Database client

The owner chose the official MongoDB Node.js driver. It provides direct access to collections, queries and transactions from JavaScript. Mongoose was considered for its application schemas and model methods. With the driver, define and validate the application data rules explicitly. Verify transaction behaviour after dependency approval.

## Decision evidence

The choices above reflect owner direction and documentation review. No performance or deployment experiment has run. After dependency approval, verify a sale, an exchange and competing sales against the selected database setup.

Start with manual refresh. Revisit additional services if a measured need arises.
