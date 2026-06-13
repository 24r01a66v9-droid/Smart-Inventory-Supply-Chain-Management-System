# Smart Inventory & Supply Chain Management System

A full-stack starter for inventory tracking, demand forecasting, supplier management, and automated alerts and reports.

## Tech Stack

- Next.js for the dashboard experience
- Node.js for the API layer
- PostgreSQL for operational data
- Redis for caching and alert coordination

## Project Structure

- `apps/web` - Next.js dashboard
- `apps/api` - Node.js API service
- `packages/shared` - shared types and helpers

## Getting Started

1. Copy `.env.example` to `.env` and set your local database values.
2. Start PostgreSQL and Redis with `docker compose up -d`.
3. Install dependencies with `npm install`.
4. Run both apps from the repository root with `npm run dev`, or start them separately with `npm run dev:api` and `npm run dev:web`.

## Scripts

- `npm run dev:web` - run the dashboard
- `npm run dev:api` - run the API service
- `npm run build` - build both apps
- `npm run lint` - lint both apps
- `npm run typecheck` - type-check the API service

## API Endpoints

- `GET /health` - service and dependency health
- `GET /inventory` - inventory snapshot
- `GET /suppliers` - supplier list
- `GET /forecast` - demand forecast series
- `GET /alerts` - generated alert feed
- `GET /reports` - operational summary report
