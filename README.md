# Aesha.Design — static website export

Plain HTML, CSS and JavaScript, exported from the design canvas on 27 Dec 2026.
Every page has exactly three files: the page, one combined stylesheet, one combined script.

```
index.html                     Home
about.html                     About
projects.html                  Projects
project-detail.html            Case study (reads ?slug=…, e.g. project-detail.html?slug=noosom)
project-detail-horizontal.html Case study, horizontal-scroll version (archived design)
blog.html / blog-detail.html   Blog list / article (?slug=…)
shop.html / shop-detail.html   Shop list / product (?slug=…)
contact.html, links.html, privacy.html, terms.html, 404.html, style-guide.html
cms.html                       Content dashboard (CMS + Studio: Workspace, Instagram formats)

css/<page>.css                 ALL CSS for that page: design tokens, fonts, design-system
                               components, buttons, icons, page styles, hover states
js/<page>.js                   ALL JS for that page: React 18, design-system components,
                               site chrome (site.js), CMS content store, page logic
assets/images/                 Uploaded images, image-slot images (slots/), placeholders, logos
assets/fonts/                  Satoshi, Fira Sans Extra Condensed, Phosphor icon fonts
assets/audio/ambient.mp3       Lo-fi track for the sound toggle
assets/vendor/                 Libraries some effects load on demand (Matter.js for the footer
                               shapes, jQuery + ripples for the water effect)
assets/studio/                 Workspace + Instagram formats, loaded on demand by the CMS
```

## How a page works

Each page's markup lives in its JS file as a compiled template, and React renders it into
`<div id="dc-root">` with the same design-system components as the canvas (Header, Button…).
Interactions, filters, sliders, lightboxes, dark mode, the diary, the footer playground,
sound and scroll effects all run as they do on the canvas.

## Hosting

Upload the whole folder to any static host (Netlify, Vercel, Hostinger, GitHub Pages, an S3 bucket…)
and keep the folder structure. `index.html` is the home page; point the host's 404 page at `404.html`.
Serve it over http(s): the CMS uses a JavaScript module and loads Studio tools on demand,
which browsers block on `file://`.

## Content (CMS)

`cms.html` signs in with any email/password (demo gate) and saves edits in the browser
(localStorage). Pages on the same domain pick those edits up automatically.
To make edits live for everyone, add your Supabase URL and key in the `CONFIG` block of `js/cms.js`.

## Still loaded from the web

- Figma prototype embed and the Netlify live-preview iframe on the case study
- Visual-diary photos on About (hosted on aeshapatel.in)
- Supabase client (only when you turn on live mode)
# Aesha-Patel-website1
