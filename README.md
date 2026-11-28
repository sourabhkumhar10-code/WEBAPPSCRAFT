# WEBAPPSCRAFT — Website v5

Eco-kinetic, Apple-inspired responsive one-page website. **No build step, no dependencies, no frameworks** — just one HTML file plus a small showreel video. Deep forest green, cream and mint replace the old light surface, with powder blue, lavender and peach kept as accents.

**Repository:** https://github.com/sourabhkumhar10-code/WEBAPPSCRAFT  
**Live demo:** https://webcraft-apple.surge.sh/

## Open in VS Code

1. Unzip the folder, then in VS Code: **File → Open Folder…** and select `WEBAPPSCRAFT_v5_Final`.
2. Open a terminal in VS Code (**Ctrl + `**) and run:

   ```bash
   npm start
   ```

3. Visit **http://localhost:5173**

That's it. `npm start` runs the included `server.js` using Node.js only (Node 18+). Press `Ctrl + C` to stop.

### Other ways

- **Right-click `index.html` → Open with Live Preview** (VS Code will suggest the *Live Preview* extension via `.vscode/extensions.json`).
- Double-click `index.html` to open it directly in a browser.
- On Windows, double-click `start.bat` to launch the local server without typing a command.

## Project structure

```
WEBAPPSCRAFT_v5_Final/
├─ index.html          ← entire site: markup + CSS + JavaScript inline
├─ assets/
│  ├─ showreel.mp4     ← 8-second looping showreel (H.264, 1280×720)
│  └─ showreel-poster.jpg
├─ server.js           ← zero-dependency static server (npm start)
├─ package.json
├─ start.bat           ← Windows double-click launcher
├─ .vscode/            ← recommended extension + workspace settings
└─ README.md
```

## What's inside the page

- Sections: Hero, Services, Process, Portfolio, **Projects**, About, Testimonials, Contact
- Animated female designer illustration in the hero (gentle hair sway, blink, wave and screen glow) plus a coordinated entrance
- 8-second H.264 showreel in the new green kinetic-typography style, with play/pause control, muted autoplay and off-screen pausing
- Filterable project library: Websites, UI/UX, Mobile apps, E-commerce, Backend & API, Maintenance & Growth — click any card for a detail sheet
- Six curated open-source projects (shadcn/ui, Cal.com, Bluesky, Medusa, Supabase, Grafana), each with a real project image, full working link, author credit, and repo + live-demo links
- Original custom ring-and-dot cursor on precise pointers (native cursor stays on touch and with reduced motion)
- Deep green / cream / mint eco-kinetic system: orbiting rings, staggered typography, calm scroll reveals and responsive chapter alternation; powder blue, lavender and peach survive as accents
- Responsive at mobile, tablet and desktop; reduced-motion and reduced-transparency support

## Quick edits

| Want to change | Look for |
| --- | --- |
| Colors / type tokens | `ECO KINETIC LAYER` near the bottom of the `<style>` block in `index.html` |
| Filter categories + project cards | `id="pjGrid"` in `index.html` |
| Hero copy | `<section id="hero">` |
| Showreel text / video | `class="showreel"` and `assets/showreel.mp4` |
| Contact form behavior | the `<script>` blocks at the end of `index.html` |

## Live site

- https://webcraft-apple.surge.sh/
- https://webcraft-full-site.surge.sh/

No npm install needed — `node_modules` is not part of this project.
