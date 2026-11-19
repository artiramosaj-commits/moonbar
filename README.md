# MoonBar

MoonBar is a public website for an outdoor lounge bar in Pejë, Kosovo. It brings the venue's story, experience, menu, artist listings, seasonal photos, social links, and location together on a single page.

**Status:** Deployed website; content is maintained in the source code.  
**Live site:** [moonbar-rho.vercel.app](https://moonbar-rho.vercel.app)

![MoonBar live homepage screenshot captured on 2026-11-19](docs/screenshots/moonbar-homepage.png)

## What the site does

The home page is arranged as a sequence of sections:

- A full-screen image carousel and navigation.
- Opening-hours, venue story, and a featured “signature spot” section.
- Experience cards for drinks, wine, shisha, live music, and DJ nights.
- A 2026 artist listing and a separate 2025 artist and photo archive.
- Menu categories, social links, contact details, and an embedded Google Map.
- Animated transitions, a loading splash, and a back-to-top control.

The page is a presentation and contact site. The source does not contain a booking service, payment flow, content management system, or application database. Reservation links direct visitors to contact options.

## Technologies and how they are used

- **Next.js 14 (App Router):** Provides the application entry point, root layout, local development server, and production build.
- **React 18:** Composes the page from layout, effect, UI, and content-section components. The home page uses client-side state for the splash screen and interactive sections.
- **TypeScript:** Types the React components and page code.
- **Tailwind CSS 3:** Supplies utility classes for layout, responsive styling, and visual states.
- **Framer Motion:** Drives the splash, carousel, navigation, and section animations.
- **Lucide React:** Supplies interface icons.
- **Next Font:** Loads the Playfair Display, Montserrat, and Great Vibes font families declared by the root layout.

Most page content is written directly in React components, and images and the showcase video are stored under `public/`. There is no content API or database in this repository.

## Run locally

Install Node.js and npm versions compatible with Next.js 14, then run these commands from the repository root:

```bash
npm ci
npm run dev
```

Open the local address printed by Next.js, usually `http://localhost:3000`.

## Build and available checks

```bash
npm run build
npm run start
```

The package also defines:

```bash
npm run lint
```

There is no test script or test suite in the checked repository. The current `npm run lint` command opens Next.js first-run ESLint configuration because no ESLint config is checked in. The production build completed successfully during this preparation; the lint prompt was left unanswered, so no lint result is claimed.

## Project structure

```text
app/                         Root layout, home page, and global CSS
components/layout/            Site navigation and footer
components/effects/           Animated splash screen
components/sections/          Main page sections and their content
components/ui/                 Reusable buttons, cards, headings, and controls
lib/hooks/                     Small React hooks
lib/utils/                     Shared class-name helper
public/images/                 Venue, menu, artist, and seasonal photos
public/videos/                 Local showcase video
docs/                          Architecture and deployment notes
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the component flow and [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for what is known about the current hosting setup.

## Content that needs review

The artist and seasonal-photo data is hard-coded in the page components. The source labels four dates in `ThisYearDJs.tsx` as the 2026 season (June 27, July 4, July 11, and July 17, 2026). Those dates have passed. `LastYearArtists.tsx` contains four 2025 dates (July 4, August 6, August 9, and August 14), and `LastYearMemories.tsx` labels its archive “Summer 2025.”

I left the event data unchanged because this repository does not contain a newer verified schedule. Confirm current dates with the venue before presenting any lineup as upcoming. The site has a 2026 footer year, but that does not verify the event schedule.

## Environment variables

No application environment-variable references were found in the checked source. No `.env` file is needed to run the site as currently implemented. The embedded map and external font loading use third-party services through the page code; they are not configured with a project API key in this repository.

## Current limitations and next steps

- Artist, menu, hours, and venue content is maintained in source files rather than a CMS.
- The displayed 2026 schedule is in the past and needs verified replacement data before it is presented as current.
- The repository does not contain automated tests.
- The repository does not define the external Vercel project or custom-domain settings.

A practical next step is to confirm the current venue content with its owner, then move frequently changing lineup and menu data into a small typed data module. A booking backend or CMS should only be added if the venue needs those workflows.

## License

No license is currently included. All rights remain with their respective owners unless a license is added.

