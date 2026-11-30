# Rangpur Rental Client — Equipment Rental Marketplace

A responsive equipment-rental marketplace where equipment owners can list tools and machines, while customers can discover equipment, make bookings, and pay online.

## Live Applications

- **Client:** https://rangpur-rental-client.vercel.app/
- **Backend API:** https://rangpur-rental-server.vercel.app/

## Homepage Preview

![Rangpur Rental homepage](./assets/rangpur-rental-homepage.jpg)

## Overview

Rangpur Rental is a full-stack project with a Next.js frontend and a separate Express.js REST API. It supports customer, owner, and admin workflows for equipment discovery, listing management, bookings, and payments.

## Key Features

- Browse approved equipment with server-side search, filters, and sorting.
- Register and sign in with email/password or Google using Better Auth.
- Support Customer, Owner, and Admin roles with JWT verification.
- Let owners create and manage equipment listings; admins review listing status.
- Save favorite equipment and check booking availability.
- Book equipment through a booking flow and complete payment with Stripe Checkout.
- Verify checkout sessions and record payment activity on the backend.
- View customer, owner, and admin dashboards with Recharts analytics.
- Upload listing images with ImgBB and switch between light and dark themes.

## Technology Stack

**Frontend**
- Next.js 16, React 19, TypeScript
- Tailwind CSS 4, Framer Motion
- Better Auth, Lucide React, Sonner
- Recharts, next-themes

**Backend**
- Node.js, Express.js
- MongoDB
- JWT verification with jose
- Stripe, CORS, dotenv

## Main Repositories

- **Client:** https://github.com/Nafsun-baust/rangpur-rental-client
- **Server:** https://github.com/Nafsun-baust/rangpur-rental-server

## Run Locally

### Frontend

```bash
git clone https://github.com/Nafsun-baust/rangpur-rental-client.git
cd rangpur-rental-client
npm install
npm run dev
```

Open http://localhost:3000.

### Backend

```bash
git clone https://github.com/Nafsun-baust/rangpur-rental-server.git
cd rangpur-rental-server
npm install
node index.js
```

Configure the backend environment variables before starting the server: `MONGODB_URI`, `STRIPE_SECRET_KEY`, and `CLIENT_URL`. The server also supports optional `DB_NAME` and `PORT` values.

---
Developed by **MD Nafsun Kabir**.
