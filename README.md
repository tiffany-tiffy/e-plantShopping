# Paradise Nursery – e-plantShopping

Online plant shop built with React, Hooks and Redux Toolkit.

## Features
- Landing page with a **Get Started** button that opens the product listing
- Navbar with links to Home, Plants and Cart; cart icon shows the total item count
- Plants grouped into 5 categories; each card shows image, name, description, price and **Add to Cart** (disabled once added)
- Cart page with a card per plant (thumbnail, unit cost, subtotal, +/- quantity, Delete), total cart amount, **Continue Shopping** and **Checkout**

## Redux (`src/CartSlice.jsx`)
`addItem`, `removeItem`, `updateQuantity` on `state.cart.items`.

## Run
```bash
npm install
npm run dev
```

## Deploy (GitHub Pages)
```bash
npm run deploy
```
Then Settings → Pages → source: `gh-pages` branch. Live URL: `https://<username>.github.io/e-plantShopping/`
