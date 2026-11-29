# Ben Williams – Book Services Website

A fast, static website for book editing, formatting, beta reading, cover design, audiobook production and journal design. No build step or dependencies.

## Project structure

```
ben-williams-website/
├── index.html          Page structure and content
├── css/style.css       All styling (colors are variables at the top)
├── js/main.js          Service data, service pages, menu, quote form
├── images/             Portfolio images
│   ├── tween-talk-cover.jpg
│   ├── book-formatting-sample.jpg
│   └── journal-design-sample.jpg
├── favicon.svg         Browser tab icon
└── README.md
```

## Run locally

Open `index.html` in a browser. Or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Deploy

Upload the whole folder to any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages, or your hosting file manager). Keep the folder structure unchanged.

## Common edits

| What | Where |
|---|---|
| Email (benw54358@gmail.com) | `index.html` (Contact section) and `js/main.js` (quote form) |
| WhatsApp (09045364907) | `index.html` and `js/main.js` (links use `2349045364907`) |
| Services, included items, turnaround | `S` list at the top of `js/main.js` |
| Testimonials | `index.html`, section `#testimonials` (currently sample text; replace with real reviews) |
| Portfolio | `index.html`, section `#portfolio`, plus files in `images/` |
| Colors and fonts | `:root` variables at the top of `css/style.css` |

## Navigation

Single page with section links (Home, Services, Portfolio, Reviews, Packages, About, FAQ, Contact). Each service also has its own page at `#editing`, `#formatting`, `#beta`, `#cover`, `#audio` and `#journal`.

## Notes

- The quote form opens the visitor's email app. To receive submissions automatically, connect it to a form service.
- Fonts load from Google Fonts. The site falls back to system fonts if offline.
- Get permission from clients before showing their book pages in the portfolio.
