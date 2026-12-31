# BreatheWith App Support Site

Static help, FAQ, and privacy policy pages for **BreatheWith** (iOS and Android). The live site is published with GitHub Pages.

**Support site:** [https://breathewith.ikisystems.com/](https://breathewith.ikisystems.com/)

The site is an Angular app: pages live in `src/app/pages/`, and images and other static files in `public/`. Every push to `main` runs [`.github/workflows/pages.yml`](.github/workflows/pages.yml), which builds the app and publishes the result to the `gh-pages` branch.

```sh
npm ci
npm start            # local dev server
npm run build        # output in dist/
npm run check:repo   # fails on hard-coded addresses, ports and machine paths
```
