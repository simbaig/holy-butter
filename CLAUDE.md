# Holy Butter website

One-page website for **Holy Butter**, a home bakery in Mira Road, Mumbai, that sells eggless cookie tins.
Built with Claude over 11–12 Dec 2026. The full conversation is in `context/` (see "Context files" below).
Read this file and `site/DESIGN.md` before changing anything.

## Folder map
- `site/index.html`: the whole site. One file with inline CSS and JS, no build step.
- `site/DESIGN.md`: design decisions (colours, type, page order, spacing rules, screen sizes). Keep it
  up to date when the design changes.
- `site/assets/`
  - `v/`: video clips cut from the brand's own videos (`.mp4`), each with a poster frame (`.jpg`).
    `bn-*.mp4/.jpg` and `oven-batch.*` are currently unused (kept in case an old banner comes back).
  - `hb/`: the 12 photos the user supplied. `ig/`: Instagram post images and the profile logo.
  - `brand/`: HB monogram in wine and blush. `gift/`: five square stills for the gift section.
  - `stock/`: the one stock photo (Unsplash, credited in an HTML comment next to it).
- `raw/`: the original videos the user supplied (`v01.mp4` to `v25.mp4`; v24 = Christmas cookies reel, v25 = Dubai Kunafa tin reel, both added 14 Dec). Clips in `site/assets/v` come from these.
- `context/`: the chat history and earlier versions of the page (see below).
- `.claude/launch.json`: preview server config named `holy-butter`.
- `ffpaths.txt`: ffmpeg paths from the first PC. **Stale on any other machine**; ignore or update it.
  On the second PC (user Wasim) `python` is the Store stub, so `.claude/launch.json` uses the full Python 3.14 path,
  and ffmpeg was fetched via npm `ffmpeg-static` into the session scratchpad (not installed system-wide).

## Run it
- Preview: `python -m http.server 5180 --directory site`, then open http://localhost:5180
  (or start the `holy-butter` config in `.claude/launch.json`). Needs Python 3.
- Video work needs ffmpeg (for example `winget install Gyan.FFmpeg`). Clip settings used so far:
  H.264 (libx264), CRF 27–28, 540px wide, no audio, `-movflags +faststart`, plus a poster `.jpg`.
- Videos are lazy-loaded (`data-src`) and only play while on screen.

## Business facts (verified, already on the site)
- Instagram: @holy_butter. WhatsApp/phone: 99872 55728 (links use `https://wa.me/919987255728`).
- Instagram bio: "Purely Delicious · Premium Cookies baked fresh on demand · 100% Eggless. Made with finest chocolate & butter."
- Key promise on the site: two hours' notice; bigger orders, a day or two. Everything is eggless.
- Pop-up: Synora Events' Winter Lifestyle Exhibition, Shivar Garden, Mira Road, 5–6 Dec 2026.

## How the user likes to work
- Does **not** want the site to look AI-made. Real footage and the brand's own words first.
- Picked the **"Bold & playful"** direction after throwing out an earlier version completely.
- Tried an "ingredient equation" redesign of the recipe section, disliked it, and had it **reverted**.
  Keep the tilted recipe strips ("When life gives you butter… you make Ferrero Rocher cookies").
- Asked for one stock photo for the mid-page banner (instead of a 5-clip video banner).
- Wants honest reviews with ranked fixes, and checks at every screen size (320px phone to 2560px monitor).
- Prefers quick turns: they once asked why a step was taking so long. Don't do slow research the
  task doesn't need. Show results; keep explanations short.
- Usually sends a screenshot of the part to change. Make the fix, then verify it in the browser.

## Rules
- Never invent reviews, ratings, stats, prices, hours, delivery areas or claims. Owner content only.
- Don't publish or deploy the site publicly unless the user decides to. It represents a real business.
- Instagram: no logging in, scraping or private APIs. Use media the user supplies.
- Keep the stock photo credit comment. The "The office" gift photo shows KK Transport's name on the
  lids, so get their permission before launch or swap the photo.

## What changed, in order
1. v1 and v2 (archived in `context/previous-versions/`), then a full redo as v3 "Bold & playful".
2. Added: quick loader animation, a "why choose us" section, a gift-tins section ("A tin for every
   occasion"), the stock "Fresh out of the oven" banner, a floating WhatsApp button, and a redesigned
   Instagram grid with a pop-up "ticket". Fixed colour fringing on giant text (Windows Chrome).
3. Responsive pass at 320–2560px: menu titles, footer wordmark, Cloud Cake on tablets, tap targets,
   1840px content column on very wide screens, footer room for the WhatsApp button.
4. Section spacing reduced about a third (one `--sec` variable).
5. Review, then: the "Why" section was merged into the 2 Hours section, Gifts moved to cream, the
   Gifts/Instagram/Order headlines made smaller, and two stickers removed.
6. Recipe section moved below the menu. Scrolling band lines are now: It's giving cookie supremacy ·
   Baked fresh on demand · Life's too short. Eat your cookie daily · 100% eggless · Purely delicious.
   ("Selling cookies won't solve your problems" was removed because the punchline was cut off.)
7. Double gaps removed where cream sections meet. 2 Hours row gap and the footer wordmark gap tightened.
8. (14 Dec, second PC) Two new menu tiles from new Instagram posts, using videos the user sent: Dubai Kunafa tin
   (pistachio tile, after Nutella) and Christmas butter cookies (pine tile, last). Menu is now 12 tiles = 3 full rows.
   A fifth gift card, "Christmas" (still `gift/christmas.jpg` from v24), sits between Diwali and The office: 5 across on
   desktop, full-width 2:1 card on tablet/phone. Gift labels shrunk to clamp(22px,2.2vw,38px) so "Just because" fits at 990px.
   Instagram tags both reels "AI content"; the user was told to check with the owner.

## Still to do
Needs the owner:
- Prices (or "starting at"), marked "inclusive of all taxes".
- Order hours and closed days, delivery areas and charges (the "Good to know" box).
- FSSAI licence number in the footer.
- Two or three real customer reviews, with permission.
- Permission from KK Transport, or a different office photo.
- An own photo to replace the stock banner.
Technical, before launch:
- Hosting: live on Vercel at https://holy-butter.vercel.app (from the private GitHub repo simbaig/holy-butter,
  pushes to main redeploy). `vercel.json` serves `site/`; `.vercelignore` keeps DESIGN.md out. Still needs a domain.
  Link previews: `og:image` is `assets/brand/og.jpg` (1200x630: monogram + classic tin), with absolute URLs,
  `og:url` and canonical all pointing at holy-butter.vercel.app. Change those to the domain when there is one.
- Optionally delete the unused clips (`bn-*`, `oven-batch`) to slim the upload.

## Gotchas
- Giant headlines need `will-change:transform` or Chrome on Windows shows an orange fringe above ~256px.
- The recipe strips animate in via `.recipe.ready` + `.in` (an IntersectionObserver adds `.in`).
  When measuring layout, add `.in` first or you'll measure the mid-animation state.
- The scrolling band loops by moving half its track. Each copy of the text must be wider than the
  widest screen (it's ~3100px now; the animation is 42s for ~75px/s). If lines are removed, check 2560px.
- Spacing: `--sec` for section padding and `--pad` for the sides (capped to a 1840px column). When two
  neighbouring sections share a background, the lower one gets no top padding.

## Context files
- `context/chat-history.md`: readable copy of the whole conversation (the user's messages and
  Claude's replies). Search it when you need the reasons behind a decision.
- `context/full-chat-export.zip`: the complete raw session export (transcript, helper-agent work,
  every screenshot). It's large and holds the user's session data; it's private, so don't share it.
- `context/previous-versions/`: earlier versions of `index.html` (v1, v2, and the page just before the
  "Why" merge). They reference `assets/...`, so copy one into `site/` to view it.
