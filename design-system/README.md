# Nest

Everything you have, in one place. Nest keeps cash, term deposits, investments and pension savings in euro and won, plus the Dutch pension you would get each month, one snapshot a month. It shows the total, how much you really saved and how much came from the won rate, and which term deposits mature soon. It runs as a web app you add to the Home Screen.

## Principles

1. **One look a month.** Every screen answers one question. How much do I have, and did it really grow? The change line splits saving from the won rate so the answer is honest.
2. **Change only what moved.** The monthly update starts from last month. Term deposits fold into one line because they rarely change.
3. **Never lose history.** Accounts close, they are not deleted. Past months always stay as they were.
4. **Minimal.** One cool background, no cards, pills or shadows. The one exception is Coming up on Overview, a plain `surface` block with no border or shadow, because it is an alert and not a balance. Switches are the other, one `chip` track with the choice as a `surface` segment, so the choice is always visible. Never say the same thing twice on a screen. Space and type do the separating, thin lines split rows. The same direction as Penny, SaySay, Manna, Leave and Hum.
5. **Blue means tap, or due soon.** Blue text marks only what you can tap, like Save, Add account, Back and the selected tab, and the days left on a term deposit due within 60 days. Only the days turn blue, never the rate next to them. `primary` fills only the main action, the trend line and the selected month.
6. **Few words.** Numbers, short labels and days left. A sentence only where it explains money, and then behind a tap, like the why line.
7. **One rule everywhere.** Every screen uses the same title, section heading, row and toggle. A new screen is built from these, never a new style.
8. **Bold only for titles.** The page title, section headings with their totals, and the sheet title are semibold. Everything else is regular, amounts and Save included. What matters is shown by ink against grey, never by weight.

## Content

- Plain words, sentence case, short. No colons, semicolons or dashes in UI text.
- Euro and won. Every amount shows its sign. Totals are in euro unless the person switches to won.
- By country, the legend and group totals show the big amount in the chosen currency, with the country's own currency in small text under it when it differs.
- Changes read as ↑ €2,310 since Nov or ↓ ₩400,000 since Oct.
- The why line says what was saved and what the rate did, like €6,013 saved, €262 less from the won rate.
- The interface is in English, with dates like 29 Jan 2027 and months like Dec. Days left read as D-47, D-day on the day, Matured after.
- Short amounts follow the currency, not the interface. Euro in k and M, like €186k. Won in 만 and 억, like ₩2.76억, because that is how won is read.

## Months

- A month is a snapshot. Its amounts are what each account held when it was updated.
- An account not changed in a month keeps the amount from before.
- Overview opens on the latest month that was saved. The title opens the month picker for any other month.
- A month never saved shows as a dashed line in the trend, bridging the months either side.
- The won rate is the ECB rate on the day a month is saved, kept with that month so past months never move.

## Term deposits

- A term deposit has an amount, a rate and a maturity date with the year.
- Accounts lists them first under Term deposits, soonest first, with the rate and D-days.
- Due within 60 days shows in `blue-text`, and Overview lists each one in the Coming up block under the total, name and amount on the left, days left and the date on the right.
- One term deposit shows Starts, Matures, Rate, Interest and At maturity, with no heading and no line under the name. Korean interest is shown after the 15.4% tax, European before tax. It shows no monthly history. Its amount does not move until it matures.
- A matured deposit asks what happened. Renewed, Moved into another account, or Closed. Moving is not counted as saving.

## Pension

- Pension savings is an account type for money locked until retirement, like DeGiro pension. It counts in the total and shows as its own slice in the donut.
- Pension a month is the total from mijnpensioenoverzicht, company pension and AOW, after tax. It is an income, not a balance, so it never counts in the total.
- It sits at the end of the monthly update, prefilled, and changes about every three months. Overview shows it last as one row, Pension a month, after tax, with the change since it last moved. Tapping it opens the pension screen. The amount and how much it grew this year, then one year at a time. The year over the line opens the same picker as the month on Overview, each year with its last amount. The line is stepped, because the amount stays flat until it moves, and under it are that year's changes, newest first. It is not an account, so Accounts does not list it.

## Color

| Role | Tokens | Use |
| --- | --- | --- |
| Ground | `bg`, `surface`, `line` | Every screen, picker months and dialogs, dividers |
| Text | `ink`, `muted`, `quiet` | Names and amounts, labels, the dashed line to a month not entered |
| Action | `primary`, `on-primary` | The one main button, the trend line, the selected month, switches |
| Chart | `chart-1` to `chart-4` | Donut slices and their swatches, by type or by country |
| Action | `blue-text` | Things you can tap, the selected tab, days left when due within 60 days |
| Less | `red-text` | Less than before, money lost to the rate, Delete |

Rules
- Text on `primary` is white.
- Chart colours are graphic only and differ in lightness, so the slices read without colour. Accounts get no colour of their own.
- Text passes 4.5 to 1 wherever it sits. The token notes list each pair.

## Typography

One typeface, Outfit, from Google Fonts. Four steps carry every screen, each clearly apart from the next.

| Style | Size | Weight | For |
| --- | --- | --- | --- |
| `figure` | 48 | Light | The big amount on Overview and one account |
| `title` | 20 | Semibold | The one title at the top of every screen and sheet |
| `heading` | 18 | Semibold | Every section heading |
| `body` | 17 | Regular | The first line of every row |
| `small` | 15 | Regular | The change line, toggles, Add |
| `caption` | 13 | Regular | The second line of every row |
| `button` | 17 | Regular | The main button and Done or Save |
| `tab` | 11 | Regular | Tabs, chart months, picker totals |

Rules
- Big numbers are light, never bold.
- All amounts use tabular numbers.
- Never a small uppercase label. A section always gets `heading`.

## Layout

- 22 side margin on every screen.
- Every screen starts the same. The title on the left in `title`, one control on the right. Overview's title is the month and opens the picker.
- Sections start with a section heading, 32 above it. On Accounts and in sheets it sticks while its list scrolls. A group total sits on the heading line in the same style. Overview has no Mix or Pension heading, the donut and its legend speak for themselves.
- A home and a loan are accounts too. The big total is what you own minus what you owe, so paying a loan from cash barely moves it. Home is its WOZ value, updated once a year. Loans show with a minus. Under the total change, one line shows Europe in euro and Korea in won against last month, with no exchange rate in either. Under the total, Liquid is cash, term deposits and investments, and Locked is home minus the loan plus pension savings, each with its change since last month. The mix shows only Liquid. A group with one account shows no total, it would repeat the row.
- Sheets have one top bar, Cancel or Later on the left, the title in the middle in 17 semibold, Save or Done on the right. In the monthly update Add account is the last row of each country, changed amounts are ink and unchanged ones grey.
- Lists sit straight on `bg`, rows split by 1px `line` hairlines. Every row is the same row, name left and amount right, each with an optional second line.
- The main button sits full width just above the tab bar, on Overview only.

## Navigation

- Three tabs, Overview, Accounts and Settings, in a flat full width bar on `bg`. The selected tab is `blue-text`, regular weight, with no fill.
- The main button acts on the month on screen. Update December, Edit December, or Edit Mar 2025.
- One account opens as a page with a back link, never a sheet on a sheet.
- Sheets slide up and the page steps back behind them, like iOS. Their top bar is two words, Cancel and Save, Later and Done.

## Screens

- **Overview.** The month and € ₩, the big amount, the change line, Coming up, the year's trend, Mix with Type and Country, then Pension.
- **Accounts.** The title and Add, the count and total with Type and Country, then a section per group with its total, then closed accounts folded.
- **One account.** Back, the name, the amount, the change line, then Term for a term deposit or History for the rest, then Details, Close account and Delete.
- **Settings.** Your data, Exchange rate, About.
- **Monthly update.** Cancel and Save, the month, then Europe · €, Korea · ₩ and Pension · €, each with Add. Term deposits fold into one row.
- **New account.** Cancel and Add, the name, then Where, Type and Now.
- **Matured.** Later and Done, then What happened and the new deposit or where it moved.

## Iconography

- Line icons, round caps and joins, 24 grid, 1.6 line, 1.8 for small arrows.
- Settings is a gear, never sliders.
- The mark is an egg resting in a nest, in white on `primary`. A nest egg is money put aside.

## Accessibility

- WCAG 2.2 AA. Targets are at least 44.
- Every icon button has a label. Bars have a text label with every value.
- Motion stops when reduced motion is on.

## Files

- `tokens.json` is the one source. `tokens.css` and `index.html` are built from it by `node scripts/build-design-system.mjs`.
- `components/` holds a preview and a short guide for each component.
