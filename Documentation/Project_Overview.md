# TestBakery Website — Project Overview

## What is it?

TestBakery is a **demo online shop for a bakery** in Sibiu, Romania. It looks and behaves like a real shop:

- browse breads, pastries, cakes and basic products by category;
- search by name and sort by name or price;
- open a product to see its photo, description, weight, calories, ingredients and allergens;
- add products to a cart and change quantities;
- go through a full checkout with contact and delivery details and a choice of payment method;
- get an order number and a confirmation page.

It also has a contact form and information pages about delivery and payment, returns and terms. All texts are in Romanian and prices are in RON.

It's a **demo**: no money changes hands and no real order is sent anywhere. Orders are saved only in the visitor's own browser.

## Why it exists

I built it to practise a realistic shop flow in modern Angular (signals, Signal Forms and resources) without needing a backend. The order-handling part is written so it could later be swapped for a real server without touching the rest of the site.

---

## The big picture

```
                         ┌────────────────────────────────┐
                         │  Firebase Hosting              │
                         │  serves the pre-built pages    │
                         └───────────────┬────────────────┘
                                         │ HTML, JS, CSS, images
                                         ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  Visitor's browser — the Angular app                                       │
│                                                                            │
│   Product catalogue ◄── 1. session cache                                   │
│                     ◄── 2. Firebase Realtime Database (REST, 5 s timeout)  │
│                     ◄── 3. bundled products.json (fallback)                │
│                                                                            │
│   Cart ─────────────► localStorage (kept across visits and tabs)           │
│   Orders ───────────► localStorage (simulated order service)               │
│   Contact form ─────► EmailJS ──► bakery's inbox                           │
│   Analytics ────────► Firebase Analytics (loaded after start-up)           │
└────────────────────────────────────────────────────────────────────────────┘
```

There is **no server code of its own**. Firebase Hosting just serves files; everything else happens in the browser.

---

## The building blocks

### Pages

| Route | Page |
|---|---|
| `/` (also `/home`) | Home page. |
| `/products` | The catalogue, with filters in the address bar: `?category=sweets&q=tort&sort=price-asc`. |
| `/products/:id` | One product with all its details. |
| `/cart` | The cart, with quantity pickers and running totals. |
| `/checkout` | The checkout form. |
| `/order/:id` | The order confirmation. |
| `/contact` | Contact form. |
| `/delivery`, `/return`, `/terms` | Delivery and payment, returns, terms and conditions. |
| anything else | A 404 page. |

### Services (the logic behind the pages)

| Service | Job |
|---|---|
| `FetchProductsService` | Loads the catalogue with the three-step fallback described below. |
| `ProductCatalogService` | Filtering, searching and sorting the products. |
| `CartService` | The cart: add, remove, change quantity, totals. Built on signals. |
| `OrderService` | Places and looks up orders. A stand-in for a backend: saves orders in the browser after a short simulated delay. |
| `LocalStorageService` / `SessionStorageService` | Safe reading and writing of browser storage. |
| `SendEmailService` | Sends the contact form through EmailJS. |
| `SeoService` | Sets the page title, description and social-sharing tags for each page. |
| `NotificationService` | Small pop-up messages ("Added to cart", …). |

---

## How things work

### Loading the product catalogue

The catalogue is fetched in three steps, so the shop keeps working even if Firebase is slow or down:

1. **Session cache.** If the products were already loaded during this browser session, use them.
2. **Firebase Realtime Database.** Otherwise, fetch `products.json` from the database's REST address with a 5-second time limit.
3. **Bundled file.** If that fails or times out, use `public/assets/products.json`, a full offline copy shipped with the site.

When the pages are pre-built, the products fetched at build time are embedded in the page, so the browser doesn't need to fetch them a second time on arrival.

A product looks like this:

```json
{
  "id": 1,
  "title": "Pâine cu Maia",
  "category": "bakeries",
  "price": 12.5,
  "description": "Pâine cu maia coaptă proaspăt, …",
  "image": "/assets/images/products/01-paine-cu-maia.webp",
  "gramaj": 800,
  "calories": 240,
  "ingredients": "făină de grâu, apă, maia naturală, sare",
  "allergens": ["gluten"]
}
```

`gramaj` is the weight in grams, `calories` is kcal per 100 g, as on EU food labels.

### The cart

The cart lives in signals and is saved to `localStorage`, so it survives a page reload or closing the browser. If you have the shop open in two tabs, a change in one shows up in the other. The saved cart is restored only after the page has fully loaded, so the pre-built page and the live page always agree.

### Checkout and orders

1. The checkout form (built with Angular **Signal Forms**) checks the contact and delivery details and shows a summary of any fields that need fixing.
2. What you've typed is kept while you browse, so going back to the cart doesn't lose it.
3. You choose **cash on delivery** or **bank transfer**.
4. A confirmation dialog shows exactly what will be ordered.
5. `OrderService` waits a moment (to feel like a real request), saves the order in `localStorage` and gives it an ID such as `TB-20260925-0421`.
6. You land on `/order/TB-20260925-0421`, the confirmation page.

### Contact form

The contact form sends the message straight from the browser through **EmailJS**, a service that delivers emails using a template, so the site needs no mail server.

### How the pages are built and served

The site is **pre-rendered** at build time: Angular produces a ready HTML file for every page, so the first view appears immediately and search engines see the full content. Product and order pages depend on an ID only known in the browser, so they're built in the browser instead. Firebase is configured to send those addresses to a special `index.csr.html` page. Unknown addresses get a pre-built 404 page with a real 404 status.

---

## Packages and tools, and why they're used

| Package / tool | Why |
|---|---|
| `@angular/*` (core, router, forms, common) | The framework, routing, and Signal Forms for checkout and contact. |
| `@angular/ssr`, `@angular/platform-server` | Pre-rendering every page to static HTML at build time. |
| `firebase` | Only Firebase Analytics, loaded in a separate chunk after the app has started so it doesn't slow the first view. The catalogue is fetched with Angular's own `HttpClient` over REST, not the Firebase SDK. |
| `@emailjs/browser` | Sends the contact form by email from the browser. |
| `bootstrap-icons` | Icons; only the icons actually used are bundled (`bootstrap-icons-subset.css` + `.woff2`). |
| `rxjs` | The timeout and fallback chain when loading products. |
| `vitest`, `jsdom` | Unit tests. |
| `eslint`, `angular-eslint`, `prettier` | Code style and formatting. |
| **Firebase Hosting** | Serves the built site, with caching rules and security headers. |

Instead of the full Bootstrap library, the site carries a small hand-picked subset of its grid and utility classes (`src/bootstrap-essentials.css`), which keeps the CSS small.

---

## Setting it up (for future me)

### What you need

- Node.js 22, 24 or 26 with npm
- Firebase CLI (`npm install -g firebase-tools`), only for deploying

### Run it

```bash
./run.sh               # dev server on http://localhost:4207, opens the browser
```

### Build and check

```bash
./build.sh             # npm ci, format check, lint, build, tests (--skip-tests to skip tests)
```

Or the npm scripts directly: `npm start`, `npm test`, `npm run lint`, `npm run format`, `npm run build`.

### Deploy

```bash
npm run build
firebase deploy        # Firebase project "misam-sibiu" (.firebaserc)
```

The build output is `dist/testbakery-website/browser`. `npm run build` also copies the pre-built 404 page to `404.html` for Firebase.

### Where to change things

| To change… | Look in… |
|---|---|
| Firebase and EmailJS settings | `src/environments/environment.ts` (the EmailJS values are placeholders, so the contact form needs real ones to send anything) |
| Products (live) | The `products` node in the Firebase Realtime Database |
| Products (offline copy) | `public/assets/products.json` |
| Product photos | `public/assets/images/products/` (photo credits in `CREDITS.md`) |
| Caching, headers, redirects | `firebase.json` |
| Dev server port | `angular.json` |

---

## Decisions and why I made them

- **No backend.** A demo shop doesn't need one, and leaving it out keeps hosting free and simple. Everything that would normally need a server (orders, email) is either simulated or handled by a hosted service.
- **A three-step fallback for products.** The shop keeps working even if Firebase is slow or down: the session cache and the bundled copy mean there is always a catalogue to show within a few seconds.
- **Orders behind a stand-in service.** `OrderService` exposes the same methods a real API client would. Replacing it is a change to one file.
- **Filters in the address bar.** A filtered and sorted product list can be bookmarked or shared as a link.
- **Pre-rendering.** Fast first load, good for search engines, and Firebase Hosting only has to serve plain files.
- **`noindex` on purpose.** `firebase.json` tells search engines not to index the site, because it's a demo and not a real shop.
- **Only the CSS and icons that are used.** A hand-picked slice of Bootstrap and an icon-font subset keep the download small.

---

## Interesting bits

- **Food information is complete:** ingredients, allergens, weight and calories per 100 g, as EU food labelling requires, with calories per piece worked out when both values are known.
- **A maximum of 99 per product.** Nobody orders 100 croissants online.
- **Order IDs are readable:** `TB-` + date + a 4-digit number, for example `TB-20260925-0421`.
- **Analytics never slows the page down.** It's loaded only after the app has started, and never during pre-rendering.
- **Every page has its own title, description and social-sharing preview**, so links shared in chat apps look right.

## Glossary

| Term | Meaning |
|---|---|
| Pre-rendering | Building each page's HTML ahead of time instead of in the visitor's browser. |
| Firebase Realtime Database | A hosted JSON database that can also be read as a plain web address (REST). |
| EmailJS | A service that sends emails from a web page using a template, without a mail server. |
| `localStorage` / `sessionStorage` | Small storage areas in the browser. The first lasts until cleared; the second until the tab is closed. |
| RON | Romanian leu, the currency. |
