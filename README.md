# Littlelemon

Littlelemon is a restaurant website with a featured Mediterranean menu, dining and group enquiry information, a kitchen journal, and a contact form. It uses React, TypeScript, and TanStack Start, with Netlify Forms for submissions and Netlify Image CDN for responsive images.

## Run locally

Use Node.js 24 and pnpm:

```sh
pnpm install
pnpm dev
```

Open `http://localhost:3000` to browse the site. To preview using Netlify’s local tooling, run `netlify dev --port 8889`. A plain Vite server does not process Netlify Forms submissions. Real enquiries are stored by Netlify Forms on the deployed site.

## Update content

- Menu dishes and journal posts live in `src/data/restaurant.ts`; imagery lives in `public/img/`.
- Restaurant metadata and contact topics live in `src/data/site.ts`. Update `public/__forms.html` too whenever form fields or topics change.
- The menu, restaurant imagery, and brand copy are illustrative. Confirm them with the restaurant before treating them as an official listing.
