# Areej Handmade 2 — Project State

Repo: MHD241/AreejHandmade2 (static site). Last updated: 2026-10-23.
Everything below is local only. **Nothing is pushed to GitHub yet.** Push only after the user approves the preview.
Preview: https://claude.ai/artifact/5xeHSadRdFuzHrmQhjvQte (version 3 = full redesign)

## Done
- Phase 1, photos: all 17 local photos and 11 Unsplash links were swapped for placeholders.
  - Originals are in `areej-original-photos.zip` (sent in chat) and in git commit `f568720`.
  - The restore map is in `PHOTO_BACKUP.md`.
  - Placeholders were later recoloured to the new palette (pink mist with a gold ring).
- Phase 2, round 1 comments: hero fills the screen, images fill their frames, collection bar behaviour. This was superseded by phase 3.
- Phase 3, full redesign, "Mulberry & Gold Thread" palette. The user asked for a calm, premium, handmade feel that keeps the cool features.
  - `assets/areej-site.css` (new) replaces index.html's inline styles and `areej-archive.css`.
  - `assets/product-page.css` (new) replaces the identical inline styles in all 39 `products/*.html`.
  - `story.html` and `studio.html` have their inline styles rewritten and no longer link `areej-archive.css`.
  - Fonts: Cormorant Garamond for display, DM Sans for body, on all pages.
  - index.html markup:
    - Removed the collection chip bar, as the comment asked ("delete this fully").
    - Removed the hero photo cards, as the comment asked ("remove this").
    - Collection hero colours updated in the JS data.
    - The scroll script now only measures the nav height for the sticky subnav.
  - Studio canvas-mood swatches were recoloured to the palette. Customer thread-colour options were left unchanged.
  - Calmer motion: removed pulsing glows, floating cards, spinning stars and the colour-shifting banner. Kept dropdowns, gentle hover lifts, filters, a slowed marquee, the story scroll animation, the studio, the modal and the basket.

- Phase 4, round 2 (preview version 4). The user found phase 3 too plain and asked for it busier and darker.
  - A "Night Garden" layer was appended to the end of `assets/areej-site.css` and `assets/product-page.css`. Studio dark-chrome rules were added to `studio.html`.
  - Dark grounds: night `#1a0912`, night-2 `#24101b`, night-3 `#2f1424`, plum `#4a1230`, with a faint weave texture and gold-edged cards.
  - Busier details:
    - Gold running-stitch marquees: saffron after the hero and plum before the closing.
    - Hero: turning gold rings, twinkling sparkles, a stats strip and a gold sheen on "personal."
    - Sections rise in on scroll, products glow gold on hover, and the stories and gallery are staggered.
    - The studio panel has a shimmering border.
  - Placeholders were recoloured dark, with a gold ring on plum.
  - The stats strip now reads "2023 First stitch · Handmade in Scotland · UK delivery". "40+ Designs" was removed at the user's request.

- Phase 5: light and dark modes (preview version 5).
  - **Mode switching:** a head script in index, product pages and studio sets `<html data-theme>`. It follows the device setting until the visitor uses the sun/moon toggle (in `.nav-actions`, `.header-actions` and the studio nav). The choice is saved in localStorage as `areej-theme`.
  - **Dark mode** is the Night Garden version. Its rules are scoped with `:root[data-theme="dark"]`.
  - **Light mode** is balanced:
    - Linen backgrounds.
    - Dark blocks: hero, Hoops and Palestinian features, studio, personalised-orders promo, gallery band, closing, footer, product builder header and checkout, "related" band.
    - Rules are scoped with `:root:not([data-theme="dark"])`, so it is also the default when there is no script.
  - Shared busy features work in both modes: marquees, rings, sparkles, reveal, hover glows.
  - The story page stays dark in both modes (a cinematic scroll page).
  - Backups of the pre-modes CSS and studio are in the session scratchpad only.

- Phase 6: maroon lifted one notch (preview version 6). The user asked for "a tiny bit less / lighter".
  - Mulberry `#6e1f45` → `#7a2b52`
  - Damson `#3f0f29` → `#4a1a35`
  - Plum `#4a1230` → `#56223f`
  - Night `#1a0912` → `#1c1016`, night-2 `#24101b` → `#271a21`, night-3 `#2f1424` → `#33222c`
  - The matching gradient and rgba values were updated too, and the placeholders were regenerated.
  - The palette values listed below are the pre-phase-6 originals.

- Phase 7: real photos (preview version 8).
  - **Source:** only Drive folder "Areej handmade website images" (`1Z_j0XxIHwibGo5C4sEB0Fv_ISZZsTENF`), as the user asked. 27 files were in it. The duplicate "Copy of Floral Areej Handmade Logo" was skipped.
  - **Conversion:** 25 photos were converted to web JPEGs (max 1400px, quality 82) in `assets/photos/`. The originals stay in Drive. The 3 logos were downloaded but are not used yet.
  - **Product main photos (16):**
    - h1 zainab-floral-name, h2 mini-name-hoops, h3 rose-floral-name, h4 muhammad-calligraphy-wreath
    - h5 wedding-names-date, h6 ryan-pearl-baby, h7 muhammad-baby-keepsake, h9 dua-calligraphy
    - h10 quran-verse-calligraphy, h13 palestine-map, h15 wedding-calendar, h17 keep-growing
    - h20 hiba-floral-wreath, h23 talin-wildflower, k2 arabic-name-keychains, k3 fatimah-keychain
  - **Product pages:** on those 16 pages, the placeholder thumbnails and the "use arrow keys" note were removed, because each has one photo for now.
  - **Rest of the site:**
    - Hero background: areej-craft-studio.
    - Feature blocks: marwa-heart, palestine-map, arabic-name-keychains, wedding-calendar.
    - Story cards: zainab, strawberry, talin, ryan.
    - Gallery (10): alhamdulillah, bismillah, astaghfirullah, dhikr-trio, usama, anes, strawberry, marwa, quran-verse, hiba. Captions were rewritten to match.
    - The story page finale uses 5 of the photos.
  - The "Latest" rail now features products that have photos: h1, k2, h5, h13, h4, k3, h6, h10.
  - **Fits to check with the user:** h7 "Nursery Rainbow Hoop" uses the Muhammad balloon keepsake, and k3 "Mini Charm Pair" uses a single Fatimah keychain.
  - **Products still on placeholders (23):** h8, h11, h12, h14, h16, h18, h19, h21, h22, h24, k1, k4, k5, p1–p5, g1–g5.

- Phase 8: logo, hero and comment fixes (preview version 9).
  - **Real logo:** source is "Floral Areej Handmade Logo.png" from Drive. It replaces the "AH" circle in every header and footer (index, all 39 product pages, studio).
    - `assets/brand/logo-light-text*.png` keeps the original white lettering, for dark mode and footers.
    - `logo-dark-text*.png` has the lettering recoloured to ink, for light mode. The flower is unchanged.
    - CSS swaps `.logo-on-light` and `.logo-on-dark` by theme.
  - **Hero:** the user's name-hoop arrangement photo is `assets/photos/hero-name-hoops.jpg` (1916×821), positioned with the hoops on the right and the copy on the left.
  - **Hero text** (comment "put Areej handmade instead"): the h1 now reads "Areej Handmade." and the small label reads "Beauty, made personal".
  - **Studio preview** (comment "make this more beautiful"): replaced with a hand-built SVG.
    - Wooden hoop with brass screw, linen weave, a lush wreath of leaves, roses, daisies and buds, and "Areej" in italic serif.
    - Animated: a thread that sews itself, floating chips ("Add text", "Florals", a colour palette), and a cursor dragging a bloom.
  - **Palestinian block** (the user clarified the comment): the label now reads "Carry the story" and the big heading reads "Palestinian collection."
  - The earlier comments "delete this fully" (collection bar) and "remove this" (hero card) were already done. Their threads stay open because they were not sent to Claude.

- Phase 9: hero swap and round-4 comments (preview version 10).
  - **Hero:** `assets/photos/hero-name-hoops.jpg` replaced with the user's new image (هدية, الرحمن, رزق, ريما; 1672×941).
  - **"Make this pink gradient with yellow":** "Handmade." uses a pink → saffron gradient with a slow sheen.
  - **"Make the logo way bigger":** the header logo went from 64px to 124px (88px on mobile), with headers 128px tall. The footer logo is 160px and the studio logo 100px.
  - **"I can't see this icon" (WhatsApp, basket):**
    - The cause is the Font Awesome stylesheet, which the artifact viewer blocks.
    - On the real site, the WhatsApp, basket and menu header icons are now inline SVGs.
    - The preview copies only load Font Awesome's JS build from cdnjs instead of its CSS, so all icons show there.
    - The real site still uses the Font Awesome CSS for the other icons.

- Phase 10: placeholder products removed (2026-10-21; merged to `main` via PR #2 on 2026-10-21, merge commit `ffaf310`).
  - **Deleted 22 products** that only had placeholders: h8, h11, h12, h14, h16, h18, h19, h21, h22, h24, k1, k4, k5, p1, p3, p4, p5, g1–g5.
    - Removed from the data in index.html, their pages in `products/`, the nav dropdown links on every page, and the related cards.
  - **17 products remain:** 14 hoops, keyrings k2 and k3, and Palestinian p2. p2 now uses its restored real photo, `assets/products/palestinian-accessory-bundle.png`.
  - **Gifts collection:** the user chose to keep it as "coming soon". `renderProducts()` shows a coming-soon panel when a collection is empty, with "Ask for a custom gift" (WhatsApp) and "Shop hoops". The nav dropdown item reads "Gift sets coming soon".
  - **Counts and data:** the hoop count changed from 24 to 14. Product pages' PRODUCT data (img/images) now points at real photos.
  - `assets/placeholders/` was deleted because nothing uses it any more.
  - **Bug fixed:** the hoop filter buttons were showing on every collection. They now show on Hoops only.

  - Home Gifts block is now clearly "coming soon" (preview version 12):
    - A saffron "Coming soon" pill with a pulsing dot above the title.
    - The subtitle reads "Gift sets are on the way." with a note offering gift wrap or a custom gift.
    - The main button reads "Ask for a custom gift" and opens WhatsApp.
    - The photo is dimmed, with a large tilted "Coming soon" stitched ribbon across it.

  - The Gifts block on the home page now uses a drawn gift illustration, `assets/photos/gifts-coming-soon.svg`, instead of the wedding photo.
    - It is an SVG of a wrapped box with a gold bow, a "For you" tag, a small hoop and flowers.
    - A real stock photo couldn't be downloaded because the workspace blocks image sites. The user can attach one to swap in.
    - The "Coming soon" ribbon moved to the top-left corner so the gift stays visible.

- Phase 11: price ladder for every product (2026-10-23; merged to `main` via PR #3 on 2026-10-23, with phase 12).
  - **Research:** UK hand-stitched floral/name hoops at 5 to 8" cost £25 to £100 (average about £50). Details and sources are in `Areej-Handmade-Pricing.xlsx` (sent in chat).
  - **Per-size prices:** every product now has `prices:[...]` in the same order as `sizes` (index.html data and each product page's PRODUCT data). The size pills, size dropdown, add button, basket and related cards all use the chosen size's price.
  - **New prices (small to large):** h1 48/62/80, h2 24/30/38, h3 95/120, h4 65/85/110, h5 68/88/108, h6 64/82, h7 40/54/72, h9 88/112, h10 92/118, h13 95/120, h15 72/92/115, h17 38/52, h20 92/118, h23 28/38/52, k2 13/18, k3 24, p2 30/45.
  - **Design Studio:** base hoop is £44 / £60 / £78 (was £18 / £23 / £28); default Classic £60.
  - **Estimates to confirm with the owner:** hours and materials per size, and the contents of the Palestinian bundle.
  - **Side effects:** free UK delivery still starts at £60, so most hoops now qualify. Baskets saved in browsers before the change keep old prices.

- Phase 12: owner's comments on preview version 14 (2026-10-23; merged to `main` via PR #3).
  - **Events:** the nav "Events" link now goes to a new "Find Areej in person." section. It is data-driven: add dates to the `EVENTS` array in index.html (example in the comment above it). Past dates hide by themselves. With no dates it shows a "Dates coming soon" panel with a WhatsApp button.
  - **Products merged (14 products now, 11 hoops):** Wildflower Initial (h23) is now a photo on Family Name Wreath (h20). Dua for the Home (h9) is now a photo on Quran & Dua Hoop (h10, the old Quran Verse Keepsake). Statement Floral Name (h3) is now a photo on Mini Memory (h2), because the owner said it is one of the small hoops. Product pages h3, h9 and h23 were deleted.
  - **Teacher hoop (h17)** is now the Custom Quote Hoop (filter "Occasions" became "Quotes").
  - **Name tag (k2):** one size, £16.
  - **Spacing fix:** icons above "Hand-finished / Your colours / Personally confirmed" were squished in the preview (the viewer swaps icons for inline SVGs). CSS now covers both.
  - **Fixed:** stale "View all 24 hoops" link in the hoop menu now says 11.
  - **Not acted on:** a resolved thread said a hoop "is part of the newborn birth hoop". I did not merge anything for it (see open questions).
  - **Open question:** is the Nursery Rainbow Hoop (h7, Muhammad balloon keepsake photo) part of the New Baby Birth Hoop (h6)?

- Phase 13: NUVOTAP sponsorship (2026-10-23, branch `nuvotap-sponsor`, merged into `main` via PR #4).
  - **Where it shows:** a "Sponsored by [nuvotap]" chip first in the top strip of the home page and all 14 product pages; a "Sponsored by" chip in every footer; a navy "Proudly sponsored by NUVOTAP" band above the home footer; and a new page, `sponsored.html`.
  - **Sponsored page:** hero, what NUVOTAP does, how it works (3 steps), the cards and prices, the 30-day guarantee, a "why we are proud" note, and a call to action. Facts come from nuvotap.com on 2026-10-23. **No prices are shown** (owner's request); the page points to nuvotap.com or hello@nuvotap.com instead.
  - **Style (2026-10-23, per owner):** the sponsored page mixes NUVOTAP and Areej. NUVOTAP side: navy `#080d20` sections, italic emphasis words, 01/02/03 steps, "One Tap. More Connection.". Areej side: an embroidery hoop holding the logo, gold running stitches and dashed gold borders, saffron stitch marquee, the pink-to-saffron gradient, linen/night plum sections that follow light/dark mode. NUVOTAP's exact CSS could not be read, so the navy and italic styling are inferred from its page markup. Send a screenshot of nuvotap.com to match it more closely.
  - **Files:** `sponsored.html`, `assets/sponsor.css` (shared by the home page, product pages and the sponsored page).
  - **Logo:** linked directly from https://nuvotap.com/assets/nuvotap-logo.webp, with the text "nuvotap" as fallback. The workspace could not download it. To bundle a local copy, attach the logo file and swap the src.
  - **Not included:** Design Studio and story pages have no sponsor strip.
  - **Header button fix (2026-10-23):** `.round-button` in `assets/product-page.css` now uses inline-flex centring, so the Home/Collection/Basket labels sit in the middle of the pill (all product pages and the sponsored page).
- Phase 14: New hero image (2026-10-23, owner's picture). `assets/photos/hero-embroidery-scene.jpg`; hero CSS override block at the end of `assets/areej-site.css` (light image, so dark text, no dark overlay or gold orbits; stays light in dark mode). Old `hero-name-hoops.jpg` kept in the repo, unused.
- Phase 15: Discount codes (2026-10-23, branch `discount-codes`, NOT pushed). Five codes in the `COUPONS` object in `index.html` (basket): WELCOME10 (10% off), THANKYOU5 (£5 off over £30), FREESHIP (free UK delivery), HOOP15 (15% off over £60), FAMILY20 (20% off over £100). Minimum spend re-checks as the basket changes; the code is added to the WhatsApp order message. Codes are visible in the page source (static site), so they are promotional codes, not secrets.
- Phase 17: Coupons and feedback box (2026-10-24, branch `discount-codes`, NOT pushed). FREESHIP removed; four codes remain (WELCOME10, THANKYOU5, HOOP15, FAMILY20). Only one code per order: applying another replaces the first and the basket says so. New feedback box above the footer on the home page (`#feedback`): name, 1 to 5 stars, feedback text; all three required; on send it opens WhatsApp with a prefilled message (Name, Rating, Feedback) to the shop number. Nothing is stored on a server, so feedback only exists once Areej receives the WhatsApp message.
- Phase 18: Reviews (2026-10-24, branch `discount-codes`, NOT pushed). Replaced the WhatsApp feedback with real on-site reviews: a "Kind words from our customers" showcase (average stars, review cards, newest 12) above a "Leave a review" form (name, 1 to 5 stars, review text). Reviews are stored in Supabase table `reviews` (SQL in `docs/supabase-reviews.sql`), saved as `approved=false`, and only approved ones are shown (Row Level Security). Spam protection: hidden honeypot field, 1 minute cooldown per device, length limits, all text is escaped on display. **Configured 2026-10-24:** `REVIEWS_CFG` in `index.html` now holds the new Areej Supabase project URL (`https://wnfchmkddbooqnuqipsd.supabase.co`) and its publishable key (public by design). **Not yet verified against the real database**: this workspace and the artifact preview cannot reach supabase.co, so the first real test happens on the live site after the push. Check: open `<project URL>/rest/v1/reviews?select=*&apikey=<publishable key>` in a browser; it should show `[]`. No fake reviews are included. Decision: the owner chose not to share a password; Claude never needs one (SQL is run by the owner). **Change 2026-10-24 (owner's request): reviews now appear straight away** (default `approved=true`; the owner hides bad ones by unticking `approved` in Supabase or deleting the row). This needs the owner to run the 3-line SQL update in `docs/supabase-reviews.sql` once; until then new reviews are rejected with an error message on the site.
- Phase 16: Hero title and header sizing (2026-10-24, branch `discount-codes`, NOT pushed). The hero `h1` is real text in Alex Brush (closest Google Font to the logo lettering, self-hosted as `assets/fonts/alex-brush.woff`, SIL OFL licence in `assets/fonts/ALEX-BRUSH-OFL.txt`), mulberry letters with a gold outline (a gold copy of the text behind, via `data-text` and `::before`) and a 7s floating animation (off for reduced motion). The earlier picture version (`hero-title.webp`) was removed because it looked low quality. Header: logo 124px to 87px (mobile 88 to 62), nav links, language picker, icon buttons, theme toggle and Basket/Home buttons 10% bigger, on the home page, product pages and the sponsored page. Comment fixes (2026-10-24): Areej is dusty-mulberry `#9d4568`, Handmade. is the palette's dusty rose `#c4879d` (lighter), Handmade. is about 80% smaller, further left and slightly lower, and the two words float independently (`titleFloatA` 7s, `titleFloatB` 9.5s with a phase offset). Colour tweak: Areej lightened 10% to `#a75877`, Handmade. darkened 15% to `#a77385`. Gold outline halved (rim .0265em, gold layer stroke `.049em`). Final colours (owner's comments): Handmade. takes Areej's previous colour `#a75877`; Areej takes the Shop hoops button colour, mulberry `#6e1f45`. Correction: the Shop hoops button renders as `#7a2b52` (not the `--mulberry` variable), so Areej now uses `#7a2b52`; Handmade. is `#934468` (closer to Areej) and about 15% smaller. Calmer float: Areej drifts about 7px over 12s, Handmade. about 8px over 16s (smooth ease, back-and-forth, different pace and phase). Float retuned to be a bit livelier: Areej about 12px over 7s, Handmade. about 14px over 9s, still smooth ease back-and-forth. Float: both words now drift upwards together (Areej about 10px over 7s, Handmade. about 7px over 9s), so the gap between them never changes by more than about 10px. Handmade. darkened about 15% to `#7d3a59`. Float made more noticeable: Areej about 17px over 7s, Handmade. about 11px over 9s, both drifting upwards together. Float centred on the resting position (Areej +5 to -5px, Handmade. +4 to -5px) so Areej no longer rises far above its place. TRIAL (2026-10-24, last commit only, easy to revert): mixed fonts, script Areej with gold outline plus italic Cormorant serif Handmade. in the original mulberry-to-gold gradient. The owner decided not to change the Shop hoops button label. The all-script version is the commit before this one. Trial Handmade. made about 20% smaller. Trial Handmade. moved left (about .25em) and slightly up (about .12em). Trial Handmade. moved further left (now aligned with the left edge of the title block). Trial Handmade. now left-aligned with the Areej swash (about 59px from the edge on desktop, 14px on a phone). Trial Handmade. moved further left on request (about 20px from the edge on desktop, 8px on a phone). Calmer Areej: lighter letter weight (stroke .012em), softer shadow, softer champagne-gold outline `#d2ae66` (same visible thickness), and a slower 10s float with no tilt. Colour still matches the Shop hoops button. Handmade. nudged about 10px back to the right (about 30px from the edge on desktop). Handmade. nudged a further ~9px right (about 39px from the edge on desktop). Full stop removed from the hero title (now "Areej Handmade").

## Palette (approved)
- Linen neutrals: muslin `#f6f1ee`, ecru `#ece4dc`, oat `#d9cdc2`, taupe `#76655f`, ink `#2b1a22`.
- Mulberry family: mist `#f3e6ec`, rose silk `#e2bccb`, dusty rose `#c4879d`, mulberry `#6e1f45`, damson `#3f0f29`.
- Gold thread: champagne `#efe2c8`, gold `#c4a265`, antique gold `#86672f`. Use for lines and labels only.
- Heather: heather mist `#e6e1ec`, heather `#a99bb8`.
- Saffron accent: butter `#fbefc4`, saffron `#f2c14e`, mustard `#7a5600`.

## Open issues
- Unused now and kept for review: `areej-archive.css`, `assets/areej-archive.css`, `assets/product.css`. They can be deleted once the user approves.
- Icons (Font Awesome) don't show in the artifact preview because the viewer blocks that stylesheet. The real site is unaffected.
- Images are cropped to fill their frames ("cover"). When real photos return, check that no piece gets cut off.
- Some copy reads as internal ("Every piece you sent. Now part of the site.").

## Next step
- **Pushed 2026-10-21:** branch `redesign-mulberry-gold`, commit `4e7f7c3`, pull request https://github.com/MHD241/AreejHandmade2/pull/1. **Merged into `main` on 2026-10-21 (merge commit `fccaba7`).**
- Next steps: add photos for the 23 placeholder products; optionally delete the unused CSS files.
- Before committing, the original `assets/gallery` and `assets/products` photos were restored, so the repository keeps the real files. Only `palestinian-accessory-bundle.png` (product p2) is still used.

## Phase 19 — Customer accounts (optional) — 2026-10-24
- Accounts are OPTIONAL: customers can order on WhatsApp and post reviews as a guest, or log in first (basket shows "Ordering as a guest / as <name>"; review form shows "Posting as a guest / member").
- Supabase Auth over REST (email + password, forgot/reset password, email-confirmation links handled via URL hash). Session in localStorage `areejSession`.
- Members get: wishlist hearts on home product cards (guest wishlist in localStorage `areejWishlist`, merged on login), basket + wishlist synced across devices (`user_data`), order history (`orders`, logged when "Send order on WhatsApp" is pressed while logged in), member-only codes MEMBER10 and MEMBERPLUS (COUPONS entries with `member:true`).
- SQL for the owner to run once: `docs/supabase-accounts.sql` (also set Site URL = https://areejhandmade.com in Supabase Auth settings).
- Limits: member codes are checked in the browser only (like all codes); account button is on the home page only (product pages' headers unchanged; they share the same basket); tested only against a mock Supabase.
- Next: owner runs SQL, then "push it" to publish.

### Phase 19 update — separate account page (2026-10-24)
- Accounts moved out of the pop-up into **account.html** (log in / create account / forgot + reset password; account centre with stats, Wishlist, Orders, Member codes, My details). Styles: `assets/account.css` (light + dark + mobile).
- Shared logic is now `assets/account.js`, loaded by index.html and account.html. It also holds **REVIEWS_CFG (Supabase URL/key) and COUPONS (all discount codes)** — edit codes there now, not in index.html.
- Wishlist items are stored as `{id,name,img,price}` (so the account page needs no product catalogue). The person icon on the home page opens account.html; "Your account" link added to every footer. `index.html?code=MEMBER10` opens the basket with that code applied.
- Email confirmation / password-reset links go to account.html: in Supabase > Authentication > URL Configuration add `https://areejhandmade.com/account.html` to **Redirect URLs** (Site URL stays https://areejhandmade.com). Home page forwards stray login links to account.html.
- Tested against a mock Supabase only (sign-up, log-in, hearts, order log, codes, name change, log-out; light/dark/mobile).

### Merged to main — 2026-10-31
- PR #6 (discount codes, header sizing, hero title, reviews, accounts + account.html) merged and live on areejhandmade.com once GitHub Pages rebuilds.
- Open: verify on the live site (1) create account + log in, (2) submit a review, (3) heart a product and see it in the account wishlist, (4) member code MEMBER10 in the basket. Add https://areejhandmade.com/account.html to Supabase Redirect URLs.
- Open question: merge Nursery Rainbow Hoop (h7) into New Baby Birth Hoop (h6)?

### 2026-11-06
- Hero intro paragraph narrowed to 350px (owner artifact comment); merged to main.

### Phase 20 — Dome of the Rock Hoop (2026-11-07, branch add-dome-hoop)
- New product **h21 "Dome of the Rock Hoop"** (hoops collection, type heritage, badge "Heritage"): `products/h21.html` (cloned from h13), photo `assets/photos/dome-of-the-rock-hoop.jpg`, entry added after h13 in `collections.hoops` in index.html.
- Price **£65 (20 cm) / £85 (25 cm)** (lowered from £78/£98 at the owner's request: "a bit too expensive"; now matches the Arabic Calligraphy Hoop), personalisable (Arabic word/name/verse; photo shows "عائدون"). Reasoning: dearer than Arabic Calligraphy Hoop (£65/£85), cheaper than Palestine Map Floral (£95/£120) and UK made-to-order 6" hoops (~£145); well above simple hoops (£18–£30). Sizes/colour options are my assumption — owner to confirm real hoop size and colourways.
### Phase 21 — Tatreez Palestine Map (2026-11-07, branch add-palestine-map-piece)
- New product **p3 "Tatreez Palestine Map"**, £70 fixed price (owner: no size or colour choices; size picker removed too), fixed design ("As pictured", no colour picker/wording): `products/p3.html` (cloned from p2, colour picker, finish, wording and date fields removed; `updateColourSummary` guarded), photo `assets/photos/tatreez-palestine-map.jpg` (portrait 2:3).
- Listed **first** in both `collections.gifts` and `collections.palestine` in index.html (same object in both; `allProducts()` now de-duplicates by id). Product page breadcrumb = Palestinian pieces.
- Assumptions to confirm with owner: price £70, actual size in cm, "hand-stitched / tatreez-inspired / cord edge" wording.
- Open: the home-page Gifts tile still says "Coming soon – gift sets are on the way"; the product card crops the tall photo to a square (a square version of the photo would show the whole map); header "Palestinian" dropdown has no entry for the new piece yet.

### Merged to main — 2026-11-07
- PRs #8 (hero redesign), #9 (Dome of the Rock Hoop £65/£85), #10 (Tatreez Palestine Map £70) merged.
- Open: confirm hoop sizes/colours for h21, size in cm and wording for p3; Gifts "coming soon" tile on home; Palestinian nav dropdown entry for p3; square photo for the p3 card.

### Phase 22 — Palestine Map Keyring (2026-11-08, branch add-leather-keyring)
- New product **g1 "Palestine Map Keyring"**, **£9 fixed price** (no size/colour choices), in `collections.gifts` (2nd, after the Tatreez map). `products/g1.html` (cloned from p3, 2-photo gallery), photos `assets/photos/palestine-map-keyring.jpg` and `-door.jpg`.
- Price research: similar Palestine-map leather keychains ≈ €12 (Kufiya.org), $14 (Arab American Museum), $18 embroidered (Rajaeen), UK handmade leather keyring from £14 (Holly.co). Owner suggested ~£6; set £9 as a compromise — owner can lower.
- Assumption: material described as "stitched edges, gold-tone clasp, twine bow" (not claiming real leather in the copy). Owner to confirm material and size.
- **g2 "Floral Palestine Map Keyring"** added (same branch): £9 fixed price, pink with floral fabric inlay, gold-tone clasp. `products/g2.html`, photos `assets/photos/floral-map-keyring.jpg` and `floral-map-keyring-bag.jpg`; 3rd supplied photo (diamond-shaped, not a map) deliberately not used. Listed 3rd in Gifts.

### Tally Counter (g3), added on branch add-leather-keyring (not pushed)
- products/g3.html: finger tally counter, £5 suggested, Gifts. Six colours as single-choice chips: Olive green, Lime green, Purple, Black, Red, Blue. Three photos (olive, all colours, in hand).
- Open: confirm price (£5) and whether stock photos match real stock; Gifts card shows olive photo for every colour.

### Peace Hand Keyring (g4), on branch add-leather-keyring (not pushed)
- products/g4.html: one product, £9, Gifts, colours Green / Red / Black; picking a colour swaps the main photo (and basket image) to that colour. Photos: assets/photos/peace-keyring-{green,red,black}.jpg.
- Open: confirm price; Gifts card shows the green photo only.

### Merged to main
- PR #11 merged: g1, g2 (map keyrings), g3 (tally counter), g4 (peace hand keyring) are live in Gifts.

### Public-ready fixes, on branch public-ready-fixes (not pushed)
- Removed the "Alpha · in development" chip from the top bar (the "Areej Design Studio · Alpha" label is left as is).
- Home Gifts tile is no longer "Coming soon": real copy, "Shop gifts" button, keyring photo. Gifts nav item now reads "View all gifts". Palestinian dropdown now lists the Tatreez Palestine Map.
- Bug scan (25 pages, 20 products, mobile and tablet widths): no JS errors, broken images or dead links; every product adds to the basket; no horizontal overflow.
- Still needed before public: privacy/delivery/returns info (owner facts), live test of accounts/reviews, Supabase redirect URL, product detail confirmations, robots.txt/sitemap.xml/social share image.
### Floral Cable Organiser (g5), on branch add-cable-organiser (not pushed)
- products/g5.html: £5, Gifts, colours Blue / Pink; picking a colour swaps the main photo (and basket image). Photos: assets/photos/cable-organiser-{blue,pink,group,flat}.jpg.
- Open: confirm material/size wording and whether more colours exist; Gifts card shows the blue photo only.
### Member codes are one-time use, on branch member-codes-one-time (not pushed)
- assets/account.js: usedCodes (from the account's orders table, plus any order logged this session); isCodeUsed(). index.html couponState blocks a used member code with a message. account.html Member codes tab shows "Used" and the tile counts codes still available. Guest codes (WELCOME10 etc.) are unchanged.
- A code counts as used when the order is logged (customer taps send on WhatsApp while logged in). Optional SQL backup (unique index) is in docs/supabase-accounts.sql comments.

### Merged to main
- PR #12 merged: Alpha badge removed, Gifts tile and nav updated, Palestinian menu lists the map, Floral Cable Organiser (g5), one-time member codes. Hero redesign (branch hero-sweet-oven-style) is still held back until the owner names it.
