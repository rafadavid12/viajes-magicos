# Viajes Mágicos

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=typescript)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe)

Travel web app built with Next.js and TypeScript.

Browse destinations and travel packages, create an account, and manage
your trips and profile. Payments are processed with Stripe, and
authentication and data run on Firebase.

## Live demo

https://viajes-magicos.vercel.app

## Features

- Browse destinations and travel packages
- User accounts with profile management
- Trip management (my trips)
- Secure checkout with Stripe

## Tech stack

- **Framework:** Next.js 16, React 19, TypeScript
- **Styling:** Tailwind CSS
- **Backend:** Firebase (Auth, Firestore, Storage), NextAuth
- **Payments:** Stripe

## Routes

- `/` — Home
- `/destinos` and `/destino` — Destinations
- `/paquetes` — Travel packages
- `/login` and `/perfil` — Account and profile
- `/mis-viajes` — My trips
- `/pago-exitoso` — Successful payment

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Build

```bash
npm run build
npm start
```
