# Responsive Personal Portfolio Page

**Live website:** https://ajay202005m-alt.github.io/responsive-portfolio/

A mobile-first, responsive one-page portfolio built with semantic HTML5 and CSS Grid/Flexbox.

## Website Performance & Accessibility Audit

Audit scope: the live GitHub Pages portfolio above. The before screenshot is from the original version served at `http://localhost:8000/`; the after screenshot is from the updated GitHub Pages deployment. The WAVE screenshot is for the live GitHub Pages URL. The results below are transcribed from the supplied screenshots.

### Lighthouse results (Mobile)

Run Lighthouse in Chrome DevTools with the **Mobile** device setting for both the before and after runs.

| Category | Before | After |
|---|---:|---:|
| Performance | 73 | 83 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 100 | 100 |

> The supplied screenshots show the original version at `http://localhost:8000/` and the updated version at the live GitHub Pages URL. They show a **10-point Performance improvement** (73 → 83), while Accessibility, Best Practices, and SEO remain unchanged. For strict reproducibility, confirm both runs used Lighthouse Mobile mode and the same Chrome/Lighthouse settings. The original baseline commit is [available here](https://github.com/ajay202005m-alt/responsive-portfolio/commit/664bb708875ad29dc6e67c0fb71ae939ef153516).

### Issues identified and fixes

1. **Referenced image assets were missing from the repository.** The HTML referenced four files under `assets/`, but the repository initially contained only `index.html`, `styles.css`, and `README.md`. This can cause broken images and failed network requests. Added the four referenced SVG illustrations to the `assets/` folder.
2. **Project preview images were not lazy-loaded.** The browser could request below-the-fold project artwork during initial page loading. Added `loading="lazy"` and `decoding="async"` to the three project images.
3. **The page had no skip link.** Keyboard users had to tab through the header navigation before reaching the main content. Added a visible-on-focus “Skip to main content” link.
4. **Anchor navigation could place section headings under the sticky header.** Added `scroll-margin-top` to anchored sections so in-page navigation has room below the sticky header.
5. **Smooth scrolling did not respect reduced-motion preferences.** Added a `prefers-reduced-motion: reduce` media query to disable smooth scrolling and minimize transitions for users who request reduced motion.
6. **Horizontal overflow was being hidden globally instead of diagnosed.** Removed `overflow-x: hidden` from the body; the layout should not conceal unintended horizontal overflow. Check at narrow viewport widths after deployment.
7. **Hero image loading priority was not explicit.** Marked the above-the-fold hero illustration with `fetchpriority="high"` and asynchronous decoding. The illustration is an SVG, so it is already a scalable, compact vector asset rather than a large raster image.

### Other checks

- The document already had a descriptive `<title>` and meta description.
- Images already had explicit `width` and `height` attributes and descriptive `alt` text.
- The page already used semantic header, nav, main, section, article, and footer landmarks.
- The navigation already had an accessible label and visible keyboard focus styling.
- WAVE was run on the live page: the supplied report shows zero errors, zero contrast errors, and zero alerts. WAVE also reports 7 features, 18 structural elements, 8 ARIA items, and an AIM score of 10/10. WAVE itself notes that manual testing is still necessary.
- The contact email is currently a sample placeholder (`ajay.example@email.com`) and should be replaced with the real contact address before the portfolio is used professionally.

### Keyboard and WAVE test checklist

- [ ] Press Tab from the top of the page; the skip link should appear first.
- [ ] Press Enter on the skip link; focus should move to the main content.
- [ ] Navigate all links using Tab and Shift+Tab; focus indicators should remain visible.
- [ ] Press Enter on navigation links; section headings should not be hidden behind the sticky header.
- [ ] Check that all images load and have meaningful alternative text.
- [x] Run the live URL through [WAVE Web Accessibility Evaluation Tool](https://wave.webaim.org/) and record the reported counts below.
- [ ] Test the layout at a narrow mobile viewport and confirm there is no horizontal scrolling.

### Final WAVE results

Results from the supplied WAVE screenshot of the live portfolio:
- Errors: **0**
- Contrast errors: **0**
- Alerts: **0**
- Features: **7**
- Structural elements: **18**
- ARIA: **8**
- AIM score: **10/10**

WAVE reports no automatically detected errors, but this does not replace manual keyboard and assistive-technology testing.

### Project sections

- **Header & Navigation:** Anchor links to About, Skills, Projects, and Contact.
- **Hero:** Introduction, action buttons, and accessible illustration.
- **About:** Development focus.
- **Skills:** Responsive skill cards.
- **Projects:** Three project cards with descriptive alt text.
- **Contact & Footer:** Contact links and back-to-top navigation.

## Files

```text
responsive-portfolio/
├── assets/
│   ├── avatar-placeholder.svg
│   ├── project-1.svg
│   ├── project-2.svg
│   └── project-3.svg
├── index.html
├── styles.css
└── README.md
```
