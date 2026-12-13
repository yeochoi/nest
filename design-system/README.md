# Nest

Everything you have, in one place. Nest keeps cash, term deposits, investments and pension savings in euro and won, plus the Dutch pension you would get each month, one snapshot a month. It shows the total, how much you really saved and how much came from the won rate, and which term deposits mature soon. It runs as a web app you add to the Home Screen.

## Principles

1. **One look a month.** Every screen answers one question. How much do I have, and did it really grow? The change line splits saving from the won rate so the answer is honest.
2. **Change only what moved.** The monthly update starts from last month. Term deposits fold into one line because they rarely change.
3. **Never lose history.** Accounts close, they are not deleted. Past months always stay as they were.
4. **Quiet and minimal.** One cool background on every screen, a heading with arrows at the top, a big light number, lists on thin lines, no shadows. The same direction as Penny, SaySay, Manna, Leave and Hum.
5. **Blue for one thing.** `primary` fills only the main action, the viewed month's bar and share bars. Blue text is always `blue-text`.

## Content

- Plain words, sentence case, short. No colons, semicolons or dashes in UI text.
- Euro and won. Every amount shows its sign. Totals are in euro unless the person switches to won.
- Where it sits by country shows the big amount in the chosen currency, with the country's own currency in small text under it when it differs.
- Changes read as €2,310 more than November or €400 less than October.
- The why line says what was saved and what the rate did, joined so the direction is clear, like ₩10,809,235 모았지만 유로 환율로 ₩15,242,829 줄었어요.
- The interface is in Korean, with dates like 2027년 1월 29일 and months like 12월. Examples in this guide are in English. The design system itself stays in English.

## Months

- A month is a snapshot. Its amounts are what each account held when it was updated.
- An account not changed in a month keeps the amount from before.
- Overview shows the latest month that was saved, with Updated and the date under it.
- The won rate is the ECB rate on the day a month is saved, kept with that month so past months never move.

## Term deposits

- A term deposit has an amount, a rate and a maturity date with the year.
- Term deposits lists them by year, each year with the total that matures in it.
- Due within 60 days shows in `blue-text`, and Overview shows a line for it.
- A matured deposit asks what happened. Renewed, Moved into another account, or Closed. Moving is not counted as saving.

## Pension

- Pension savings is an account type for money locked until retirement, like DeGiro pension. It counts in the total and shows as its own row in Where it sits.
- Pension a month is the total from mijnpensioenoverzicht, company pension and AOW, before tax. It is an income, not a balance, so it never counts in the total.
- It sits at the end of the monthly update, prefilled, and changes about every three months. Overview shows it under Pension with the change since it last moved.

## Color

| Role | Tokens | Use |
| --- | --- | --- |
| Ground | `bg`, `surface`, `line`, `chip` | Every screen, the matured card, dividers, segments |
| Text | `ink`, `muted`, `quiet` | Names and amounts, labels, unused arrows and the empty month |
| Action | `primary`, `on-primary` | The one main button, the viewed month's bar, share bars, switches |
| Progress | `track` | Past month bars and empty share bars |
| More | `blue-text` | More than before, changed amounts, links, the selected tab |
| Less | `red-text` | Less than before, money lost to the rate, Delete |

Rules
- Text on `primary` is white.
- No colour per account or country. The name is enough.
- Text passes 4.5 to 1 wherever it sits. The token notes list each pair.

## Typography

One typeface, Outfit, from Google Fonts. Weights 300, 400, 500 and 600.

| Style | Size | Weight | For |
| --- | --- | --- | --- |
| `amount` | 56 | Light | Everything you have |
| `figure` | 48 | Light | All term deposits, one account |
| `title` | 34 | Regular | Settings and sheet titles |
| `heading` | 20 | Semibold | The month, section and year headings |
| `button` | 17 | Semibold | Buttons |
| `body` | 17 | Regular | Names and amounts in lists |
| `small` | 15 | Regular | Change line, dates |
| `caption` | 13 | Regular | Second lines, notes |
| `overline` | 13 | Semibold | Group labels like Europe · € |
| `tab` | 11 | Regular | Tabs and chart letters |

Rules
- Big numbers are light, never bold. Weight 500 marks a change or a changed amount.
- All amounts use tabular numbers.

## Layout

- 22 side margin on every screen.
- Overview starts with the month as a heading and arrows, then Updated and the currency switch, then the big number.
- Lists sit straight on `bg`, rows split by 1px `line` hairlines.
- Only a matured deposit is a white card, because it needs an answer.
- The main button sits full width 12 above the tab bar.

## Navigation

- Three tabs, Overview, Term deposits and Settings, in a flat full width bar on `bg`. The selected tab is `blue-text` and semibold, with no fill.
- Update December on Overview opens the monthly update. Once the month is saved it becomes a quiet Edit December link.
- Sheets slide up and the page steps back behind them, like iOS.

## Screens

- **Overview.** The month with arrows, Updated and the € / ₩ switch, the total, the change line and the why line, a line for deposits due soon, twelve month bars with the month not yet entered dashed, then Where it sits by type or country, then Pension.
- **Monthly update.** Cancel and Save, the month, a note, then Europe and Korea groups with Add account. Changed amounts turn `blue-text` with was and the old amount. Term deposits fold into one line. Pension a month comes last.
- **Term deposits.** The count, the total, the euro value, interest to come, matured cards, then the list by year.
- **Settings.** Your data with backup, restore and Excel export, then Accounts and the won rate.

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
