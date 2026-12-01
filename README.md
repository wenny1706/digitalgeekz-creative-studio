# Digital Geekz + DG Creative Studio

Official website for **Digital Geekz** (AI Business Consultancy & Training) upgraded with the dedicated **DG Creative Studio** service page (`#/creative-studio`) and an in-browser playable HTML5 video showcase.

## What's New
- **Dedicated Creative Studio Page (`#/creative-studio`)**: Accessible from the top navigation (`CREATIVE STUDIO [NEW]`), the Hero section launch pill, and the 6th Service Card in the Services section.
- **Playable In-Browser Video Showcase**: Plays `assets/videos/molle-video-ads.mp4` (MOLLÉ Body Butter) and `assets/videos/kopi-aruna-video-ads.mp4` (Kopi Aruna) in universal H.264 / AAC web MP4 format directly inline and in Theater Mode modal.
- **Interactive Sales Kit**: Rate card tabs (AI UGC, Video Ads, Short Movie, Monthly Retainer), 15% UMKM promo toggle, 6 add-ons, and live WhatsApp brief builder.

## How to Add 2–3 More Video Samples
1. Place your `.mp4` files (H.264 video + AAC audio recommended) inside `assets/videos/`.
2. Open `index.html` and find the `PORTFOLIO` array.
3. Update `videoSrc: null` on an existing slot (or add a new object) to point to `'assets/videos/your-sample.mp4'`. The playlist counter and playable video cards update automatically.

## Deploy on GitHub Pages
1. Push this repository to GitHub (e.g., `digitalgeekz-creative-studio`).
2. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/ (root)`)**.
3. Your site will be live at `https://<your-username>.github.io/digitalgeekz-creative-studio/`.
