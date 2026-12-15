# Everdescent: The Lantern Accord

**v1.2.5: Hearth & Heritage** · Original offline survival roguelike

Five playable realms. Local saves, irreversible progression, Lantern Oath permanent death. This is an independent game with original procedural artwork and synthesized audio developed with AI assistance. No affiliation with a third-party franchise is claimed. Rights in protectable original contributions are reserved by their respective rights holders; no general redistribution license is granted.

## Update
- Export your crawler JSON before updating. Upload `index.html`, `sw.js`, and `README.md` to the existing GitHub Pages root; keep the manifest and launcher icons. Close every game window and reopen online after deployment. Do not clear browser storage.
- Existing save keys and revision 17 are unchanged. New home preferences are additive. Unanchored rooms still follow the existing floor-transition rules.

## Hearth & Heritage
- Two, four, six, ten, or fourteen additional automatic fixtures per room tier; existing stations and purchased decor remain functional. Built-in furnishings have no extra comfort or item value. Custom furnishings take precedence over default automatic placement.
- Bedroom sleep costs 240/221/202/182/161 minutes across tiers, short rest 30/28/25/23/20; standard recovery remains, world simulation advances by actual minutes.
- Crawler menu > Hearth & Heritage: room preview, flooring, wall and light themes, festive garlands, arrange furniture. Theme changes are free cosmetic choices; fixture movement and rotation still cost five minutes.
- Three buildable companion quarters, one assigned existing permanent companion each. Workshop/trophy hall displays reference a real stored weapon or trophy; retrieval clears the display. No duplicated inventory.
- Six resident professions including the librarian, visible at their rooms. Workers gain displayed levels from completed batches; existing lounge capacity remains five. Resident sprites are representations of production records rather than fully autonomous tactical actors.
- Librarian research requires matching player prerequisites, two dust, one crystal, one ration and three gold. Five minutes to assign; 140–200 minutes of elapsed dungeon time at library tiers 2–5. Existing research remains available.
- Additional chef orders and gardener planting consume real supplies, wages and time. Existing crops, storage capacity and spoilage rules apply.
- Six configurable persistent quickbar slots for supplies and learned spells; normal engine restrictions apply. Inventory category shortcuts. Original per-base procedural equipment illustrations with weapon-family and slot fallbacks, including Runic longsword. No external images required.

## Validation and limits
See validation-results.txt. All 231 preceding engine checks and 12 new checks passed. Two targeted mobile Chromium browser suites passed, including 383 gear icons. Full historical browser suite not rerun. Actual physical Android performance and GitHub Pages update cycle not verified. Artwork is original procedural pixel-style sprites, not the earlier image-generated mockups; individual pieces share family drawing templates. Resident health, independent wages beyond work orders, full navigation AI and independent companion sleep schedules remain simplified. GitHub integration rejected branch creation with HTTP 403; no live files modified by this release attempt.
