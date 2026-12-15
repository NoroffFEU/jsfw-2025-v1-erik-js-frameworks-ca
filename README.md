# Frameshop

An e-commerce demo store built with Next.js for the Noroff JavaScript Frameworks course assignment. Browse products, search and filter by tag, and manage a cart all the way through checkout.

**Live demo:** [norshop.vercel.app](https://norshop.vercel.app/)

---

<img width="996" height="615" alt="showcaseFrameshop" src="https://github.com/user-attachments/assets/acbb8813-5741-453a-a1d6-0b978cb1ce25" />


## Description

Frameshop fetches products from the [Noroff Online Shop API](https://v2.api.noroff.dev/online-shop) and lets the user find, view and buy them. The search term is stored in the URL, so a filtered list can be shared or reloaded without losing state. The code is organised by feature (cart, products, contact, toast), so each feature keeps its own components, hooks and API calls together.

- Product listing with search (URL query parameters) and tag filters
- Product detail page with price, discount, rating and reviews
- Cart with add, update and remove, saved between visits with Zustand
- Checkout flow that clears the cart and confirms the order
- Contact form with client-side validation
- Toast notifications when items are added to or removed from the cart
- Responsive header with a mobile menu

## Built With

- [Next.js](https://nextjs.org) (App Router)
- [React 19](https://react.dev)
- [TypeScript](https://www.typescriptlang.org)
- [TanStack Query](https://tanstack.com/query) for data fetching and caching
- [Zustand](https://zustand-demo.pmnd.rs/) for cart and toast state
- [Tailwind CSS 4](https://tailwindcss.com)
- [Lucide React](https://lucide.dev) for icons

## Getting Started

### Installing

1. Clone the repo:

```bash
git clone https://github.com/NoroffFEU/jsfw-2025-v1-erik-js-frameworks-ca.git
cd jsfw-2025-v1-erik-js-frameworks-ca
```

2. Install the dependencies:

```bash
npm install
```

### Running

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

Other scripts:

- `npm run build`: build for production
- `npm start`: run the production build
- `npm run lint`: run ESLint

## Project Structure

```
src/
  app/                  # routes (home, cart, checkout, contact, product detail)
  components/           # shared UI (header, nav, footer, toasts)
  features/
    cart/               # cart store, cart UI, checkout button
    products/           # product API, hooks, cards, filters
    contact/            # contact form
    toast/              # toast store
```

## Contributing

This is a school project, but suggestions are welcome. Open an issue or a pull request so the change can be reviewed.

## Contact

[My GitHub profile](https://github.com/evrlong)

## Acknowledgments

- Product data from the [Noroff API](https://docs.noroff.dev/).
- AI assistance (Claude) is logged in [AI-USAGE.MD](AI-USAGE.MD).
