# Portfolio V2

The second portfolio release, preserved with its design switcher, project pages and GitHub integration.

[Live site](https://abdurrah0006.github.io/V2/) · [Case study](https://abdurrah0006.github.io/#/projects/portfolio-v2)

![Portfolio V2 preview](screenshots/cover.webp)

## What it does

Dedicated project pages give each build its own story. Shared data keeps the home selection and project list connected.

- Multiple visual themes
- Light and dark modes
- GitHub project cards
- Case studies

## Technology

`React` · `Vite` · `React Router` · `JavaScript`

I kept the React source and a snapshot of the deployed bundle together and adjusted public paths for /V2/.

## Run locally

Use Node.js 24 and npm. From the repository root, run

```sh
cd "portfolio"
npm ci --legacy-peer-deps
npm run dev
```

Open the address printed by Vite. Run `npm run build` to produce a production build.

The archive folder contains the preserved Pages build, including the base-path adjustment. The main portfolio serves that copy at `/V2/`. The showcase folder redirects the repository URL to the archived site.

## Implementation notes

The published build contained root-relative assets. Checking those paths against the archived page helped preserve fonts, styles and the résumé.

I learned to compare the actual browser build with the repository before moving a release.

## More screenshots

![Portfolio V2 view 2](screenshots/view-1.webp)

## Deployment

The Pages workflow publishes from `main`. [View the workflow](.github/workflows/pages.yml).
