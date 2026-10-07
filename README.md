# Wayne Matongera - CIS Student Portfolio

This project is a responsive student portfolio page in `Student_Portfolio.html`.
It retains the About, Skills, Contact, and footer content from the original
portfolio.

##Styling and layout

- `styles.css` contains the shared page defaults, box-model spacing, readable
  type styles, skill-card grid, and mobile-first breakpoints.
- Tailwind is used in two sections: the header (including its Flexbox layout
  and navigation) and the contact section (including the form layout and
  button). Both use `sm:` responsive variants.
- CSS Grid lays out the skills list; `auto-fit`, `minmax()`, and `gap` let the
  cards reflow as space changes. At 80rem, the skills use five equal columns.
- The linked custom stylesheet handles shared page defaults, the skill cards,
  and spacing that is not otherwise styled with Tailwind. It does not duplicate
  the Tailwind header or contact-form styles.
- Tailwind is loaded from its Play CDN, so an internet connection is needed for
  those utility styles. The page content and custom stylesheet still load
  without it.
- Custom CSS media queries begin at `48rem` and `80rem`, above the mobile-first
  base styles.

## Testing

The HTML structure, unique IDs, internal navigation targets, and matching
labels for all form controls were checked. Browser rendering was checked at
375px, 768px, and 1280px. Each viewport had no horizontal overflow. The header
stacked on mobile and changed to a row at 768px and above; the form changed from
one column to two at wider widths; and the skills changed from one column to
two at 768px and five at 1280px.

During the browser checks, no JavaScript errors or unhandled promise
rejections were observed. Tailwind and the external stylesheet both loaded and
applied their styles. Keyboard focus and visual appearance should still be
reviewed manually in the browser. Tailwind's CDN requires internet access.

The contact form has no submission service configured, so it is for visual and
accessibility practice and does not deliver messages.
