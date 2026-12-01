# Wayne Matongera - CIS Student Portfolio

A responsive, semantic one-page student portfolio (`Student_Portfolio.html`) with About, Skills and Contact sections, built for Web Technologies (CIS2103) Practical Assignments 1 and 2.

## Project structure

| File | Purpose |
| --- | --- |
| `Student_Portfolio.html` | Semantic HTML5 page (header, nav, main, sections, article, aside, footer) |
| `styles.css` | Custom mobile-first CSS: page defaults, About layout, skills grid, footer |
| `images/avatar.svg` | Initials avatar used in the About section |
| `PROMPT_LOG.md` | Prompt, raw AI output, final edited bio and reflection (Assignment 1, Part C) |

## Prompt Log

The full prompt log (exact prompt, raw AI output, final edited version and reflection) is in [PROMPT_LOG.md](PROMPT_LOG.md).

## Accessibility

Fixes applied to the page:

- **Navigation links did not work.** The nav used `href="about"` instead of `href="#about"`, so the links pointed to non-existent files rather than the page sections. Fixed to `#about`, `#skills` and `#contact`.
- **Phone label was not linked to its input.** The label used `for="Phone"` but the input id was `phone` (ids are case-sensitive). Fixed so every input has a matching `for`/`id` pair.
- **`<article>` was used as a one-line caption.** It is now a real article containing a heading and the bio paragraphs, and the quick facts sit in an `<aside>`.
- Every image has meaningful alt text, headings are nested h1 > h2 > h3, text colours meet WCAG AA contrast, and form controls have visible focus rings.

Peer reviewer feedback from the Unit II practical session:
> **Issue found:** The contact form fields were not clearly associated with their labels, which could make them harder for assistive technology users to identify. **Fix:** added matching `for` and `id` attributes for each form field.

## Responsive Notes

**Breakpoints tested:** 375px (mobile), 768px (tablet) and 1280px (desktop), in headless Chromium at those exact widths. At each width there was no horizontal scrolling, no element overflowed the viewport and the browser console showed no errors or warnings. (Re-check in your own browser's device toolbar before submitting.)

**Mobile-first approach:** base styles in `styles.css` target small screens. Two hand-written `min-width` media queries layer on top: `48rem` (tablet) and `80rem` (desktop).

| Breakpoint | What changes |
| --- | --- |
| Base (< 48rem) | Single column everywhere; header stacks; avatar centred; skills stack |
| `sm:` / 48rem | Header becomes a row; form becomes two columns; About becomes avatar / bio / facts; skills show 2+ columns; larger section padding |
| 80rem | Skills show five equal columns; more vertical spacing |

**Flexbox (Tailwind, header):** the header uses `flex`, `flex-col` → `sm:flex-row`, `sm:items-center`, `sm:justify-between` and `gap`. Flexbox suits the header because it is a one-dimensional row (title on the left, nav on the right) that stacks on mobile. The nav list also uses `flex flex-wrap gap-x-6 gap-y-2`.

**Grid (custom CSS):**
- `.skills-list` uses `repeat(auto-fit, minmax(min(100%, 14rem), 1fr))` with `gap`, so cards reflow by available space; at 80rem it becomes `repeat(5, minmax(0, 1fr))`.
- `.about-layout` uses `10rem 2fr 1fr` columns at tablet and up.
- The contact form uses Tailwind `grid gap-4 sm:grid-cols-2`.
Grid suits these because they are two-dimensional layouts where items must align in both rows and columns.

**Tailwind utilities:** the **header/nav** and the **Contact section/form** are styled with Tailwind utility classes (including the `sm:` responsive variant). Tailwind is loaded through the Play CDN script, so an internet connection is needed for those styles.

**Split between Tailwind and custom CSS:** Tailwind is used for the two components that are mostly spacing, flex and form-field styling. `styles.css` handles page-wide defaults, section cards, the About layout, the skills grid and the footer. Rules in `styles.css` are scoped under `main` so Tailwind's base reset (which loads after the stylesheet) cannot override them, and no element is styled twice by both systems.

## Testing

- Breakpoints 375px, 768px and 1280px checked (see Responsive Notes).
- All internal nav links point to existing ids; all form inputs have matching labels.
- Native validation (no JavaScript): `required`, `type="email"`, `type="tel"` with `pattern`, and `minlength` on name and message.
- The form has no submission service attached (`action="#"`), so it validates in the browser but does not deliver messages.
