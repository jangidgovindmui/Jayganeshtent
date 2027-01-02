# Jay Ganesh Tent Events — Ranthambore

Production website maintained by Maruty Techs.

## Structure

- `index.html` — public GitHub Pages entry; references versioned frontend assets.
- `assets/` — compiled application bundle, base stylesheet and local fonts.
- `styles/layout.css` — responsive layout and header / contact / team presentation.
- `experience.css` — interactions and shared presentation.
- `finishing.css` — final responsive design, accessibility and client-facing polish.
- `images/` — approved photos, video clips, logos and thumbnail variants.
- `public-homepage.json` — fallback homepage catalogue (live admin catalogue takes priority).
- `admin/index.html` — link to the independently secured admin.
- `admin/panel.js` — admin frontend; cloud backend pins it to a reviewed revision.
- `photo-credits.html` — credits for licensed third-party photos.

## Deployment and maintenance

GitHub Pages deploys the main branch from the repository root. Open the live site at
https://jangidgovindmui.github.io/Jayganeshtent/ and the protected admin at
https://jangidgovindmui.github.io/Jayganeshtent/admin/.

The admin stores its live catalogue and sessions server-side. Do not put account
credentials or secret bindings into this repository. Editing the fallback catalogue
does not overwrite the live catalogue. Existing image variants are intentional;
retain them for gallery previews and the admin media library.

When changing presentation, preserve existing public and admin functionality and
check both mobile and desktop widths, photo loading, link destinations and admin
navigation. Bump the public asset revision for changed resources; update the
backend's pinned admin asset revision only after checking the candidate.
