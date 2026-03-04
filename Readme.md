# MERN E-Commerce Template (Educational Project)

This repository is an **educational e-commerce example** built as a reusable template.
It is free to use for anyone who wants a starter project for learning or building quickly.

## Purpose

This project is designed to showcase software engineering skills through:

- Clear full-stack separation (`frontend` / `backend`)
- Layered backend architecture (routes -> controllers -> services -> repositories)
- Role-based client/admin experiences
- Reusable frontend structure for scalable features

## Important Note About the Frontend Stack

The current frontend is built with **React** (not Angular).

However, the project structure follows principles Angular developers also value:

- strong separation of concerns
- route-based modules
- feature-oriented organization
- reusable shared components

So this repo can still be used to demonstrate how you design a maintainable, modular frontend architecture.

## Tech Stack

### Frontend (`/frontend`)

- React
- React Router
- Context API (auth + cart)
- Tailwind CSS
- Service/API abstraction

### Backend (`/backend`)

- Node.js + Express
- MongoDB + Mongoose
- JWT authentication + role guards
- Joi validation
- Multer (upload)
- Nodemailer (email flows)

## Project Structure

```text
MERN-e-commerce/
  frontend/
    src/
      api/            # HTTP clients per domain (public/client/admin)
      components/     # Shared UI and layout components
      contexts/       # Global state providers (Auth, Cart)
      hooks/          # Feature-focused custom hooks
      pages/          # Screen-level components by role
      router/         # Public/Admin/Client route trees + guards
      services/       # Frontend service layer
  backend/
    src/
      config/         # DB and JWT config
      routes/         # Route registration by scope
      controllers/    # HTTP request/response handlers
      services/       # Business logic
      repositories/   # Data access layer
      models/         # Mongoose models
      validators/     # Joi schemas
      middlewares/    # Auth, validation, error, upload
      utils/          # Shared helpers (email, etc.)
```

## Architecture Highlights

### 1) Layered Backend Flow

Each backend feature follows a predictable pipeline:

`Route -> Controller -> Service -> Repository -> Model`

This keeps responsibilities explicit and reduces coupling.

### 2) Frontend by Access Domain

Routing is split into:

- `PublicRoutes`
- `ClientRoutes`
- `AdminRoutes`

This is useful for real-world systems with different user roles and permission boundaries.

### 3) Shared State + Guards

- `AuthProvider` controls authentication state
- `CartProvider` controls shopping-cart state
- `ProtectedRoute` enforces role-based navigation

### 4) Validation-First API Design

Request payloads are validated with Joi before business logic executes, improving API safety and predictability.

## Main Features

- Authentication (register, login, account activation)
- Password reset flow
- Product listing and product details
- Category management (admin)
- Product management (admin)
- User management (admin)
- Cart, checkout, and order flow (client)
- Dashboard stats endpoint (admin)

## Getting Started

## 1. Clone

```bash
git clone <your-repo-url>
cd MERN-e-commerce
```

## 2. Backend Setup

```bash
cd backend
npm install
copy .env.example .env
npm run dev
```

Required backend env values (from `.env.example`):

- `PORT`
- `MONGO_URI`
- `JWT_SECRET`
- `FRONTEND_URL`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASS`

## 3. Frontend Setup

Open a second terminal:

```bash
cd frontend
npm install
copy .env.example .env
npm start
```

Required frontend env value:

- `REACT_APP_API_URL`

## API Base Paths

- Public API: `/api/*`
- Admin API: `/api/admin/*`
- Client API: `/api/client/*`

## Who Can Use This Template

Anyone can use this project as a free starter template for:

- portfolio demonstrations
- learning full-stack patterns
- bootstrapping an e-commerce MVP

Attribution is appreciated but not required.

## Suggested Portfolio Positioning

If you showcase this project, emphasize:

- your architecture decisions
- your separation of domain concerns
- your security and validation approach
- your scalability-ready folder structure

## Future Improvements

- Add automated tests (unit + integration + e2e)
- Add Dockerized local development
- Add CI pipeline (lint, test, build)
- Add payment integration (Stripe/PayPal)
- Add i18n and accessibility audit
