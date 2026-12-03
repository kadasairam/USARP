# USARP Agency website

Landing page for usarp.agency: services, pricing, packages, enquiry form, WhatsApp button.

## Folder structure

```
usarp-website/
├── index.html              Page content
├── robots.txt              Search engine rules
├── sitemap.xml             Sitemap for Google Search Console
└── assets/
    ├── css/style.css       All styles
    ├── js/main.js          Form, WhatsApp, animations
    ├── images/             Photos (.webp)
    └── brand/              Logo mark (also the favicon) and wordmark
```

## Settings to change before going live

All in `assets/js/main.js`:

| Setting | What to put there |
| --- | --- |
| `WHATSAPP_NUMBER` | Your number with country code, digits only, e.g. `91` + 10-digit mobile |
| `WHATSAPP_TEXT` | The message pre-filled when a visitor opens WhatsApp |
| `FORM_ENDPOINT` | Your n8n webhook URL (or Formspree, etc.). Empty = form only shows the thank-you message |

## Going live

1. Upload the **contents** of this folder to your hosting root (or deploy the folder to Cloudflare Pages).
2. Keep the folder structure as it is; the page uses relative paths like `assets/images/...`.
3. Submit `https://usarp.agency/sitemap.xml` in Google Search Console.
4. Update `lastmod` in `sitemap.xml` when the page changes.

## Previewing locally

Open `index.html` in a browser. All files load from this folder; only the font comes from Google Fonts.
