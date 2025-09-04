EDTECH COURSE DISCOVERY PORTAL (HTML + CSS ONLY)

Pages:
- index.html        (Home)
- courses.html      (Courses listing)
- course.html       (Course detail template)
- about.html        (About page)
- contact.html      (Contact page)
- assets/styles.css (Global styles / themes)

THEME SYSTEM (no JS):
- Auto respects user preferences:
  * Dark mode via prefers-color-scheme
  * High contrast via prefers-contrast
- Manual toggles (progressive enhancement) using CSS :has():
  * Dark: header switch toggles #theme-toggle
  * High contrast: HC checkbox toggles #contrast-toggle
  Note: :has() is supported on modern browsers; no persistence across pages.

ACCESSIBILITY (WCAG-oriented):
- Landmarks: header, nav, main, footer
- Skip link, aria labels, focus-visible ring
- Color contrast tuned for AA
- Motion respects prefers-reduced-motion
- Semantic headings and lists

RESPONSIVENESS:
- Mobile-first; scales from 360px to ≥1440px with Grid + Flexbox
- Fluid type (clamp), container widths, and card grids

PERFORMANCE:
- System font stack, lean CSS, no JS
- Placeholder CSS gradients for images (replace with <img> as needed)

HOW TO USE:
1) Open index.html to start.
2) Duplicate course.html for each real course and update content.
3) Replace gradient placeholders with real images using <img> and <picture> for responsive sources.
4) Validate with a11y tools (e.g., Lighthouse) and tweak tokens in styles.css.
