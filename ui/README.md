# MANNA UI

Use Node.js 22. From the repository root:

```sh
cd ui
npm ci
cp .env.example .env
```

Fill in `.env` with your environment's public Auth0 settings, Stripe publishable
key, and API URL, then run `npm run dev`. The Auth0 audience must be the API
identifier, not the website URL. Local `.env` files are ignored by Git.

## Styling

Vite automatically loads the tracked `postcss.config.cjs` and
`tailwind.config.cjs` files. They compile `src/index.css` into Tailwind utilities,
DaisyUI components, and the site's fonts, colors, and responsive spacing. All
required styling dependencies are included in `package.json` and the lockfile;
no stylesheet download or separate CSS build command is needed.

Keep the `.cjs` extensions: the repository ignores `.js` files. If you change
these configuration files while Vite is running, restart the development server.
The Figtree font is loaded from Google Fonts and uses a sans-serif fallback
when unavailable.

## Production build

Run `npm run build` to generate the app and compiled styles in `build/`.
Run `npm run preview` to preview that build locally.
