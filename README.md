# mattiaspuhk.com

The code for [my website](https://mattiaspuhk.com), with case studies, an about page and my CV. It's a static site built with Astro, MDX and Tailwind CSS.

## Run it locally

You need the Node version in [`.nvmrc`](.nvmrc).

```bash
npm ci
npm run dev
```

`npm run build` checks the types and builds the site. GitHub Actions runs it on every push and pull request, and Vercel handles deployment.

## Where things are

| Path | Contents |
|---|---|
| `src/content/work` | Case studies in MDX |
| `src/content/pages` | Text for the About and Now sections |
| `src/content/cv.yaml` | CV content |
| `src/config/site.ts` | Navigation, links and interface labels |
| `src/components` | Astro components |
