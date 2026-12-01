# Learnify — Online Learning Platform (Web Dev I Lab Assignment 5)

## Project Title & Theme
- **Project Title:** Learnify — Responsive Online Learning Platform UI
- **Theme:** Online Learning Platform (Capstone Lab Assignment 5)

## Description of Implemented Sections
1. **Header & Primary Navigation (`<header>`, `<nav>`):** Includes an accessible "Skip to main content" link, brand logo (`Learnify`), live-styled course search bar, internal section links, and Login/Sign Up CTA buttons.
2. **Hero / Banner (`<section>`):** Features a subtle CSS keyframe entrance animation (`heroFadeSlide`), headline, tagline, interactive search bar with `Find Courses` CTA, and platform highlight metrics.
3. **Popular Categories (`<section>`):** Displays 8 core learning domains (Development, Design, Business, Languages, Academics, Music, Lifestyle, Science) in a responsive CSS Grid.
4. **Featured Courses & Visual Filters (`<section>`, `<aside>`, `<article>`):** Includes filter controls (`Level`, `Price`, `Certificate`) and 3 structured course cards with embedded SVG thumbnails, ratings, pricing, and enrollment CTAs.
5. **Learner Testimonials (`<section>`, `<article>`):** Highlights verified student feedback with star ratings and learner profiles.
6. **Pricing Plans (`<section>`, `<article>`):** Compares Starter, Pro Learner (highlighted), and Teams tiers with clear feature lists.
7. **Contact & Inquiry Form (`<section>`, `<form>`):** Accessible form with `<label>`, `required` attributes, placeholders, and validation types.
8. **Footer (`<footer>`):** Contains platform summary, quick navigation links, SVG social media icons, and copyright notice.

## Breakpoints & Layout Techniques
- **Layout Techniques:**
  - **CSS Flexbox:** Used for header alignment, navigation links, search bar controls, course card footers, and hero statistics.
  - **CSS Grid:** Used for Popular Categories, Featured Courses, Testimonials, Pricing cards, Contact layout, and Footer columns.
  - **CSS Custom Properties (`:root`):** Centralized variables for colors, typography, border radii, shadows, and transitions (`transition: all 0.25s ease`).
- **Responsive Breakpoints:**
  - **Desktop (`>= 1024px`):** 4-column category grid, 3-column course/testimonial/pricing grids, horizontal header layout.
  - **Tablet (`<= 1023px` & `<= 768px`):** Stacks header items vertically at `<= 768px` and collapses content grids into single-column layouts for readability.
  - **Mobile (`<= 480px`):** Single-column category cards, stacked hero search input/button, and full-width filter controls.

## How to Open & View
1. **Locally:** Extract the project folder and double-click `index.html` in any modern web browser (all CSS and SVG thumbnails are self-contained inside `index.html`).
2. **GitHub Pages:** Upload `index.html` and `README.md` to your `capstone-StudentName-lab5` repository, go to **Settings > Pages**, select the `main` branch root folder, and save to publish.
