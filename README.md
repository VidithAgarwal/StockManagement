# StockManagement

A single-page admin portal for maintaining stock and managing products. It lets you add products (name, quantity, price), search products by name, and view the current stock list in a table — backed by a MongoDB database.

## Features

- **Add a product** — submit a product name, quantity, and price through the "Add a Product" form; the product is stored in MongoDB via `POST /api/products`.
- **Search products** — type in the "Search a Product" box and matching products appear in a dropdown, with each result showing its available quantity and price. Search is a case-insensitive name match via `GET /api/search?query=...`.
- **Display current stock** — the home page loads the full product list from `GET /api/products` and renders it as a table with Product Name, Quantity, and Price (₹).
- **Loading indicator** — a spinner is shown while search results are being fetched.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 13.4.10 (App Router), React 18.2.0 |
| Styling | Tailwind CSS 3.3.3 (with PostCSS and Autoprefixer) |
| Database | MongoDB 5.7 (Node.js driver), MongoDB Atlas — database `Stock`, collection `Inventory` |
| Language | JavaScript |

## Project Structure

```
.
├── app/
│   ├── page.js            # Home page: search, add-product form, stock table
│   ├── layout.js          # Root layout (Inter font, global CSS)
│   ├── globals.css
│   ├── api/
│   │   ├── products/
│   │   │   └── route.js   # GET all products, POST add a product
│   │   ├── search/
│   │   │   └── route.js   # GET products matching a name query
│   │   └── mongo/
│   │       └── route.js   # GET test endpoint returning one inventory document
│   └── favicon.ico
├── components/
│   ├── Header.js          # "Stock Management System" header
│   ├── Loader.js          # Loading spinner
│   └── loader.css
├── public/                # Static assets (Next.js / Vercel logos)
├── next.config.js
├── tailwind.config.js
└── package.json
```

## Getting Started

Prerequisites: Node.js and npm.

```bash
# Install dependencies
npm install

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

Other scripts (from `package.json`):

```bash
npm run build   # Build for production
npm start       # Start the production server
npm run lint    # Lint the project
```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/products` | Returns all products in the `Inventory` collection as `{ products }`. |
| `POST` | `/api/products` | Inserts a product. Body (JSON): `{ "productName": "string", "quantity": number, "price": number }`. |
| `GET` | `/api/search?query=<name>` | Returns products whose `productName` matches the query (case-insensitive). |
| `GET` | `/api/mongo` | Test endpoint that returns a single inventory document. |

## Data Model

Each product stored in the `Stock` database's `Inventory` collection has:

- `productName` — string
- `quantity` — number
- `price` — number (displayed in ₹)

## Current Limitations

- There are no update or delete endpoints — products can only be added and listed.
- There is no authentication; anyone who can reach the app can add products.
- The `+` / `-` quantity controls in the search dropdown and the In Stock / Out of Stock filter in the search bar are present in the UI but are not wired up to any handler.
- The MongoDB Atlas connection string is hardcoded in the API route files (`app/api/products/route.js`, `app/api/search/route.js`, `app/api/mongo/route.js`); there is no environment-variable configuration in the repo, so the app only works while that Atlas cluster is reachable.
