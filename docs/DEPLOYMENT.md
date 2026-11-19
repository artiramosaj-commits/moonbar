# MoonBar deployment notes

## Current public deployment

The repository's GitHub About link points to [moonbar-rho.vercel.app](https://moonbar-rho.vercel.app), and that public page was reachable when the portfolio documentation was prepared. The `vercel.app` address identifies the current host as Vercel.

The checked repository does not contain `vercel.json`, a `.vercel` project link, or a deployment workflow. Therefore the Vercel project's Git connection, production branch, build settings, and domain assignment are managed outside this checkout. They were not changed as part of this documentation work.

Before changing the existing production deployment, inspect the existing Vercel project and keep its Git connection, production domain, and build settings intact. The repository's GitHub default branch is `main`; that fact alone does not establish which branch the Vercel project deploys.

## Deploying a separate copy

1. Import this repository into a Vercel project.
2. Use the Next.js framework preset and the repository root as the project root.
3. Keep the normal Next.js build and output settings unless the Vercel project reports a specific need to change them.
4. No application environment variables are required by the source currently in this repository.
5. Assign a separate domain only if you intend to publish a separate copy of the site.

The project uses `next/font/google` for its font files. A successful build may need network access to fetch those fonts.
