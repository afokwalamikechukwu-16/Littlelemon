# Littlelemon

Littlelemon is a public restaurant showcase. It has no ordering, reservations, payment, or user accounts. Netlify Forms processes and stores only contact enquiries; no application database or custom backend is required.

## Architecture

- `src/routes/index.tsx` renders the restaurant homepage and anchors for the menu, story, journal, and contact form.
- `src/routes/journal/$slug.tsx` loads and renders individual articles; unrecognized slugs return a 404. TanStack Start generates the route tree from the files in `src/routes/`.
- `src/routes/__root.tsx` owns shared metadata and the document shell. `src/components/` holds the shared navigation, icons, contact form, and responsive image component.
- `src/data/restaurant.ts` holds menu dishes and journal content; `src/data/site.ts` holds brand metadata and contact form configuration.
- `src/styles.css` holds responsive layout, type, and color tokens. Keep the existing section anchors stable for external links, and use semantic HTML and keyboard-accessible controls.
- `public/img/` holds illustration photos. On Netlify, `RestaurantImage` requests resized WebP images through Image CDN. Keep image alt text and maximum source widths in sync with new assets.

## Contact form

Keep the React field names and the hidden form in `public/__forms.html` in sync. Submit URL-encoded data to the static registration path so the TanStack SSR handler does not intercept it. Preserve details on failure and only confirm a successful response from the form handler. Do not send live test messages without explicit permission. Avoid adding server-side services unless new requirements justify them.
