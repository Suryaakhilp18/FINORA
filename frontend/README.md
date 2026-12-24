# FINORA · Web dashboard

A React interface for exploring spending decisions, savings goals and financial stress scenarios.

![React](https://img.shields.io/badge/React-202C3B?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-6141C8?style=for-the-badge&logo=vite&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-086C87?style=for-the-badge&logo=tailwindcss&logoColor=white)

[**Project setup**](../README.md) · [**Pages**](./src/pages/) · [**API layer**](./src/services/api.ts)

## Start the dashboard

From `frontend/` with Node.js and npm installed, run the following commands.

```sh
npm ci
npm run dev
```

Start the [Python API](../README.md) to use backend calculations. To change the development endpoint, set `VITE_API_URL` in `frontend/.env.local` and restart Vite. The default is `http://localhost:8000`. Browser variables are public.

## Trace a spending decision

1. Open [Before You Pay](./src/pages/BeforeYouPayPage.tsx) and enter a proposed purchase.
2. Inspect the assumptions in [Show Math](./src/components/ShowMathModal.tsx).
3. Change a value in the [simulator](./src/components/WhatIfSimulator.tsx) and compare the [timeline](./src/components/FinancialTimelineChart.tsx).

If a response looks unchanged, check the browser network panel. The client includes [fallback data](./src/services/fallbackData.ts) for demonstrations.

Run `npm run lint` and `npm run build` for checks. Use `npm run preview` to inspect the build.
