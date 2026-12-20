# Shudh by Shoonyaa

Pure organic grains — nothing added, nothing mixed.

**Live:** [https://shudh-by-shoonyaa.netlify.app](https://shudh-by-shoonyaa.netlify.app)  
**Brand:** Khao Shudh, laayo Shoonyaa.  
**Line:** From the cosmos to your kitchen — pure.

Part of the [Shoonyaa](https://shoonyaa.life) house.

## Stack

- Single-page static HTML + CSS + vanilla JS
- Hosted on **Netlify**
- Fonts: Cormorant Garamond + Inter
- WhatsApp order: `+91 90418 36107`

## Local

```bash
npx serve .
# or open index.html in a browser
```

## Deploy (Netlify)

Push to `main` after linking the repo in Netlify, or:

```bash
npx netlify deploy --prod --dir=.
```

Site ID: `531bf522-f404-450d-998c-6d7546f31a38`

## Custom domain — `shudh.shoonyaa.life`

1. **Netlify** → Domain management → Add custom domain → `shudh.shoonyaa.life`
2. **DNS** (where `shoonyaa.life` is managed) add:
   | Type  | Name  | Value                              |
   |-------|-------|------------------------------------|
   | CNAME | shudh | `shudh-by-shoonyaa.netlify.app`    |
3. Wait for DNS propagation + automatic Let’s Encrypt SSL

Optional apex (`shoonyaa.life` / `www`) can redirect to the subdomain later.

## Vercel option

Same static files work on Vercel:

```bash
npx vercel --prod
```

Or connect this GitHub repo in the Vercel dashboard and deploy. Custom domain steps are similar (add domain → CNAME to `cname.vercel-dns.com`).

## Contact

- WhatsApp: [+91 90418 36107](https://wa.me/919041836107)
- Parent brand: [shoonyaa.life](https://shoonyaa.life)
