# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # install dependencies
npm run dev       # start dev server at http://localhost:5173
npm run build     # production build
npm run lint      # ESLint
npm run preview   # preview production build
```

## Architecture

React + Vite app. No routing, no backend — all data lives in `useState` (not persisted).

**Component tree:**
- `App` — holds the `transactions` array in state, passes it down to children
  - `Summary` — receives `transactions`, computes and displays totalIncome, totalExpenses, and balance
  - `TransactionForm` — owns its own form state, calls `onAdd(transaction)` prop on submit
  - `TransactionList` — receives `transactions`, owns its own filter state, renders the filtered table

**Transaction shape:** `{ id, description, amount, type, category, date }` where `type` is `"income"` or `"expense"` and `amount` is a number.

**Categories:** fixed list defined in both `TransactionForm` and `TransactionList` — `food`, `housing`, `utilities`, `transport`, `entertainment`, `salary`, `other`.

**Styling:** plain CSS in `src/App.css`. Classes `income-amount`, `expense-amount`, and `balance-amount` control color for financial figures.
