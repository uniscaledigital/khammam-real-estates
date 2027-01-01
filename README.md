# Khammam Real Estates

A property directory for Khammam. Visitors browse residential and commercial listings, explore projects and submit their requirements.

[Uni Scale Digital](https://github.com/uniscaledigital)

## Local development

```sh
npm ci
npm run dev
```

Run `npm run lint`, `npm run build` and `npm run preview` to check the production bundle. Vercel serves `dist/` with [SPA rewrites](vercel.json).

## Project map

- [Routes](src/routes/) include property detail, rentals and project pages.
- [Shared logic](src/lib/) includes property queries, lead handling and sample data.
- [Vite config](vite.config.ts) aliases TanStack Start imports to the local mock implementation.
- [Supabase integration](src/integrations/supabase/) separates browser and server clients. Use local configuration for the project URL and publishable key. Keep elevated credentials on the server.
- [Reference images](docs/reference/) are separate from the [published images](public/images/).

Check filters, direct property links and enquiry handling against the intended data source before publishing.

## Ownership

All rights reserved. © Khammam Real Estates.
