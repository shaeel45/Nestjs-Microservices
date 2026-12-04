learn_md_content = """# Learning Guide: NestJS E-Commerce Microservices Architecture

Welcome to **Nestjs-Microservices**! This guide is designed to help developers, contributors, and learners understand the architectural patterns, engineering decisions, and practical workflows behind building a distributed e-commerce backend with **NestJS**, **TypeScript**, **Prisma**, and **PostgreSQL (Supabase)**.

---

## Table of Contents

1. [Core Architectural Concepts](#1-core-architectural-concepts)
2. [System Topology & Request Flow](#2-system-topology--request-flow)
3. [Deep Dive: Microservices Breakdown](#3-deep-dive-microservices-breakdown)
4. [Monorepo Engineering & Build Isolation](#4-monorepo-engineering--build-isolation)
5. [Database-per-Service Pattern with Prisma & Supabase](#5-database-per-service-pattern-with-prisma--supabase)
6. [Inter-Service Communication (HTTP vs. TCP)](#6-inter-service-communication-http-vs-tcp)
7. [Search & Autocomplete Architecture](#7-search--autocomplete-architecture)
8. [Step-by-Step Local Setup & Testing](#8-step-by-step-local-setup--testing)
9. [Key Engineering Takeaways & Best Practices](#9-key-engineering-takeaways--best-practices)

---

## 1. Core Architectural Concepts

In a traditional **monolithic** backend, all business domains (authentication, users, products, inventory, orders, promotions) share a single codebase, memory space, and database schema. While easy to start, monoliths suffer from tight coupling, risky deployments, and uneven scaling.

This repository demonstrates a **Modular Microservices Monorepo**:
- **Domain-Driven Boundaries:** Each business capability lives as an independent NestJS application under `apps/`.
- **Fault & Schema Isolation:** A heavy product search query or a schema migration in `products` will not lock tables or degrade performance in `auth` or `orders`.
- **Independent Build & Deploy Targets:** Services can be compiled, tested, and scaled individually without bundling unrelated domain logic.

---

## 2. System Topology & Request Flow

Clients (web storefronts, mobile apps, or API tools) never communicate directly with internal microservices. Instead, all external traffic enters through the **API Gateway**:

```text
[Client / Storefront]
         │
         ▼  (HTTP / REST + JWT Bearer Token + Multipart Uploads)
┌─────────────────────────────────────────────────────────┐
│                     API Gateway                         │
│  • JWT Authentication Guard                             │
│  • Request Validation & Payload Transformation          │
│  • Static File Serving (/uploads/products)              │
└────────┬─────────┬─────────┬─────────┬─────────┬────────┘
         │         │         │         │         │
         ▼         ▼         ▼         ▼         ▼   (NestJS TCP Transport)
     [Auth]    [Users]  [Products] [Inventory] [Orders]  [Promo Codes]
         │         │         │         │         │
         ▼         ▼         ▼         ▼         ▼   (Isolated Prisma Clients)
   (Auth DB) (Users DB) (Prod DB)  (Inv DB)  (Ord DB)   (Promo DB)
