This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Sanity CMS (Radar do Ecommerce D2C)

Content is editable in Sanity when `NEXT_PUBLIC_SANITY_PROJECT_ID` is set; otherwise the app uses mock data from `src/lib/mock-data/`.

- **Studio:** Open `/studio` to edit reports, sectors, and authors.
- **Env:** Copy `.env.example` to `.env.local` and set project ID, dataset, and tokens (see file comments).
- **Seed:** Run `npm run seed:sanity` to import mock data into Sanity (requires `SANITY_API_WRITE_TOKEN`).
- **Revalidation:** Configure a webhook in [Sanity Manage](https://sanity.io/manage) → API → Webhooks pointing to `https://YOUR_DOMAIN/api/revalidate` with secret in `SANITY_REVALIDATE_SECRET`. Use projection: `{ "_type": _type, "ano": ano, "mes": mes }`.
- **Preview:** Visit `/api/draft?secret=YOUR_DRAFT_SECRET` to enable draft mode and see unpublished content.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
