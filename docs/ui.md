# Screen layout

The time bar plus one bottom sheet, and the rules it follows. Read before changing the layout or adding a control.

- Aim: every control reachable without sideways scrolling, the map stays the star, and tours and quizzes fit
  without new chrome. Exploring time, looking things up and guided learning get equal space.
- Top bar: title, Search, and a ⋯ menu. The always-visible date bar holds play (long-press changes speed), the
  step arrows, the date, Next change, the era tabs (one row, full names in `aria-label`s) and the slider.
- Everything else that is not the map goes in the one sheet (`src/sheet.ts`: card, search, tour). Phones (up to
  640 px wide) get peek, half and full heights with the map padded to match; wider screens get a right-hand card.
- No "Layers" menu: each overlay gets its own map button (so far, Events). Bring a menu back only if there are more
  than about three. Early-human sites have no toggle and show for dates before AD 1500.
- Labels: sentence case, no terminal punctuation.
- Checks: `node tests/ui-check.mjs` and the other `tests/*-check.mjs`, against the dev server on port 5174.
- Open: if long-press for speed is too hidden, the fallback is a small "1x" label under the play button. Sheet
  heights are to be tuned on a real phone.
