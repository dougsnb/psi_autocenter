# PSI Autocenter — landing page responsiva

The standalone page is a responsive PSI Autocenter landing page, exported
from a visual design tool and enhanced with responsive layout and accessibility
rules. The exported inline styles preserve the original art direction; the
stylesheet in `Main.dc.html` provides responsive behavior and shared tokens.

## Contents

- `Main.dc.html` — the artboard (a Design Component: an `<x-dc>`
  template + a small logic class). The values to replicate live in its
  inline `style="…"` attributes and the `<helmet><style>` block.
- `favicon.svg` — square PSI monogram used as the browser tab icon.
- `assets/` — files uploaded to the design (images, fonts, media)
- `support.js`, `vendor/react*.js` — the runtime that renders the
  component in a browser; not part of the design.

## Design system and responsive behavior

- **Palette:** charcoal `#1b1b1b`, raised surfaces `#202020` / `#292929`,
  PSI red `#d8140f`, primary text `#fff`, muted text `#d0d0d0`.
- **Typography:** Orbitron for display and navigation; Outfit for body copy.
- **Spacing:** 8px base rhythm, with fluid gutters and section spacing.
- **Controls:** pill-shaped red or white calls to action; form controls and
  links keep at least 44px of touch height and show a visible keyboard focus.
- **Color scheme:** dark by default, matching the PSI art direction.
- **Motion:** staggered hero entrance, gently floating car, scroll reveals, and
  subtle hover feedback; animations are disabled for reduced-motion preference.
- **WhatsApp booking:** every field is required: name, telephone, email,
  vehicle model, service, and urgency. The form creates a prefilled message
  and opens WhatsApp for the visitor to review and send; the footer contact
  links directly to the PSI number.
- **Images:** WebP variants are preferred with PNG/JPEG fallbacks; hero art
  loads eagerly at high priority and below-the-fold result photography is lazy.
- **Breakpoints:** mobile through 767px, tablet 768–1023px, desktop
  1024–1439px, and large screens from 1440px.

### Mobile wireframe (320–767px)

1. **Header:** logo and booking CTA on the first row; a native expandable
   Menu disclosure reveals the section links on the next row.
2. **Hero:** centered headline, car image, short description, and booking CTA;
   the three service promises sit immediately below in a compact row.
3. **Content:** service cards, differentiators, results image, booking fields,
   and testimonials flow in a single column. Booking fields and service choices
   stack for easy mobile use.
4. **Footer:** supported vehicle makes wrap into centered rows; footer details
   use two columns and collapse naturally on very narrow screens.

Tablet keeps the horizontal navigation and uses two-column cards. Desktop uses
three-to-four-column content grids, while large screens expand the page maximum
width without stretching text or controls. On shorter desktop viewports, the
hero scales down so its headline, vehicle image, and primary action fit in the
first screen; the remaining page continues below.

## Uploaded files

Images, fonts and media uploaded to the design are written once each under
`assets/` — 3 in this export — and the exported files refer to them there. A
reference a script puts together while the page runs (for example
`"/_blob/" + id`) is not rewritten and does not load from this folder.

## Viewing

Serve the folder (e.g. `python3 -m http.server`) and open `Main.dc.html`;
some browsers block the scripts over file://.

## Deploying on Vercel

Import the GitHub repository with the project root as the Root Directory,
select the **Other** framework preset, and leave the Build Command empty. The
`vercel.json` rewrite serves `Main.dc.html` at `/` without duplicating the
page or changing asset paths. Security headers are configured there; the
Content Security Policy is report-only until the inline scripts and styles
are migrated and its reports have been reviewed.
