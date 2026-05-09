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
- This plan file is updated to reflect latest implemented code and asset naming.

## Next steps (later iterations)
- When you provide **mobile designs**, implement:
  - mobile nav (hamburger vs stacked)
  - hero stacking order and type scale
- After you provide **main section** screenshot(s): extend plan + implement.
- After **footer** screenshot: extend plan + implement.
