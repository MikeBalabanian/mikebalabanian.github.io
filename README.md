# Mike Balabanian · CAD Jewelry Design — website

A one-page site for Mike Balabanian, who designs fine jewelry in 3D with **Matrix Gemvision** and prints **cast-ready resin masters** for ateliers and jewelry workshops. It is hosted on GitHub Pages straight from this repository: every change saved to the `main` branch goes live within a minute or two.

Contact on the site: WhatsApp **+961 71 335 530** · **mikecadesign@gmail.com**

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole page: text, styles and scripts in one file |
| `fonts/` | Playfair Display (titles) and EB Garamond (body), served locally |
| `media/mb-monogram-gold.svg` | M ◆ B monogram (intro, nav, tab icon) |
| `media/mb-maison-horizontal-ivory.svg` | Full horizontal logo (footer) |
| `models/moe-ring.json` | The 3D ring in the hero (a compressed GLB stored as base64 in JSON) |
| `media/s1-brief.mp4` … `media/s7-gold.mp4` | The 7 process clips (720×900, 5 s each) with matching `.jpg` posters |
| `media/reel-drawn.mp4`, `media/reel-commission.mp4` | The two films in "Work" (540×960, 9:16) with `poster-*.jpg` posters |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Page sections (in order inside `index.html`)

1. **Intro + nav**: monogram reveal, links to Process, Work, Services, Questions, "Start a commission" button.
2. **Hero** (`#top`): headline, intro, and a live 3D ring loaded from `models/moe-ring.json` with three.js. A draggable split line shows the **3D file** (clay with CAD edges) on the left and **polished 18k gold with diamonds** on the right. The camera orbits (drag), zooms (wheel, pinch, + / − / 1:1 buttons), the ring spins on its own axis, and metal buttons switch yellow, white and rose gold.
3. **Marquee**: scrolling phrases, set in the `words` array in the script.
4. **Process** (`#process`): 7 steps (the `STEPS` array in the script: file name, title, who, text). A pinned viewer on the left plays the clip of the step that is scrolled to, hovered or tapped.
5. **Work** (`#work`): the two films, "Drawn first" (heart collar) and "The commission" (earring).
6. **Services** (`#services`): two services, **3D design** and **3D printing**.
7. **Start a commission** (`#commission`): a form that builds a brief live and sends it by WhatsApp or email (no server needed).
8. **Questions** (`#faq`) and the **footer**.

## Brand rules

- Colours: espresso `#2A211C` / `#1E1814`, ivory `#F6F1E8`, antique gold `#A8844C` / `#C9A66B`, sand `#E8DDCB`, resin mint `#7CC8B0` (only for the resin/3D-file look).
- Type: Playfair Display for headings, EB Garamond for body, Lato for small labels and buttons.
- Tone: quiet, formal, fine-jewelry maison. Few words, no exclamation marks, no emoji.
- The software is always written **Matrix Gemvision**.

## Common edits

- **Change text**: edit `index.html`, find the words (Ctrl+F) and change only the text between tags.
- **Replace a video or image**: upload the new file into `media/` with the **exact same file name**. Keep clips the same size: process clips 720×900, Work films 540×960, H.264 MP4.
- **Replace the 3D ring in the hero**: export the new piece as a meshopt-compressed GLB, with stone parts named with "Gem"/"Diamond" and setting parts with "Head", save it as `{"glb":"<base64>"}` in `models/moe-ring.json`, and keep the same file name.
- **Contact details** appear in the commission section (WhatsApp link `wa.me/96171335530`, email) and in the footer.
- **Undo**: every change is in the repository history, so any file can be restored from there.

## Domain

The custom domain is set under **Settings → Pages → Custom domain**, with the DNS at GoDaddy: four A records for `@` pointing to GitHub Pages (185.199.108.153, .109.153, .110.153, .111.153) and a CNAME `www` pointing to `[username].github.io`. Keep **Enforce HTTPS** on.
