# Marilyne — The Online Shop

A fashion e-commerce storefront built with React and Redux Toolkit. Users can browse a catalog of clothing items, add or remove them from a cart, and view a live cart summary with a running total.

---

## Features

- Product catalog with images, descriptions, and prices
- Add to cart / increment and decrement quantities
- Cart modal rendered via React Portal
- Live cart item count displayed in the header
- Fully typed Redux store with typed dispatch and selector hooks

---

## Tech Stack

| Library | Version | Role |
|---|---|---|
| [React](https://react.dev) | 19 | UI rendering |
| [React DOM](https://react.dev) | 19 | DOM rendering, `createPortal` for the cart modal |
| [Redux Toolkit](https://redux-toolkit.js.org) | 2 | Global state management (cart slice) |
| [React Redux](https://react-redux.js.org) | 9 | React bindings for the Redux store |
| [TypeScript](https://www.typescriptlang.org) | 5.9 | Static typing across the entire codebase |
| [Vite](https://vite.dev) | 7 | Dev server and production bundler |

---

## Repository Structure

```
marilyne-the-online-shop/
├── public/
│   └── logo.png               # Brand logo displayed in the header
├── src/
│   ├── assets/                # Product images (JPG)
│   ├── components/
│   │   ├── Header.tsx         # Top bar with logo, title, and cart button
│   │   ├── Shop.tsx           # Product grid wrapper
│   │   ├── Product.tsx        # Individual product card
│   │   ├── Cart.tsx           # Cart modal (rendered via React Portal)
│   │   └── CartItems.tsx      # Cart item list with +/- controls and total
│   ├── store/
│   │   ├── store.ts           # Redux store configuration
│   │   ├── cart-slice.ts      # Cart state, addToCart and removeFromCart reducers
│   │   └── hooks.ts           # Typed useCartDispatch and useCartSelector hooks
│   ├── dummy-products.ts      # Static product catalog data
│   ├── App.tsx                # Root component — composes Provider, Header, Shop
│   ├── main.tsx               # Entry point — mounts App into the DOM
│   ├── App.css                # Component-scoped styles
│   └── index.css              # Global styles
├── index.html                 # HTML shell with #root and #modal mount points
├── vite.config.ts
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── eslint.config.js
└── package.json
```

---

## Architecture

The app follows a straightforward unidirectional data flow:

```
User interaction
      │
      ▼
  Component
  (Product / CartItems)
      │  dispatches action
      ▼
  Redux Store  ◄──────  cart-slice
  (cart state)           addToCart
      │                  removeFromCart
      │  selector
      ▼
  Component re-renders
  (Header badge, CartItems list)
```

**State management** lives entirely in a single Redux slice (`cart-slice.ts`). The slice uses Immer (bundled with Redux Toolkit) so reducers can be written with direct mutation syntax while remaining immutable under the hood.

**Typed hooks** (`useCartDispatch`, `useCartSelector`) wrap the standard React Redux hooks with the store's concrete types, keeping component code free of manual type assertions.

**The cart modal** is mounted outside the main React tree into a dedicated `#modal` div (defined in `index.html`) using `ReactDOM.createPortal`. This avoids CSS stacking-context issues without extra z-index management.

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+

### Install dependencies

```bash
npm install
```

### Run the development server

```bash
npm run dev
```

The app is available at `http://localhost:5173` by default.

### Build for production

```bash
npm run build
```

The output is written to `dist/`.

### Preview the production build locally

```bash
npm run preview
```

### Lint

```bash
npm run lint
```
