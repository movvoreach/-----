# vanserey-chakriya-wedding

Wedding invitation for Vanserey & Chakriya, 13 February 2027.

A Vue 3 + Vite site based on the printed card. Needs Node.js 18+.

```bash
npm install
npm run dev      # local preview, usually http://localhost:5173
npm run build    # creates dist/, ready to upload to any static host
```

## Invite a guest by name
Add `?to=` and the guest's name to the link, for example `https://your-site/?to=លោក សុខ ដារ៉ា`.
Without it, the card shows "ភ្ញៀវកិត្តិយស".

## Change the details
- Names, parents, date, address, phone numbers, map link and program: `src/wedding.js`
- Invitation wording (including the lunar/solar date sentence and the English text): `src/App.vue`
- Page title and link-preview text: `index.html`
- Photos: replace the files in `src/assets/`, keeping the same names
- Route map: `src/RouteMap.vue`

Fonts load from Google Fonts, so guests need an internet connection.

## Opening animation
Cover, then doors with the couple's initials, then the lotus photos. Guests press "បើកសំបុត្រ" once; tapping the doors opens them sooner.
Timing is in `openCover` / `openDoors` in `src/App.vue`, the initials are in `src/Medallion.vue`, and the three petal photos are in `src/Lotus.vue`.
Guests whose phone is set to reduce motion go straight to the invitation.

Angkor Wat is drawn in `src/angkor.js` and used on the cover, the doors and the countdown sunrise (`src/Sunrise.vue`). Its colours are `--stone` and `--carving` in `src/style.css`.

## Screens
After the doors, the page is 12 full screens that snap into place. Each is a `<section class="screen …">` in `src/App.vue`; `flip`, `zoom` or `slide` picks how it arrives.

The cover uses `khmer-embrace.jpg` with `src/Roof.vue` and `src/Bouquet.vue`; the sparkling heart is `src/HeartSparkle.vue`.
