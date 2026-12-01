# consulting-website

Static landing page for an independent consulting business. No build step and no dependencies.

## Edit
All content and styles live in `index.html`. Replace the `[bracketed]` placeholders (business name, service descriptions, testimonial, contact details). The accent colour is the `--accent` variable at the top of the stylesheet.

## Preview locally
Open `index.html` in a browser, or run `npx serve .`.

## Deploy on Vercel
1. Import this repository at https://vercel.com/new.
2. Leave Framework Preset as **Other**, with no build command and the root directory as `.`.
3. Deploy. Every push to `main` redeploys automatically.

Or from the CLI: `npx vercel --prod`.
