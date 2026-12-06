# Greenwood Public Library — Landing Page

A minimal, modern, editorial-style landing page for the **Greenwood Public Library**,
showcasing its spaces, sections, events and membership plans.

Built with **HTML + Tailwind CSS**

## What's inside

```
Greenwood_Library_Website/
├── index.html   # the entire site (Tailwind via CDN + extended config)
└── Readme.md    # this file
```

## How to run

- **Double-click** `index.html`

An internet connection is needed for the Tailwind CDN and images (Unsplash).

## Sections

1. **Navigation** — sticky bar (`sticky top-0 z-50`) with `backdrop-blur-md`, the
   "Greenwood" wordmark plus an "Open Sat" badge, animated underline-on-hover links
   (`after:w-0` → `hover:after:w-full`), and a "Visit Us" pill that inverts its colors
   on hover. Links are hidden on mobile.
2. **Hero** — the headline **"Your Neighbourhood Library."** in large, light-weight
   type beside a feature image that scales on hover (`group-hover:scale-105`), with
   "Explore Collection" (solid) and "Join Free" (outlined) CTAs.
3. **Stats row** — 12,000+ Books & journals · 40+ Years of service · Free Wi-Fi &
   basic access · 6 Dedicated sections.
4. **Sections** — responsive 1→2 column grid of the six collections (Fiction &
   Literature, Children's Corner, Science & Technology, History & Culture, Periodicals
   & Newspapers, Digital Media Lab). Each card has its own pastel hover tint with
   matching group-hover text colors and a "Browse …" link.
5. **Gallery** — 2×2 responsive image grid with `overflow-hidden rounded-lg`
   containers, hover zoom, titles and floor tags.
6. **Values** — "Why Greenwood", an **asymmetrical bento grid** built with column/row
   spans: one large `About` card spans two columns (and two rows on desktop), with five
   smaller cards (Community, 40+ Years, Events, Digital, Access) filling the rest. Colors
   follow the brief — slate, emerald, amber, rose, violet, zinc — each with an
   uppercase label, a large light heading, and a hover background change.
7. **About** — newspaper-style text columns using Tailwind's native column utilities
   (`columns-1 sm:columns-2`).
8. **Membership** — intro card + three tiers (Basic **Free**, Student **₹200/yr**,
   Family **₹500/yr**). Each card has an image header using `brightness-95` and hover
   scale; the Student card carries an absolute "Popular" badge and a dark border.
9. **Testimonial** — quote with an avatar that transitions from grayscale to full
   color on hover (`grayscale hover:grayscale-0 transition-all duration-500`).
10. **Contact CTA** — rounded `bg-emerald-50` tinted block with the address, opening
    hours, and "Get Directions" / email buttons.
11. **Events** — "What's Coming Up" blog-style 4-column grid with hover-zoom images,
    titles and dates.
12. **Footer** — multi-column layout (Brand, Pages, Sections, Details) with social
    circles, a top-bordered copyright bar, and hover color transitions on every link.

## Animations & UI techniques

- **Extended Tailwind configuration** (`tailwind.config` in the `<head>`) defines
  custom `keyframes` and `animation` utilities: `fade-up`, `fade-in`.
- **Staggered entry animations** — below-the-fold blocks use a `data-reveal` attribute;
  a small inline script adds the animation class as each block enters the viewport,
  with `[animation-delay:…]` for staggering. A scroll-position safety net keeps fast
  scrolling from leaving content hidden, and because the hidden state is applied by
  JavaScript, users without JavaScript still see all content.
- **Group hover effects** (`group` / `group-hover:*`) on cards, images and links.
- **Smooth transitions** (`transition-all`, `transition-colors`,
  `transition-transform`) throughout.
- **Overflow handling** (`overflow-hidden`) for every image that scales on hover.
- **Max-width containers** (`max-w-7xl`) keep the layout consistent.