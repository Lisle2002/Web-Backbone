# Web Backbone

A collection of 39 reusable website components written in plain HTML, CSS and JavaScript. Copy a component into your site, fill in its placeholders, and it works, with no build tools, frameworks or package installs.

**Full catalog and setup instructions:** [web-backbone/README.md](web-backbone/README.md)

## What's included

| Category | Examples |
| --- | --- |
| Contact, location and bookings | Google Map embed, directions links, Calendly booking, contact links, contact form, newsletter sign-up, add to calendar |
| Navigation and interaction | Responsive mobile menu, FAQ accordion, tabs, modal dialog, announcement banner, back-to-top button, share button, light/dark theme toggle |
| Media and content | Responsive images and video, photo gallery with lightbox, on-page search and filter, "Open now" business hours, data tables from CSV or JSON |
| Metadata and integrations | Page metadata, social link previews, favicons and web app manifest, JSON-LD structured data, analytics with consent, robots.txt and sitemap.xml |

## Quick start

1. Choose a component from the [catalog](web-backbone/README.md).
2. Read its setup instructions for placement, required services and settings.
3. Copy the component: styles in `<head>`, markup where the feature belongs, and scripts before `</body>`.
4. Replace the `YOUR_*` placeholders and sample content with your site's own values.
5. Open the page and check the feature before publishing.

Each component file is standalone. If you use several on one page, the optional [shared bundle](web-backbone/shared-core/README.md) avoids loading the same code twice.

## Repository layout

| Path | Contents |
| --- | --- |
| `web-backbone/components/` | One folder per component, with its code and setup instructions |
| `web-backbone/shared-core/` | Optional shared scripts and styles for using several components together |
| `web-backbone/README.md` | Full catalog, configuration notes and compatibility |

## License

[MIT](LICENSE)
