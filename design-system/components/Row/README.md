# Row

The one row every list uses, on every screen and sheet.

- Left, a name in `body` with an optional second line in `caption`. Right, an amount in `body` with an optional second line in `caption`.
- Name and amount share one baseline, so a second line like was or a date hangs under its own side. Chevrons and switches sit on the first line. 12 above and below the text, whether one line or two, so the space after a heading and after every hairline is the same. Rows split by a 1px `line` hairline. No cards, no fills.
- The second line is `muted`. It turns `blue-text` only for due within 60 days, matured or a change up, and `red-text` for a change down.
- In the monthly update the right side is an input with the currency sign right next to the number, and a changed amount shows was and the old amount on the left.
