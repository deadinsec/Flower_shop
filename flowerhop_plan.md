---
name: FlowerShop landing plan
overview: Plan the first slice (Navbar + Hero) of a desktop-first FlowerShop landing page using plain HTML + Tailwind CDN, with specified fonts and local assets.
todos:
  - id: plan-structure
    content: Create `flowerhop_plan.md` capturing stack, assets, fonts, and desktop-first approach.
    status: completed
  - id: navbar-spec
    content: Specify navbar structure, copy, fonts (Roboto), and hover behavior.
    status: completed
  - id: hero-spec
    content: Specify hero two-column layout, heading accent styling, fonts (Noto Serif/Inter), and responsive image constraints.
    status: completed
  - id: desktop-responsive
    content: Define desktop-only breakpoints/tweaks (no mobile layout yet) to prevent overflow and keep proportions.
    status: completed
  - id: our-plants-spec
    content: Plan Our Plants section with 8 cards (2x4), Inter typography, and add-to-cart buttons using sample image asset.
    status: completed
  - id: our-plants-responsive
    content: Define responsive behavior for product grid and card/button sizing while keeping 150px desktop side margins.
    status: completed
isProject: false
---

# FlowerShop Website Plan (Navbar + Hero)

## Scope (this iteration)
- Build **desktop-first** UI for:
  - **Navbar** (logo left, menu right with cart icon)
  - **Hero/Banner** (text left, image right)
- Use **plain HTML + Tailwind (CDN)** for layout/spacing/typography.
- Use **custom CSS** for:
  - font-family assignments (Roboto / Noto Serif / Inter)
  - any media-query tweaks (desktop responsiveness)

## Assumptions (based on your instructions)
- **Assets** live in an `assets/` folder in the project root:
  - `assets/logo.png`
  - `assets/hero-flower.png`
- **Copy** matches the screenshot exactly:
  - Nav links: `Home`, `Shop`, `About us`
  - Cart label: `Cart ($56)`
  - Hero heading: `ALWAYS FRESH FLOWERS`
  - Hero paragraph: the same as screenshot
- Desktop responsiveness means the layout should remain “two-column” for common desktop widths, while images scale down cleanly.

## File structure (recommended)
- `[index.html](index.html)`
- `[styles.css](styles.css)` (fonts + any non-Tailwind CSS)
- `[assets/](assets/)` (provided images)

## Implementation details

### 1) Dependencies / includes
- Add **Tailwind Play CDN** in `index.html` `<head>`.
- Add font loading (choose one):
  - **Preferred**: Google Fonts `<link>` imports for **Roboto**, **Noto Serif**, **Inter**.
  - If you already have font files locally, place them in `assets/fonts/` and use `@font-face` in `styles.css`.

### 2) Layout: page container
- Use a centered container with a max width similar to the screenshot (e.g. `max-w-6xl` / `max-w-7xl`).
- Horizontal page margins (desktop): **150px left + 150px right** for the navbar and hero sections.
- Background: light off-white/very pale tint (match screenshot).

### 3) Navbar
- Structure:
  - Left: logo image (`assets/logo.png`)
  - Right: nav list (`Home`, `Shop`, `About us`) + cart icon + `Cart ($56)`
- Typography:
  - Navbar font: **Roboto**
- Spacing (match screenshot):
  - Margin-top: **20px**
  - Margin-left/right: **150px**
  - Margin-bottom (space before hero): **220px**
- Visual style:
  - Light textured/grid background on navbar area to match provided reference.
- Interaction:
  - Add hover states (subtle color change) for links.
- Responsiveness (desktop-first):
  - Keep items on one line for normal desktop widths; allow wrapping or reduce spacing if width gets tight.

### 4) Hero/Banner section
- Two-column grid/flex:
  - Left column: heading + paragraph
  - Right column: hero image (`assets/hero-flower.png`)
- Typography:
  - Heading font: **Noto Serif**
  - Paragraph font: **Inter**
- Type sizes (desktop):
  - Hero heading: **65px**
  - Hero paragraph/content: **22px**
- Heading styling:
  - Apply accent color to “FRESH” and “FLOWERS” (as in screenshot).
  - Use large display sizes and tightened leading.
- Image responsiveness:
  - Use a responsive width cap so the image scales up/down without overflow.
  - Keep 50/50 layout on desktop with centered hero block alignment.

### 5) Desktop responsiveness (without mobile design yet)
- Add a couple of “desktop-only” media tweaks if needed, such as:
  - reduce hero heading size between ~1024px–1280px
  - adjust gap between columns
  - ensure nav doesn’t collide with logo
- Current implemented breakpoints:
  - `<=1280px`: reduce margins and hero typography/gaps.
  - `<=1024px`: further reduce margins/nav gaps/type scale.
  - `<=900px`: stack hero content into one column.

## Acceptance checklist (Navbar + Hero)
- Navbar matches screenshot layout: **logo left**, **menu + cart right**.
- Hero matches screenshot layout: **text left**, **image right**.
- Fonts applied correctly:
  - Navbar: Roboto
  - Hero heading: Noto Serif
  - Hero paragraph: Inter
- Hero section is horizontally centered on the page.
- Hero image scales responsively and stays visually close to content on desktop.
- Images load from `assets/` and scale smoothly across desktop/tablet widths.

## Current status
- First part (**Navbar + Hero**) is implemented in:
  - `[index.html](index.html)`
  - `[styles.css](styles.css)`
- Second part (**Our Plants**) is implemented in:
  - `[index.html](index.html)`
  - `[styles.css](styles.css)`
- This plan file is updated to reflect latest implemented code and asset naming.

## Phase 2 Plan: Our Plants Section

### Scope
- Add an **Our Plants** product section below the hero.
- Desktop target: **8 products** in a **2 rows x 4 columns** grid.
- Each product card includes:
  - product image
  - product name (`Lily Blossom`)
  - price (`20 USD`)
  - `ADD TO CART` button

### Content and assets
- Section heading:
  - text: `Our Plants`
  - style: match screenshot (`Our` accent color + `Plants` black)
- Section description text: same wording style as screenshot.
- Product image asset for all cards:
  - `assets/sample-flower-image.png`

### Typography
- Use **Inter** for this section content:
  - description text
  - card title
  - price
  - button text
- Keep heading color treatment from screenshot while preserving visual consistency with existing page.

### Layout and spacing
- Keep horizontal margins consistent with previous sections:
  - **150px left/right** on desktop.
- Use a centered section container aligned with existing page rhythm.
- Cards should have consistent vertical spacing between image, text, and button.

### Responsive behavior
- Desktop/laptop: 4 columns.
- Tablet: reduce to 2 columns.
- Mobile (fallback until mobile design is provided): single column.
- Ensure:
  - images scale without distortion (`width: 100%`, `height: auto`)
  - buttons remain full card width and readable
  - spacing remains balanced at each breakpoint

### Target files to update in implementation
- `[index.html](index.html)`:
  - add Our Plants section markup after hero
- `[styles.css](styles.css)`:
  - add section, card-grid, card, and button styles
  - add responsive grid breakpoints for 4/2/1 columns

### Acceptance checklist (Phase 2)
- Our Plants section appears below hero and matches screenshot structure.
- Exactly **8 cards** render in desktop (2x4 layout).
- Every card has a visible **ADD TO CART** button.
- Section uses `assets/sample-flower-image.png` for product imagery.
- Inter typography is applied for section body/card/button text.
- Section respects desktop side margins and remains responsive.

## Next steps (later iterations)
- When you provide **mobile designs**, implement:
  - mobile nav (hamburger vs stacked)
  - hero stacking order and type scale
- After **footer** screenshot: extend plan + implement.
