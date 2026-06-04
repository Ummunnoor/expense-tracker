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

Single-file React app (`src/App.jsx`) with all state and logic in one component. No routing, no backend — all data lives in `useState` (not persisted).

**State shape:** each transaction has `{ id, description, amount, type, category, date }` where `type` is `"income"` or `"expense"` and `amount` is stored as a string (known bug — causes incorrect totals since string concatenation is used instead of numeric addition).

**Categories:** fixed list — `food`, `housing`, `utilities`, `transport`, `entertainment`, `salary`, `other`.

**Styling:** plain CSS in `src/App.css`. Classes `income-amount`, `expense-amount`, and `balance-amount` control color for financial figures.
