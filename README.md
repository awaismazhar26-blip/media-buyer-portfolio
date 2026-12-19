# Mazhar Awais - Meta Ads Portfolio

A static, single-page portfolio site. No build step, no framework, no server needed.
Plain HTML, CSS and JavaScript, with Lucide icons bundled locally.

## Folder structure

```
mazhar-portfolio/
  index.html          The whole site (markup, styles, scripts)
  js/lucide.min.js    Icon library (Lucide 0.468.0), loaded locally
  assets/
    profile.jpg       Hero portrait
    ads-01.webp ...   Ads Manager screenshots (client names blurred)
    ads-14.webp
  README.md
```

## Run it locally

Open `index.html` in any browser. Fonts (Inter, Space Grotesk, JetBrains Mono)
load from Google Fonts, so an internet connection gives the intended look.
Without it the page falls back to system fonts.

## Edit your content

Everything lives in `index.html`.

- **Contact details and photo:** the `CONFIG` object near the bottom, inside the `<script>` tag.
  Change `email`, `linkedin`, `linkedinUrl`, `whatsapp`, `whatsappUrl` and `profileImage`.
- **Case studies:** the `CASES` list, just under `CONFIG`. Each entry has a tab name, title,
  tags, an `image` path and a one-line `focus`.
- **Screenshots:** replace files in `assets/` (keep the names) or edit the `SHOTS` list near the end of the script.
- **Services:** the `SERVICES` list.
- **Stats:** the `.stats` block. The `$1M+` and `70+` figures are draft claims. Confirm them before launch.
- **Experience timeline:** the `#journey` section.
- **Colours and fonts:** the CSS variables at the top of the `<style>` block (`:root`).

## Contact form

Submitting the form opens WhatsApp (to the number in `CONFIG.whatsappUrl`) with the visitor's
name, email, business, budget and message already written. The visitor presses send in WhatsApp.
Nothing is stored on a server.

## Put it online (free options)

- **Netlify:** drag the whole `mazhar-portfolio` folder onto app.netlify.com/drop.
- **Cloudflare Pages / Vercel:** create a project and upload the folder, no build command, output directory is the root.
- **GitHub Pages:** push the folder to a repository and enable Pages from the main branch.

After it is live, connect your own domain in the host's settings.

## Before you share it

- The screenshots show real ad account figures. Client names are blurred, but confirm your clients are happy for the numbers to be public.
- Check the draft stats ($1M+ ad spend, 70+ clients).
