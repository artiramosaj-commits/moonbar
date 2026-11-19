# MoonBar site architecture

## Runtime flow

```mermaid
flowchart TD
  Browser[Visitor's browser] --> Layout[app/layout.tsx\nFonts, metadata, global CSS]
  Layout --> Home[app/page.tsx\nClient-side page composition]
  Home --> Sections[components/sections\nVenue, menu, artists, social, contact]
  Home --> LayoutParts[components/layout\nNavigation and footer]
  Home --> Effects[components/effects\nSplash screen]
  Sections --> Media[public/images and public/videos]
  Sections --> External[External links and Google Maps embed]
  Home --> UI[components/ui and lib\nReusable controls and helpers]
  Sections --> Motion[Framer Motion animations]
```

## Main pieces

- `app/layout.tsx` defines the document metadata, language, font variables, and global stylesheet.
- `app/page.tsx` is the home page. It imports the sections and holds the small amount of state that keeps the splash visible until it finishes.
- `components/layout/` contains the navigation and footer.
- `components/sections/` contains the page's venue story, experience cards, hours, current-season artist list, menu, seasonal archive, social links, and contact/map area.
- `components/effects/` contains the animated splash screen.
- `components/ui/` contains reusable buttons, cards, section headings, icons, and the back-to-top control.
- `lib/hooks/` and `lib/utils/` contain small shared helpers.
- `public/` contains the images and video referenced by the components.

## Data and requests

The page content, including artist dates, menu information, opening hours, and most venue copy, is defined in source components. The repository has no backend API, database, or CMS. The contact section links out to contact/social/map destinations and embeds a Google Map. The site does not submit a reservation to a booking system.

The home page is marked `use client`, so its imported section components participate in the client-rendered page. React composes those components; Tailwind styles their markup; Framer Motion handles animation behavior. Next.js provides the route, root document, and build/development commands.

## Content maintenance

The current 2026 artist schedule and the 2025 archive are static source data. See the README's content note and verify future dates with the venue before replacing any of them. The specifications in `SPEC.md` describe design intent; they are not evidence that every listed idea, such as a full lightbox or CMS, exists in the shipped site.
