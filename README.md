# Learning Cottage (Wilmington, MA) – Website

## Quick start
1. Install dependencies:
   ```bash
   npm install
   ```

2. Add Formspree ID (optional but recommended for forms):
   Create `.env.local` in the project root:
   ```bash
   NEXT_PUBLIC_FORMSPREE_ID=YOUR_FORM_ID
   ```

3. Run locally:
   ```bash
   npm run dev
   ```

## Deploy (recommended: Vercel)
- Push this folder to a GitHub repo
- Import into Vercel
- Add the env var `NEXT_PUBLIC_FORMSPREE_ID` in Vercel project settings (optional)
- Update `metadataBase`, `baseUrl` in `app/layout.tsx` and `app/sitemap.ts` after you purchase your domain

## Customize
- Content: edit pages in `/app/*/page.tsx`
- Branding: replace the placeholder mark in `components/ui/logo.tsx` or add an image under `/public`
