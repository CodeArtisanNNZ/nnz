# Portfolio and bookshelf architecture

The portfolio is a static site with separate entry points for the bookshelf, writing and recipes. The Pages build runs `node scripts/build-content.mjs` before uploading the site.

## Components

| Component | Source | Responsibility |
| --- | --- | --- |
| Portfolio | `index.html`, `script.js`, `styles.css` | Landing page and shared presentation. |
| Bookshelf | `content/`, `scripts/build-content.mjs`, `library-content.js` | Source writing, build logic and browser-readable content. |
| Other collections | `writer.html`, `recipes.html`, `recipes-data.js` | Writing and recipe experiences. |

## Maintenance

Add publishable writing under the relevant content category. Run the content build and preview `book.html`. Drafts placed in the published tree may be accessible by direct URL.
