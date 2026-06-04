# Minimalist Unity Asset Publisher Website

This folder contains a fully responsive, high-aesthetic, minimalist portfolio website for your Unity Asset publishing brand.

## File Structure
- `index.html` - The structural content of the site.
- `style.css` - Custom styling, layout, and typography.
- `README.md` - This deployment guide.

## Project Media & Assets

The project card includes a **colour-variant switcher**. The grey preset plays the looping video; the other presets swap in a still screenshot instantly when clicked. The active swatch gets a coloured ring.

Files used by the switcher (all live in the root folder):
- `volumetric_smoke.mp4` — looping grey preview (the default).
- `volumetric_smoke.jpg` — social/Open Graph preview image.
- `smoke_blue.jpg`, `smoke_green.jpg`, `smoke_pink.jpg` — colour preset stills.
- `logo.png` *(optional)* — header logo; falls back to the **SquikMouse** text if missing.

### Adding or changing presets
Each swatch is a `<button class="swatch">` inside `.variant-switcher` in `index.html`:
- `data-type="image"` + `data-src="smoke_xxx.jpg"` shows a still.
- `data-type="video"` + `data-src="...mp4"` plays the looping video.
- `style="--swatch:#hexcolour"` sets the swatch dot colour.

To add the **red** variant, extract a frame from the red smoke source video (e.g. with ffmpeg), save it as `smoke_red.jpg` in the root, and add one more `<button>` to the switcher.

> **Note:** the raw source recordings (the full-length videos and extra colour variants) are kept locally and excluded from this repository via `.gitignore`, since the published site only needs the files listed above.

---

## Free Hosting Guide

You can host this website completely for free in minutes. Below are the three best options:

### Option A: GitHub Pages (Recommended for developers)
GitHub Pages hosts static websites directly from your repository. Whenever you update your code on GitHub, your website updates automatically.

1. **Create a repository**: Create a new public repository on GitHub (e.g., `portfolio` or `squikmouse-assets`).
2. **Upload these files**: Push or drag-and-drop the contents of this directory (`index.html`, `style.css`, and your asset images) to the repository.
3. **Enable GitHub Pages**:
   - Go to your repository's page on GitHub.
   - Click on the **Settings** tab.
   - Click on **Pages** in the left sidebar (under "Code and automation").
   - Under "Build and deployment", set the Source to **Deploy from a branch**.
   - Under "Branch", select your primary branch (usually `main`) and the `/ (root)` folder.
   - Click **Save**.
4. **Access your site**: Within a couple of minutes, GitHub will give you a URL like `https://<your-username>.github.io/<your-repository-name>`.

---

### Option B: Netlify (Fastest drag-and-drop, no code/Git needed)
Netlify allows you to publish a website by simply dropping the folder onto their dashboard.

1. Go to [app.netlify.com](https://app.netlify.com) and sign up for a free account.
2. Log in and navigate to the **Sites** tab.
3. Scroll down to the bottom where you see the **"Drag and drop your site folder here"** box.
4. Drag and drop this entire `website/` folder directly into the browser window.
5. In seconds, your site will be live! Netlify will generate a random URL (e.g., `https://creative-biscuit-12345.netlify.app`), which you can rename for free in the Site Settings.

---

### Option C: Vercel (Another ultra-fast option)
Vercel is similar to Netlify and is popular for its speed and sleek interface.

1. Go to [vercel.com](https://vercel.com) and sign up for a free account.
2. Go to the dashboard and click **Add New** -> **Project**.
3. You can connect it to your GitHub repository for automatic updates, or scroll down and use the **"Vercel CLI or Drag-and-drop"** upload tool.
4. Drag this `website/` folder onto the page.
5. Vercel will build and deploy the site, providing you with a free subdomain URL (e.g., `https://your-project.vercel.app`).
