# Kiran Pradhan — Personal Portfolio

A responsive, static personal portfolio built with plain HTML, CSS and JavaScript. It is designed for GitHub Pages or Cloudflare Pages and does not require a framework, package installation, build command, database or CMS.

## Design direction: Contemporary Newari Editorial

The visual language combines a modern editorial portfolio with subtle architectural references to the Kathmandu Valley. It is intentionally not a literal reconstruction of a historic building or a generic “vintage” theme.

The cultural references are used as visual structure:

- A **tikijhya-inspired trellis** informs the geometric lattice panels beside the portrait.
- A **layered timber surround** and an arched opening shape the portrait frame.
- A restrained **torana-inspired crown** provides the carved horizontal detail above the window.
- A warm **brick-masonry texture**, projecting sill and small rosette details carry the architectural feeling into the project imagery and section dividers.
- The site avoids using religious figures or sacred symbols as decoration. The patterns are geometric and architectural in character.

The frame is an original contemporary graphic interpretation. It is not presented as a historically exact replica of a specific Newar window type or monument.

## Typography

- **Cormorant Garamond** — large editorial headings and selected italic emphasis.
- **DM Sans** — paragraphs, navigation and interface text.
- **IBM Plex Mono** — small technical labels, folio numbers and section markers only.

The body copy is designed around comfortable reading sizes. Small monospaced labels are intentionally secondary and should not be used for important information.

## Colour system

The palette is built from warm, low-chroma materials: parchment, dark timber, brick red and aged brass. Muted leaf green is used as a balancing cool counterpoint.

| Role | Colour | Use |
|---|---|---|
| Parchment | `#F1E9DA` | Main page background |
| Soft paper | `#FBF6EC` | Captions and light surfaces |
| Warm paper | `#E5D9C7` | Secondary sections |
| Ink | `#302720` | Main text |
| Muted ink | `#665B50` | Paragraphs and secondary text |
| Deep leaf | `#34483A` | Accent panels and structure |
| Brick | `#A64F3C` | Primary warm accent |
| Brick ink | `#91402F` | Accessible accent text |
| Aged brass | `#B78D59` | Borders, highlights and fine details |
| Sage | `#D1D8CA` | Supporting cool neutral |

The dark theme uses warm charcoal and timber rather than pure black. Colour contrast is deliberately prioritised over decorative colour.

## Files

```text
kiran-pradhan-portfolio/
├── index.html
├── styles.css
├── script.js
├── favicon.svg
├── site.webmanifest
├── robots.txt
├── README.md
└── assets/
    ├── kiran-pradhan-portrait.webp
    ├── projects/
    │   ├── futuressoft.webp
    │   ├── jeetwin.webp
    │   └── lalit-heritage.webp
    ├── torana-ornament.svg
    ├── lattice-panel.svg
    ├── brick-wall.svg
    ├── social-preview.svg
    ├── social-preview.png
    ├── favicon-32.png
    ├── apple-touch-icon.png
    ├── icon-192.png
    └── icon-512.png
```

## Editing the site

Use VS Code, Cursor, Notepad++ or another text editor. The visible website content is in `index.html`.

### Update the words

- **Hero headline and introduction:** edit the first `<section class="hero">` in `index.html`.
- **Project descriptions and links:** edit the three `<article class="project-row">` blocks. Confirm your precise contribution before publishing.
- **Focus areas and tools:** edit the `#focus` section.
- **About section:** edit the `#about` section.
- **LinkedIn URL:** search for `linkedin.com/in/kiran-pradhan-000a56197/` and replace it only if your profile URL changes.
- **Contact method:** LinkedIn is currently the only public contact route because no public email address was supplied.

### Update the portrait

Replace `assets/kiran-pradhan-portrait.webp` with a better-resolution image using the same filename, or update its `src` in `index.html`. The current portrait is a circular crop extracted from the LinkedIn screenshot provided for the design. A clean, high-resolution original will look sharper.

### Update project artwork

The three selected-work images are optimised WebP crops from the reference boards you supplied:

- `assets/projects/futuressoft.webp` — Futuressoft laptop and mobile website concept.
- `assets/projects/jeetwin.webp` — Jeetwin News and Jeetwin Sports publishing concept.
- `assets/projects/lalit-heritage.webp` — Lalit Heritage Home concept with a carved-window treatment.

These are presentation mockups supplied for the portfolio, not independently verified screenshots of live production pages, client-approved deliverables or performance evidence. Replace them with approved live screenshots when available. The three source boards were cropped and converted to WebP for faster page loading.

### Update the architectural motifs

- `assets/torana-ornament.svg` — horizontal carved-panel-inspired ornament above the portrait window.
- `assets/lattice-panel.svg` — repeating trellis geometry used in the portrait side panels and decorative section details.
- `assets/brick-wall.svg` — repeating masonry texture behind the portrait frame.

The motif artwork can be changed directly in any vector editor or text editor. Keep the SVG filenames if you want the existing CSS to keep working.

### Edit the “What I Do” section

- The section introduction, all four service titles and descriptions, inline service diagrams and five tool names are in the `#focus` section of `index.html`.
- The service cards use an asymmetric 7/5 and 5/7 column arrangement on desktop, a two-column arrangement on tablet and a single-column arrangement on smaller phones.
- Service diagram artwork is inline SVG inside `index.html`; its colours, card frames, hover transitions and responsive layout are controlled by the final `FINAL ART DIRECTION — WHAT I DO` block at the end of `styles.css`.
- Edit service wording in HTML. Edit the card and diagram appearance in CSS. The diagrams do not require external libraries.

## Update colours and fonts

The global colour tokens are at the end of `styles.css` in the `V3 — CONTEMPORARY NEWARI EDITORIAL` section. The “What I Do” section has its own scoped colour tokens in the final `FINAL ART DIRECTION — WHAT I DO` block so its warm parchment, ink and terracotta palette can be refined without changing unrelated sections. The service diagrams are inline SVGs and their fallback colours are defined in the markup, with CSS providing the theme and hover treatments. Dark-theme colours are defined in `html[data-theme="dark"]`. Edit these variables first rather than changing every component individually.

Google Fonts are loaded in the `<head>` of `index.html`. The site has system fallbacks if the font service is unavailable.

### Update favicon and social preview

- `favicon.svg` is the main scalable browser icon.
- PNG icon sizes are in `assets/` and are used for older browsers and installable-site metadata.
- `assets/social-preview.svg` is the editable social-card artwork; `assets/social-preview.png` is its rendered 1200 × 630 version.

If you change the favicon SVG, regenerate the PNG sizes (32, 180, 192 and 512px). If you change the social preview SVG, export it again at 1200 × 630px.

## Preview locally

1. Extract the ZIP.
2. Open a terminal in the project folder.
3. Run:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser.

A local server is preferable to opening `index.html` directly because it provides a more reliable preview of the web manifest and local assets.

## Recommended publishing setup: GitHub + Cloudflare Pages

Use GitHub to store and edit the source and Cloudflare Pages to host the live website.

1. Create a GitHub repository, for example `kiran-pradhan-portfolio`.
2. Upload the **contents** of this folder to the repository root. `index.html` must be at the root, not nested inside another folder.
3. In Cloudflare, open **Workers & Pages** and create a Pages project using **Connect to Git**.
4. Choose the GitHub repository and use these settings:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: leave blank
   - Build output directory: `.` (repository root)
   - Root directory (advanced): leave blank to use the repository root
5. Deploy and check the generated `*.pages.dev` address.
6. In the Pages project, open **Custom domains** and add your existing domain. Follow the DNS instructions shown by Cloudflare.
7. Check the custom domain on desktop and mobile.

After this, edit the files locally, commit and push to GitHub. Cloudflare Pages will automatically redeploy when the connected branch changes.

## Before launch

- [ ] Replace the screenshot-derived portrait with the original high-resolution photo if available.
- [ ] Confirm that each project description accurately represents your role and contribution.
- [ ] Add verified employment history, qualifications, certifications and measurable results only if you want them public.
- [ ] Replace the supplied presentation mockups in `assets/projects/` with genuine screenshots or approved photos when available.
- [ ] Confirm the final custom domain and add its canonical URL in the HTML.
- [ ] Change `og:image` and `twitter:image` to the full absolute social-preview URL, e.g. `https://yourdomain.com/assets/social-preview.png`.
- [ ] Add an XML sitemap after the final domain is known.
- [ ] Check all external links, dark theme, keyboard focus and mobile navigation.

## Accessibility and performance

- Semantic landmarks and a skip link are included.
- Body copy is designed around comfortable reading sizes and high text contrast.
- The portrait is prioritised; project art is lazy-loaded.
- Animations use opacity and transforms and respect `prefers-reduced-motion`.
- Navigation and theme controls have accessible labels and keyboard support.
- No third-party JavaScript libraries are required.

## Cultural design references

The architectural treatment was informed by these references:

- [Asia InCH — Craft in Architecture: Wood Carving of Nepal](https://asiainch.org/craft/craft-in-architecture-woodcarving/), including Newar latticed windows and carved architectural details.
- [ICOMOS Nepal — Hanuman Dhoka Inventory Report](https://icomosnepal.org.np/public/storage/download/2025/03/251-hanuman-dhoka-inventory-report-full.pdf), whose architectural glossary records Newar window forms including Tikijhyaa and Sanjhyaa.
- [Rubin Museum — Torana of the Main Shrine at Yetakha Baha](https://rubinmuseum.org/projecthimalayanart/essays/torana-of-the-main-shrine-at-yetakha-baha/), for the architectural role and visual treatment of torana panels.
