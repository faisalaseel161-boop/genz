# Gen-Z Cafe — Project Handover

## Project Overview

A premium, fully responsive restaurant website for **Gen-Z Cafe** — a Chinese & Fast Food restaurant located in Dubai Town, Lahore, Pakistan. The website showcases the full menu with pricing, special deals, gallery, customer reviews, and contact information. It is production-ready and deployable to Vercel.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| TypeScript | Type safety |
| Vite 7 | Build tool & dev server |
| Tailwind CSS v4 | Styling |
| Framer Motion | Animations & transitions |
| shadcn/ui | UI component library |
| Lucide React | Icons |
| wouter | Client-side routing |

---

## Folder Structure

```
artifacts/genz-cafe/
├── src/
│   ├── assets/
│   │   └── images/          # All food images
│   │       ├── burger.png
│   │       ├── chinese.png
│   │       ├── drinks.png
│   │       ├── fries.png
│   │       ├── icecream.png
│   │       ├── pasta.png
│   │       ├── pizza.png
│   │       ├── pizza-fajita.png
│   │       ├── sandwich.png
│   │       ├── shawarma.png
│   │       ├── steak.png
│   │       ├── strips.png
│   │       ├── wings.png
│   │       └── wrap.png
│   ├── components/
│   │   ├── ui/              # shadcn UI components
│   │   ├── Navigation.tsx   # Sticky nav bar with SVG logo
│   │   ├── Hero.tsx         # Full-viewport hero section
│   │   ├── About.tsx        # About & values section
│   │   ├── BestSellers.tsx  # Featured popular items
│   │   ├── Menu.tsx         # Full tabbed menu with images
│   │   ├── Deals.tsx        # Regular & weekend deals
│   │   ├── Gallery.tsx      # Masonry gallery with lightbox
│   │   ├── WhyChoose.tsx    # Why choose us section
│   │   ├── Reviews.tsx      # Customer reviews carousel
│   │   ├── Contact.tsx      # Contact form & info
│   │   ├── Footer.tsx       # Footer with links & hours
│   │   └── FloatingActions.tsx # WhatsApp button & back-to-top
│   ├── App.tsx              # Root component with all sections
│   ├── index.css            # Global styles & CSS theme variables
│   └── main.tsx             # App entry point
├── public/                  # Static public assets
├── index.html               # HTML entry point
├── vite.config.ts           # Vite configuration
├── tsconfig.json            # TypeScript configuration
├── package.json             # Dependencies & scripts
└── PROJECT-HANDOVER.md      # This file
```

---

## Business Information

- **Business Name:** Gen-Z Cafe (Chinese & Fast Food)
- **Location:** Raiwind Rd, opposite Sonehri Bank, Dubai Town, Lahore 54000
- **Phone / WhatsApp:** 0301-4313667 / 0344-6691874
- **Delivery:** Free within 1km, Rs.50 after 1km, Rs.100 after 2km

---

## Installation Instructions

```bash
# 1. Clone the repository
git clone https://github.com/your-username/genz-cafe.git
cd genz-cafe

# 2. Install dependencies
npm install
# OR with pnpm
pnpm install
```

---

## Development Commands

```bash
# Start development server
npm run dev

# Type check
npm run typecheck

# Lint
npm run lint
```

---

## Production Build Commands

```bash
# Build for production
npm run build

# Preview production build locally
npm run preview
```

> Note: The build requires `PORT` and `BASE_PATH` environment variables.
> For Vercel, set `BASE_PATH=/` in your environment variables.

---

## GitHub Deployment Guide

```bash
# Initialize repository
git init
git add .
git commit -m "Initial commit — Gen-Z Cafe website"

# Add remote and push
git remote add origin https://github.com/your-username/genz-cafe.git
git branch -M main
git push -u origin main
```

---

## Vercel Deployment Guide

### Option 1: Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

### Option 2: Vercel Dashboard

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **New Project** → Import from GitHub
3. Select your `genz-cafe` repository
4. Set **Framework Preset** to `Vite`
5. Set **Root Directory** to `artifacts/genz-cafe` (if using monorepo) or `/` if standalone
6. Add environment variable: `BASE_PATH` = `/`
7. Click **Deploy**

---

## Environment Variables

| Variable | Value | Description |
|---|---|---|
| `PORT` | `3000` (or any free port) | Dev server port |
| `BASE_PATH` | `/` | URL base path (use `/` for root deployment) |

---

## Website Sections Checklist

| Section | Status |
|---|---|
| Sticky Navigation with Logo | Done |
| Hero (full-viewport, food imagery) | Done |
| About Us | Done |
| Best Sellers (6 featured items) | Done |
| Full Menu (8 categories, all prices, images) | Done |
| Special Deals (6 regular + 3 weekend) | Done |
| Photo Gallery (masonry + lightbox) | Done |
| Customer Reviews (12+ reviews carousel) | Done |
| Why Choose Gen-Z Cafe | Done |
| Contact Form + WhatsApp | Done |
| Footer with hours & links | Done |
| Floating WhatsApp Button | Done |
| Back-to-Top Button | Done |

---

## Menu Categories Included

1. Starters (7 items)
2. Burgers (4 items)
3. Wraps (4 items)
4. Pizza (9 items with S/M/L/Family pricing)
5. Steak & Shawarma (5 items)
6. Pasta & Chinese (10 items)
7. Sandwiches (5 items)
8. Drinks & Desserts (12 items)

---

## Testing Checklist

- Navigation links scroll to correct sections
- Mobile hamburger menu opens/closes
- Order Now button opens WhatsApp
- Menu category tabs switch correctly
- All menu items display images and prices
- Pizza items show S/M/L/Family size pricing
- All deals display correct pricing
- Gallery lightbox opens on image click
- Contact form submits and shows success toast
- WhatsApp floating button opens correct number
- Back-to-top button appears after scroll
- Responsive layout on mobile, tablet, and desktop

---

## Known Issues

- None. All functionality verified and working.

---

## SEO

- Descriptive page title and meta description set in `index.html`
- Semantic HTML structure (h1, h2, section, nav)
- Alt text on all images
- Mobile-first responsive design

---

*Built with care for Gen-Z Cafe, Lahore.*
