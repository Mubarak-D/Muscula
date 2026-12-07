# Muscula

Launch concept site for Muscula Nutrition, a 27 g protein bar brand. It is a small storefront with a product page, cart and checkout hand-off.

## Features

- Home page with hero, macro band (protein, carbs, energy), price cards, marquee and editorial image sections.
- Product page and an About page.
- Cart with purchase options (single bar and a multi-bar pack). Totals, bar counts and pack savings are computed in `lib/cart.ts`.
- Checkout form with two choices: pay, or send the order over WhatsApp with a prefilled message. The order reference is kept in `sessionStorage` for the confirmation page.
- Scroll reveals and page transitions using Anime.js.

## Tech stack

Next.js (App Router), React, TypeScript, Tailwind CSS 4, Anime.js.

## Getting started

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm start
```

No environment variables. Cart logic has unit tests with the Node test runner:

```bash
node --test lib/cart.test.ts
```

(This needs a Node version that runs TypeScript files directly.)

## Project structure

```text
app/          Routes: home, product, cart, confirmation, about
components/   Hero, MacroBand, PriceCards, CartLines, CheckoutForm, ...
lib/          products and pricing data, cart logic and tests, images, motion
scripts/      crop-assets.ps1 crops source photos into public/images
public/       Images
```

## Status

Approved client concept, parked until launch. There is no backend: orders are not stored or paid for online. The WhatsApp number, pricing, nutrition panel and some copy in `lib/products.ts` are placeholders and must be replaced with the client's real values before it goes live.
