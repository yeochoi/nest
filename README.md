# Nest

Everything you have, in one place. Nest replaces a monthly spreadsheet of cash, fixed deposits and investments in euro and won. Once a month you change only what moved, and Nest shows the total, how much you really saved and how much came from the won rate, and which fixed deposits mature soon.

Live at https://yeochoi.github.io/nest/. Open it in Safari and choose Add to Home Screen.

- Everything stays on the phone in local storage. Nothing about your money is in this repository. Settings has backup, restore and Excel export.
- The won rate comes from the European Central Bank through the Frankfurter API.
- `design-system/` is the one source for colours, type and rules. Edit `tokens.json` or `README.md` there, then run `node scripts/build-design-system.mjs` to rebuild `tokens.css` and the design system page. Settings opens that page in the app.
