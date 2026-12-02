# Plan: Redesign

A new look for the whole site, built as a small design system first so the many new pages on the [[Roadmap]] (settings, invites, friends, admin) are designed once. The current UI is functional but was built page by page without shared components.

> **As built (Dec 2026, PR #76, v2.0.0).** The redesign shipped in one release together with new features ([[Decisions]] #28-#31), not in the page-by-page order below.
>
> - **Frame:** `AppShell`: Home, Browse, My list, Parties, Friends along the top on wide screens and as a tab bar on phones.
> - **Home:** the episode in progress as the hero (Resume, Watch together), then other things in progress, recently watched, your watch parties, My list, Popular with friends, Popular, Top rated, a row per category, All shows.
> - **Friends on shows:** green ring and dot = watching now, gold ring and star = recommends, grey and dimmed = watched.
> - **Show:** Play/Resume, Watch together, My list, Recommend; season tabs; episode rows with progress, ratings and a party button.
> - **Browse** (search, categories, sort) and **My list** pages.
> - **Player:** party button on the video; audio, subtitles and timing in one row. Still the browser's own controls.
> - **Tokens:** `app/globals.css` replaces Tailwind's gray and red scales and adds `canvas`, `live`, `rec`. System fonts. Dark only.
> - **Speed:** server-rendered pages, `/api/img` resized images, no prefetching on cards. About 150-190 KB per page on a cold cache.
>
> **Still open from this plan:** the `/design` showcase, auto-hiding player controls and scrub previews, a light theme, the accessibility pass (#45).

## Goals

- A coherent visual identity: typography, colour (dark-first, light supported), spacing, motion.
- A component library used by every page: buttons, inputs, cards, dialogs, menus, tabs, toasts, skeletons, avatar, badge/chip, progress bar, the show poster card and the episode row.
- Mobile is a first-class layout, not a squeezed desktop. Playback controls work with thumbs.
- Accessibility baseline: keyboard navigation everywhere, visible focus, contrast AA, reduced-motion respected, captions controls reachable.
- Performance: no layout shift on the home grid (fixed poster aspect), images lazy-loaded with proper sizes, fonts self-hosted.

## Approach

1. **Design tokens and primitives first.** Tailwind 4 theme tokens (colour, radius, spacing, type scale), a `components/ui/` folder with the primitives, and a `/design` route (dev-only) that shows every component in every state. Build this before any page is redesigned.
2. **Then pages in this order**, each as its own PR with the changelog entry: Login → Home → Show → Watch (player chrome) → Updates → the new pages from the roadmap as they're built.
3. **No feature changes in redesign PRs.** Same behaviour, new skin. Behaviour changes ride with their own feature issues.
4. **Screenshots in every redesign PR**, desktop and mobile, so review doesn't require running the branch (staging helps too).

## Page notes

- **Home:** hero/featured area for the most recently added or in-progress show, then Continue watching, then the full grid. (Friends' likes appear on show pages, not the home grid.) Version badge moves to the footer.
- **Show:** poster + synopsis area, season tabs, episode list with thumbnails, progress bars and a resume button. Works without a mouse.
- **Watch:** auto-hiding controls; a scrub bar with thumbnail preview (when thumbnails exist); subtitle and sync settings in one panel; "next episode" card in the last 30 seconds; obvious "Watching as Alice" banner when switched into another account.
- **Login / Invite / Verify:** one centred card layout shared by all auth pages.
- **Settings / Admin:** two-column layout with a side nav on desktop, stacked on mobile.

## Open questions

- Keep the current name/wordmark or design a logo as part of this?
- Any reference apps for the feel? (Netflix density vs. Plex/Jellyfin information richness.)
- Light theme: fully supported or dark-only to start? (Suggested: dark-first with tokens that make light trivial later.)

## Proposed issues

1. Design tokens, Tailwind theme, `components/ui` primitives, `/design` showcase route. *(Chore, L)*
2. Redesign Login (and the shared auth card layout). *(Feature, S)*
3. Redesign Home. *(Feature, M)*
4. Redesign Show page. *(Feature, M)*
5. Redesign Watch page chrome and controls. *(Feature, L)*
6. Redesign Updates page. *(Feature, XS)*
7. Accessibility pass and mobile QA across all pages. *(Chore, M)*
