# Screen sources

One file per screen, exported from the design canvas on 28 December 2026. They are the reference for layout, copy, sizes and colors. They are not app code and do not render on their own in a browser.

## How to read a file

- The markup between `<x-dc>` and `</x-dc>` is the screen. Every size, color and spacing value is in the inline `style` attributes.
- `{{ name }}` is a value that changes with state. The `<script>` at the bottom defines each one in `renderVals()`, which also shows the screen's logic: what each button does and how text is computed.
- `<sc-if value="{{ x }}">` shows its content only when `x` is true. `<sc-for list="{{ xs }}">` repeats its content per item.
- `href="Other.dc.html"` on a link is navigation to that screen.
- iPhone screens are 390 x 844. Android screens are 412 x 917.

## Files

| File | Screen |
|---|---|
| Main | Home, alarm on (tap the switch for the off state) |
| HomeOff | Home, alarm off with a missing-permission banner |
| MainEn | Home in English, left to right |
| Ring | Ringing screen |
| Scan | Scan the code to stop the alarm, with wrong-code message and emergency button |
| Done | Alarm stopped |
| Welcome, Location, CityPick, Code, Test | First run, in order |
| Codes | Stop codes: list, add, rename, rescan, delete with undo |
| Time | Ring time and days |
| Method | Calculation method and mosque adjustment (times are samples) |
| Cities | City picker |
| Settings | Settings, with the developer contact card |
| AHome, ARing, APerm | Android: home, ringing, permissions |

## Prototype shortcuts that are not app behavior

- The camera is simulated: tapping the viewfinder stands in for a scan. On Scan, the first tap shows the wrong-code message and the second succeeds.
- The emergency button completes on one tap. In the app it needs a 15 second hold and appears after 3 minutes.
- Each screen forgets its state when you leave it. The app must persist it.
- Prayer times, dates and countdowns are fixed sample values.
- The round empty slot on the contact button in Settings is where the official WhatsApp logo file goes.
