# Giorgi Robitashvili

Backend engineer building APIs and commerce systems with Java, Kotlin, Spring Boot, and TypeScript. These projects show how I work with stateful business rules, real-time APIs, and tenant isolation.

## Commerce Engine

Commerce Engine is a shared backend for multiple storefronts. It handles product configuration, checkout, and content publishing through an HTTP API. Each storefront keeps its own frontend, catalog, and shop database.

The engine resolves the shop on each request and checks staff membership before granting access. A staff identity can belong to multiple shops, while each shop keeps its data in a separate PostgreSQL database. A live cross-shop isolation check exercises those boundaries.

## Selected projects

- [Bookshop API](https://github.com/giorobota/bookshop) models inventory, bundle pricing, and loyalty redemption. PostgreSQL integration tests exercise rollback and concurrent orders competing for the last copy.
- [Cars GraphQL API](https://github.com/giorobota/cars) uses Kotlin and Spring GraphQL for catalog queries, mutations, and live updates. Its schema tests run a mutation and observe the subscription event.
- [Currency Information](https://github.com/giorobota/currency-information) decodes market events over WebSockets. A local test server makes the ingestion path reproducible without a live exchange.
