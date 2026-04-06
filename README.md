# FinFlow Finance Dashboard

Modern fintech-style dashboard built with React, Tailwind CSS, Framer Motion, and Recharts. The app simulates a financial tracking interface with realistic mock data and no backend dependency.

## Overview

FinFlow provides a premium, responsive UI inspired by modern analytics products. It includes summary cards, animated charts, role-based controls, transaction management, insights, CSV export, theme switching, and local persistence.

## Features

- Dashboard overview cards:
  - Total Balance
  - Total Income
  - Total Expenses
  - Animated counters and hover effects
- Animated charts using Recharts:
  - Monthly balance trend (line chart)
  - Expense distribution (pie chart)
  - Responsive layout and tooltips
- Transactions table:
  - Search
  - Category filter
  - Type filter
  - Sorting (date, amount, category, type)
  - Mobile-friendly horizontal scroll
- Role-based UI simulation:
  - Viewer: read-only transaction visibility
  - Admin: add, edit, delete transactions
- Insights cards:
  - Highest spending category
  - Month-over-month comparison
  - Expense percentage change
- State management with Context API:
  - Transactions
  - Filters
  - Role selection
  - UI state
- Persistence:
  - Transactions, role, and dark mode saved in localStorage
- UI enhancements:
  - Loading skeleton
  - Add/Edit modal popup
  - Toast notifications
  - Smooth transitions and hover animations
- Empty states:
  - No transactions
  - No filter results
- CSV export for filtered transactions

## Tech Stack

- React.js (TypeScript)
- Tailwind CSS (v4)
- Framer Motion
- Recharts
- React Context API
- LocalStorage
- Vite

## Project Structure

```text
src/
  components/
    charts/
    insights/
    layout/
    overview/
    transactions/
    ui/
  context/
  data/
  hooks/
  pages/
  utils/
```

## Installation

1. Install dependencies:

```bash
npm install
```

2. Start development server:

```bash
npm run dev
```

3. Build for production:

```bash
npm run build
```

4. Preview production build locally:

```bash
npm run preview
```

## Deployment (Vercel / Netlify)

This app is deployment-ready as a static Vite build.

- Build command: `npm run build`
- Output directory: `dist`

### Vercel

- Import repository
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`

### Netlify

- Connect repository
- Build command: `npm run build`
- Publish directory: `dist`

## Notes

- Mock financial data is generated in `src/data/mockTransactions.ts`.
- No backend/API integration is required.
- Dark mode, role, and transactions persist in browser storage.
