# Responsive Personal Portfolio Page

**Live website:** https://ajay202005m-alt.github.io/responsive-portfolio/

A mobile-first, responsive one-page portfolio built with semantic HTML5 and CSS Grid/Flexbox.

## Website Performance & Accessibility Audit

Audit scope: the live GitHub Pages portfolio above. The source review identified and fixed the issues listed below. Lighthouse scores and WAVE results are deliberately not fabricated; record the values from your own Chrome/WAVE runs in the results table before submitting.

### Lighthouse results (Mobile)

Run Lighthouse in Chrome DevTools with the **Mobile** device setting for both the before and after runs.

| Category | Before | After |
|---|---:|---:|
| Performance | Not recorded — run baseline before applying fixes | Pending post-fix run |
| Accessibility | Not recorded — run baseline before applying fixes | Pending post-fix run |
| Best Practices | Not recorded — run baseline before applying fixes | Pending post-fix run |
| SEO | Not recorded — run baseline before applying fixes | Pending post-fix run |

> Important: The original baseline must be measured against the original deployed commit. The current deployed version contains the fixes below. If you did not save the original Lighthouse report before the changes, use the GitHub commit history to temporarily deploy the original commit, run Lighthouse, then restore the latest commit and run it again. Keep the same Chrome version, Mobile mode, and test conditions.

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
- The color palette uses dark text on light surfaces and white text on dark surfaces; still verify the live page with WAVE and record any remaining alerts.
- The contact email is currently a sample placeholder (`ajay.example@email.com`) and should be replaced with the real contact address before the portfolio is used professionally.

### Keyboard and WAVE test checklist

- [ ] Press Tab from the top of the page; the skip link should appear first.
- [ ] Press Enter on the skip link; focus should move to the main content.
- [ ] Navigate all links using Tab and Shift+Tab; focus indicators should remain visible.
- [ ] Press Enter on navigation links; section headings should not be hidden behind the sticky header.
- [ ] Check that all images load and have meaningful alternative text.
- [ ] Run the live URL through [WAVE Web Accessibility Evaluation Tool](https://wave.webaim.org/) and record any errors, alerts, and contrast errors here.
- [ ] Test the layout at a narrow mobile viewport and confirm there is no horizontal scrolling.

### Final WAVE results

Not yet recorded. Add the actual WAVE counts after testing the live URL:
- Errors: Pending
- Contrast errors: Pending
- Alerts: Pending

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
