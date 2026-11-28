# NestJS E-Commerce Microservices Architecture

A modular, scalable e-commerce backend built with **NestJS**, **TypeScript**, **Prisma**, and **PostgreSQL (Supabase)** in a monorepo architecture. 

This project replaces the default NestJS starter boilerplate with a real-world, production-minded microservices system designed for domain isolation, independent scaling, and clean inter-service communication.

Live API Deployment: [nestjs-microservices-i780.onrender.com](https://nestjs-microservices-i780.onrender.com/)

---

## Why I Chose Microservices Over a Monolith

Building an e-commerce platform involves domains with very different workloads, data models, and failure modes—for example, high-read product search and autocomplete vs. transactional order creation and inventory locking.

I structured this project as a microservices monorepo to solve three core engineering challenges:

1. **Strict Domain & Database Isolation:** Instead of sharing a single coupled database, each service owns its own Prisma configuration and database/schema boundary (`prisma/`, `deploy/`). A schema migration or heavy query in `products` will not lock or degrade `auth` or `orders`.
2. **Independent Build & Runtime Targets:** Each microservice has its own dedicated Nest CLI build configuration (`nest-cli.<service>.json`), allowing services to be compiled, debugged, and deployed independently without bundling unrelated domain code.
3. **Gateway-Centric Security & Routing:** The `api-gateway` acts as the single entry point for clients—handling JWT bearer authentication, multipart file uploads, and routing requests over TCP to internal microservices.

---

## Architecture & Service Breakdown

All applications live inside the [`apps/`](https://github.com/shaeel45/Nestjs-Microservices/tree/development/apps) directory and communicate via NestJS TCP transport behind the API Gateway:

| Service | CLI Config | Responsibility |
| :--- | :--- | :--- |
| **API Gateway** | [`nest-cli.api-gateway.json`](https://github.com/shaeel45/Nestjs-Microservices/blob/development/nest-cli.api-gateway.json) | Public HTTP entry point, JWT authentication guard, request routing, and static asset serving (`/uploads/products`). |
| **Auth** | [`nest-cli.auth.json`](https://github.com/shaeel45/Nestjs-Microservices/blob/development/nest-cli.auth.json) | User registration, login, credential validation, and token issuance. |
| **Users** | [`nest-cli.users.json`](https://github.com/shaeel45/Nestjs-Microservices/blob/development/nest-cli.users.json) | User profile management and account data persistence. |
| **Products** | [`nest-cli.products.json`](https://github.com/shaeel45/Nestjs-Microservices/blob/development/nest-cli.products.json) | Product catalog CRUD, image uploads, ranked full-text search, and storefront autocomplete suggestions. |
| **Inventory** | [`nest-cli.inventory.json`](https://github.com/shaeel45/Nestjs-Microservices/blob/development/nest-cli.inventory.json) | Stock tracking, availability checks, and inventory CRUD operations. |
| **Orders** | [`nest-cli.orders.json`](https://github.com/shaeel45/Nestjs-Microservices/blob/development/nest-cli.orders.json) | Order lifecycle management, checkout processing, and order history. |
| **Promo Codes** | [`nest-cli.promocodes.json`](https://github.com/shaeel45/Nestjs-Microservices/blob/development/nest-cli.promocodes.json) | Discount rules, promo code validation, and redemption management. |

### Why Separate `nest-cli.<service>.json` Configs?
During development, managing TypeScript path aliases, Prisma generated client outputs (`src/generated/prisma`), and isolated `tsconfig` builds across multiple apps in a single NestJS workspace caused cross-service compilation conflicts. Creating dedicated `nest-cli.<service>.json` files ensures:
- Each service compiles only its own entry point and dependencies.
- Build artifacts remain clean and predictable for deployment pipelines (such as Render and Docker/Compose setups in [`deploy/`](https://github.com/shaeel45/Nestjs-Microservices/tree/development/deploy)).
- Services can be started individually in development without booting the entire cluster.

---

## Development Journey & Engineering Milestones

This repository reflects an iterative, ground-up build across 27+ commits—solving real distributed-system hurdles along the way:

- **Monorepo & Transport Setup:** Bootstrapped NestJS microservices with TCP transport and configured Vitest (`vitest.config.ts`, `vitest.config.e2e.ts`) alongside Oxlint and Prettier.
- **Auth & Gateway Handshake:** Resolved cross-service `tsconfig` path resolution issues between `api-gateway`, `auth`, and `users` to establish end-to-end registration and login flows.
- **Catalog, Media & Search Engine:** Built the `products` service with multipart image upload handling (`uploads/products`) and implemented a tokenized, ranked search + lightweight autocomplete endpoint (`/products/search` and `/products/suggestions`).
- **Core Commerce Domains:** Expanded the cluster with dedicated `inventory`, `orders`, and `promocodes` microservices.
- **Database Per Service:** Refactored Prisma configurations and SQL queries so each microservice targets its own isolated database/schema rather than a shared monolithic schema.

---

## Products & Search API Reference

Start the **Products TCP Service** and the **API Gateway** with `PRODUCTS_DATABASE_URL` configured. Protected routes require a `Bearer` access token.

### Endpoints

| Method | Path | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/products` | Protected | List all products |
| `GET` | `/products/search` | Public | Ranked, tokenized product search with filtering |
| `GET` | `/products/suggestions` | Public | Lightweight autocomplete for storefront search bars |
| `GET` | `/products/:id` | Protected | Retrieve a single product by ID |
| `POST` | `/products` | Protected | Create a new product |
| `PATCH` / `PUT` | `/products/:id` | Protected | Update an existing product |
| `DELETE` | `/products/:id` | Protected | Delete a product |
| `POST` | `/products/:id/image` | Protected | Upload/replace product image (`multipart/form-data`, max 5 MB: JPEG, PNG, GIF, WebP) |

### Ranked Search & Autocomplete

```http
GET /products/search?q=oxford&limit=8&page=1&sortBy=relevance
```

- **Query Parameters:** `q` (required), `limit` (1–50, default `8`), `page` (default `1`), `sortBy` (`relevance`, `price-asc`, `price-desc`, `newest`, `rating`), `category`, `minPrice`, `maxPrice`, `inStock` (`true`), `suggestionLimit` (default `5`).
- **`/products/suggestions`** returns the same `query`, `total`, and `suggestions` payload (`products`, `categories`, `keywords`) without the paginated `data` array so header dropdowns stay fast while typing.

---

## Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Set up database connection URLs for each service (`AUTH_DATABASE_URL`, `USERS_DATABASE_URL`, `PRODUCTS_DATABASE_URL`, `INVENTORY_DATABASE_URL`, `ORDERS_DATABASE_URL`, `PROMOCODES_DATABASE_URL`) and JWT secrets in your `.env` file, then generate the Prisma clients:
```bash
npx prisma generate
```

### 3. Run Microservices
Start the API Gateway and individual microservices in separate terminals (or via deployment scripts in [`deploy/`](https://github.com/shaeel45/Nestjs-Microservices/tree/development/deploy)):
```bash
# Start API Gateway
npm run start:gateway

# Start individual domain services
npm run start:auth
npm run start:users
npm run start:products
npm run start:inventory
npm run start:orders
npm run start:promocodes
```

### 4. Run Tests
```bash
# Unit tests
npm run test

# End-to-end tests
npm run test:e2e
```
