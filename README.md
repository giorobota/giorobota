# Giorgi Robitashvili

Backend engineer building APIs and commerce systems with Java, Kotlin, Spring Boot, and TypeScript. These projects show how I work with stateful business rules, real-time APIs, and tenant isolation.

## Selected projects

- [Bookshop API](https://github.com/giorobota/bookshop) models inventory, bundle pricing, and loyalty redemption. PostgreSQL integration tests exercise rollback and concurrent orders competing for the last copy.
- [Cars GraphQL API](https://github.com/giorobota/cars) uses Kotlin and Spring GraphQL for catalog queries, mutations, and live updates. Its schema tests run a mutation and observe the subscription event.
- [Currency Information](https://github.com/giorobota/currency-information) decodes market events over WebSockets. A local test server makes the ingestion path reproducible without a live exchange.

## Commerce Workspace

A shared commerce backend serves several storefronts with separate product catalogs, content, and staff access. The applications use the engine's HTTP API, and the engine owns database access and schema migrations.

The main design challenge was sharing product, checkout, and publishing logic without sharing shop data. The engine resolves an explicit shop context for each request, selects the corresponding database, and checks staff membership when authorizing access. A shared staff identity can belong to more than one shop, while each shop retains a separate database. The workspace includes migrations and a live cross-shop isolation check so those boundaries can be exercised in development.
