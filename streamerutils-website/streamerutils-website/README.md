# StreamerUtils website

A free, static landing page designed for Cloudflare Pages.

## Preview locally
Open `index.html` in a browser.

## Publish free with Cloudflare Pages
1. Create a GitHub account (if you do not already have one) and a new public repository named `streamerutils-website`.
2. Upload `index.html` to the repository root and commit it.
3. Sign in to Cloudflare and open Workers & Pages: https://dash.cloudflare.com/
4. Choose **Create application** → **Pages** → **Connect to Git**.
5. Select your repository. For a plain HTML site, use no framework, leave the build command empty, and set the build output directory to `/` (or the repository root, depending on the setup screen).
6. Deploy. Cloudflare will give you a free `*.pages.dev` address.

## Before publishing
- Replace the placeholder feature descriptions with the actual mod features.
- Add the correct Minecraft version and mod loader (Fabric / Forge / NeoForge).
- Replace the release placeholder with a real download or release-page URL.
- Replace the sample email address if you keep the release-updates link.
- Add your own screenshots and project/community links if wanted.

No paid domain or paid hosting is required for the `*.pages.dev` address. A custom `.com`, `.store`, or `.live` domain usually costs money, so this starter uses the free Cloudflare subdomain.
