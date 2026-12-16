# Kauaʻi Tech Support

A static, responsive Astro one-pager for [kauaitechsupport.com](https://kauaitechsupport.com).

## Local development

Requires Node.js 22.23.4 or newer (an even-numbered release).

```sh
npm install
npm run dev
```

## Check and build

```sh
npm run check
npm run build
npm run preview
```

Deploy the generated `dist/` directory to any static host. The domain is configured in `astro.config.mjs`; the form destination is configured at build time.

Page content, pricing and phone links are in `src/pages/index.astro`. Styles are in `src/styles/global.css`. The original island illustration and service icons are local SVG components. DM Sans and Fraunces are bundled locally through Fontsource.

## Contact form

The contact form uses the SeeGo Design endpoint in `src/pages/index.astro` by default. To override it, set `PUBLIC_FORM_ENDPOINT` to a public HTTPS submission URL in a local `.env` file or the build environment. Set it to an empty string to disable submissions. Rebuild after changing it.

The form posts `name`, `phone`, `town` (optional), `message`, and Cloudflare Turnstile’s `cf-turnstile-response` token as URL-encoded fields. SeeGo Design handles server-side token validation and delivery. The public site key is in `src/pages/index.astro`. The secret belongs only on the provider side.
