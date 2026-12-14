# Holy Butter: design decisions (v3, "bold & playful")

## Idea
Loud and funny, like the brand's reels. Huge condensed type, flat colour blocks,
real phone footage dropped straight into the headlines, and the brand's own jokes.
Ordering is the spine of the page: tap Add anywhere, finish on WhatsApp.

## Colour (each has a job)
- Wine `#5E1622`: brand ground (hero, order, top bar). From the lid sticker.
- Blush `#F2C6BA`: type on wine. From the HB monogram.
- Butter `#FFD35C`: the main call to action and the joke band.
- Red `#D21F3C`: the 2-hour promise.
- Chocolate `#3A2016`: text, footer.
- One flat colour per flavour on the menu tiles (caramel, pink, hazel, sky for the cloud cake, pistachio `#C9D896`
  for Dubai Kunafa, pine `#1F4D36` for Christmas cookies).
- Green `#1E8E3E`: only for the India veg-style eggless mark. (The pistachio and pine tiles are flavour colours, not this green.)

## Type
- Big Shoulders Display 900: headlines, uppercase, condensed.
- Shrikhand: playful asides and the joke band (an Indian-designed display face).
- Familjen Grotesk: body and UI.
- Tiro Devanagari Hindi: मीरा रोड in the footer.

## Rules
- Real footage and the brand's own words. No AI images, invented stats or reviews; the banner is the
  one stock photo, credited.
- The 2-hour notice is the headline differentiator (local home bakers ask a day or more).
- Green-dot eggless mark in the hero, menu and footer.
- Cloud Cookie Cake gets its own section.
- Motion: hover wobble on tiles and buttons, the joke band, videos play only on screen.
  All of it stops under prefers-reduced-motion.

## Page order
Loader → hero → joke band → menu → recipe strips (the Ferrero joke, right after the menu) → Cloud Cookie Cake →
two hours (with the "why us" points) → "Fresh out of the oven" banner → A tin for every occasion → Instagram → order → footer.

- Loader: butter-yellow panel, HB monogram with a ring of text, then it slides up with a drip edge.
  About 1.5 s, every page load; under reduced motion it just fades.
- Two hours doubles as "Why Holy Butter?": a Shrikhand kicker above the headline, and the bottom row is
  two flat cards (zero eggs, gift tins) around two clips. The old separate Why section repeated
  the 2-hour and baked-to-order points, so it was merged in.
- Banner: one full-width stock photo ("Brown Butter Chocolate Chip Cookies with Sea Salt" by Scotty Turner,
  Unsplash License, credited in an HTML comment) with the red "Fresh out of the oven." label.
- Instagram: a grid with a wine "On the gram" follow tile and eight posts (six on phones), plus a
  notched yellow ticket for the Synora pop-up.
- Floating WhatsApp button bottom-right; the "Your order" pill sits to its left.
- Giant type (hero, 2 hours, Cloud Cake, footer wordmark) gets will-change:transform: Chrome on Windows
  otherwise draws glyphs above ~256px with an orange fringe.
- Gifts: five square stills cut from the brand's videos (birthday, Diwali, Christmas, office, just because), on cream.
  Five across on desktop; at 980px and below it's two columns and Christmas becomes a full-width 2:1 card in the middle.
- Keep it calm: loud colour sections are separated by cream ones; only the hero, Cloud Cake and 2 Hours get
  the giant headlines (Gifts, Instagram and Order are smaller); tilted stickers are limited to the hero
  badge, the recipe's "see? Ferrero." and the gift labels.

## Screen sizes (checked 320 to 2560px wide, plus a phone held sideways)
- Section spacing is one value, --sec: clamp(48px,8vh,96px), used above and below every section
  Change it there, not per section. When two neighbours share a background (menu → recipe,
  gifts → Instagram), the lower one has no top padding, so the gap isn't doubled.
- Breakpoints: 980px (tablet) and 700px (phone). Above ~2000px the side padding grows so content
  stays in a 1840px column; colour bands still run full width.
- Cloud Cake on tablets: the cake sits centred, with the text and the button side by side under it.
- Menu titles on phones scale with the screen (max 30px), so "Strawberry jam" fits a 320px phone.
- Links and buttons have a tap area at least ~40px tall; extra padding is cancelled with negative
  margins, so the layout doesn't move.
- The footer has extra room at the bottom on phones so the WhatsApp button doesn't cover the last line.

## To add before launch
- Prices on the tiles, marked "inclusive of all taxes".
- Order hours and closed days, delivery areas and charges ("Good to know" box).
- FSSAI licence number in the footer.
- Permission from KK Transport, whose name is on the lids in the "The office" photo, or swap that photo.
