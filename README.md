# IntelliShop: e-commerce with AI product recommendations

A full-stack e-commerce backend and storefront where product recommendations come from **vector similarity search in PostgreSQL**, using Gemini embeddings.

## Features

- **Similar products**: for a given product, finds the nearest items in the same category by embedding distance (`pgvector`, the `<#>` operator)
- **Search by description**: describe what you want in plain words. The text is embedded with Gemini and matched against the product embeddings.
- **Catalog**: products, categories, stock and images
- **Cart and orders**: one cart per user, order lifecycle `pending → paid → shipped → delivered / cancelled`
- **Reviews**: 1–5 star ratings, one review per user per product
- **Auth**: JWT in cookies, bcrypt passwords, roles `customer` / `admin` / `guest`
- **Storefront**: animated React landing site (hero, featured products, journal, craft sections)

## Tech stack

| Layer | Tech |
|---|---|
| Backend | Node.js, Express 5, TypeScript, raw SQL with `pg` |
| Database | PostgreSQL + pgvector, `node-pg-migrate` |
| AI | Google Gemini embeddings (`@google/generative-ai`) |
| Frontend | React 19, Vite, TypeScript, Tailwind CSS v4, Framer Motion |

## Project structure

```
├── controllers/   cart, orders, products, recommendation, reviews, users
├── routes/        auth, cart, order, product, recommendation, review
├── database/      schema.sql, seed.ts, db pool
├── migrations/
├── client/        React storefront
└── server.ts
```

## Getting started

```bash
npm install
npm run migrate                       # apply database migrations
npx ts-node-dev --transpile-only server.ts

cd client && npm install && npm run dev
```

`.env`:

```env
DATABASE_URI=postgresql://...
GEMINI_API_KEY=your_gemini_key
NODE_ENV=development
```
