# Aahar — Restaurant Landing Page

A modern, responsive restaurant frontend application built with **React 19**, **Vite**, **Tailwind CSS v4**, **Motion**, and **Lenis** smooth scrolling.

---

## Tech Stack

- **Framework:** React 19 (`react`, `react-dom`)
- **Build Tool:** Vite 8 (`vite`, `@vitejs/plugin-react`)
- **Styling:** Tailwind CSS v4 (`tailwindcss`, `@tailwindcss/vite`) with `Geist` and `Urbanist` Google Fonts
- **Animations:** Motion (`motion`) for spring-based scroll-reveal and interactive dish rotation
- **Smooth Scrolling:** Lenis (`lenis`) with anchor offset support
- **Icons:** Lucide React (`lucide-react`) and custom inline SVGs
- **Linting:** Oxlint (`oxlint`)

---

## Project Structure

```text
aahar-app/
├── public/
│   ├── assets/                 # Restaurant images, dish photos, avatars, logos, favicons
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/                 # Vite/React starter assets
│   ├── components/
│   │   ├── Animated.jsx        # Reusable Motion scroll-reveal wrapper
│   │   ├── Footer.jsx          # 4-column footer with social links, contact info & watermark
│   │   ├── LenisScroll.jsx     # Global Lenis smooth scroll & anchor offset setup
│   │   └── Navbar.jsx          # Fixed responsive navbar with scroll blur & mobile drawer
│   ├── data/
│   │   └── data.jsx            # Centralized data for stats, dishes, features, booking, hours, testimonials, FAQs & links
│   ├── sections/
│   │   ├── HeroSection.jsx     # Full-screen hero banner, CTA & 4.8/5 guest rating summary
│   │   ├── About.jsx           # Story section with imagery and Bistro Royale, NY location card
│   │   ├── Stats.jsx           # 3-pillar highlights (Ingredients, Expertise, Hospitality)
│   │   ├── Dishes.jsx          # 8 signature dishes in a responsive grid with hover-spin animation
│   │   ├── Features.jsx        # "What Sets Us Apart" feature list paired with chef imagery
│   │   ├── BookingProcess.jsx  # 3-step table reservation guide + featured guest quote
│   │   ├── Timing.jsx          # Weekly opening hours card overlaid on restaurant background
│   │   ├── TestimonialSection.jsx # 6-card responsive guest review grid
│   │   ├── FAQs.jsx            # Native <details>/<summary> accordion FAQ section
│   │   └── CTA.jsx             # Full-width orange call-to-action banner with floating dish images
│   ├── App.jsx                 # Root layout composing LenisScroll, Navbar, all sections & Footer
│   ├── index.css               # Google Fonts, Tailwind v4 theme variables & custom utilities
│   └── main.jsx                # React root entry point
├── index.html
├── package.json
└── vite.config.js
```

---

## Components & Sections Breakdown

### Core Components (`src/components/`)

| Component | Description |
| :--- | :--- |
| **`LenisScroll.jsx`** | Initializes `Lenis` (`duration: 1.2`, `smoothWheel: true`) with `anchors: { offset: -120 }` for smooth scrolling to section IDs, and cleans up on unmount. |
| **`Navbar.jsx`** | Fixed top navigation bar that transitions to a blurred white background (`bg-white/70 backdrop-blur-md`) after scrolling `> 10px`. Includes desktop links, a **Book a table** CTA, and a slide-in mobile drawer. |
| **`Animated.jsx`** | Reusable wrapper around `motion.div` using `whileInView` (`viewport={{ once: true }}`) and a spring transition (`stiffness: 320`, `damping: 70`, `mass: 1`) with configurable `delay`, `x`, `y`, and `scale`. |
| **`Footer.jsx`** | Four-column footer featuring the Aahar brand bio and social links, Quick Links, contact details (`hello@example.com`, `987-654-3210`), Sitemap links, copyright bar, and a large `"Aahar"` watermark backdrop. |

### Page Sections (`src/sections/`)

1. **`HeroSection.jsx`** — Full-height hero with `/assets/heroBanner.png`, headline, **Book a table** anchor button (`#booking-process`), and a stacked avatar rating badge (`4.8/5 Rating - 10,000 reviews`).
2. **`About.jsx`** (`#about`) — Two-column layout pairing `/assets/about.png` with restaurant story copy and a **Bistro Royale, NY** location card.
3. **`Stats.jsx`** (`#stats`) — Three numbered highlights (`01` Premium Ingredients, `02` Chef's Expertise, `03` Warm Hospitality) sourced from `statsData`.
4. **`Dishes.jsx`** (`#dishes`) — 2-column (mobile) / 4-column (desktop) grid of 8 signature dishes (`dishes` array) where each dish image rotates `180deg` with spring physics on hover.
5. **`Features.jsx`** (`#features`) — Maps `featuresData` icons (`ChefHat`, `Leaf`, `Heart` from `lucide-react`) alongside `/assets/chef.png`.
6. **`BookingProcess.jsx`** (`#booking-process`) — Splits into a featured 5-star review (`bookingTestimonial`) on the left and a 3-step reservation flow (`bookingSteps`) on the right.
7. **`Timing.jsx`** (`#timing`) — Displays `timingData` (Monday–Sunday hours, with Friday marked `Closed`) inside an overlay card on `/assets/restro-timing.png`.
8. **`TestimonialSection.jsx`** (`#testimonials`) — Responsive 1/2/3-column grid rendering 6 guest reviews (`testimonials`) with 5-star ratings, avatars, and locations.
9. **`FAQs.jsx`** (`#faq`) — Accessible accordion built with native HTML `<details>` and `<summary>` elements and `Plus`/`X` icons from `lucide-react`.
10. **`CTA.jsx`** (`#cta`) — Orange call-to-action banner surrounded by four floating dish images (`dish1.png`–`dish4.png`) and a **Book Your Table** button.

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended)
- **npm**

### Installation

```bash
npm install
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server with HMR. |
| `npm run build` | Builds the production bundle into `dist/`. |
| `npm run preview` | Previews the production build locally. |
| `npm run lint` | Runs `oxlint` across the project. |

---

## Customization

- **Content & Menu Data:** Update [`src/data/data.jsx`](src/data/data.jsx) to modify dishes, prices, opening hours, testimonials, FAQs, navigation links, or social links.
- **Typography & Utilities:** Fonts (`Geist` and `Urbanist`) and the custom `@utility px-auto` horizontal padding helper are configured in [`src/index.css`](src/index.css).
- **Images & Branding:** Replace assets in `public/assets/` (such as `aahar-logo.png`, `heroBanner.png`, and `dish1.png`–`dish8.png`) while keeping filenames or updating paths in `src/data/data.jsx` and the section components.
