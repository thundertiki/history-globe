# Roadmap

The ordered feature plan and strategy. Read before picking the next feature.

Work top to bottom. Tick items off here and move the one being worked on into `docs/next.md`.

## 1. Reach
- [x] GitHub Pages deploy (`.github/workflows/pages.yml`): https://thundertiki.github.io/history-globe/
- [x] Installable offline web app: `public/manifest.webmanifest`, `src/sw.js` (template filled in by
      `vite.config.ts`; shell cached on install, data cached on first use).
- [x] Share links: `#<date>/<lng>,<lat>,<zoom>/<place>` (place = NAME before 1886, CShapes gwcode to 2019, name
      after); Share button always links to the Pages URL.
- [x] Release with the card-text fix. Open question: is the APK still needed now the web app installs?

## 2. Core features
- [x] **Search:** type a polity name, list matches with the years they existed, tap to jump there with the card open.
- [x] **Highlight what changed** (compare-two-dates view not done; the same diff can drive it).
- [ ] **Fine date scrub on phones:** e.g. long-press the date for a month/day picker.

## 3. Content
- [x] Rulers and capitals on the card from Wikidata, prebuilt. Coverage is thin before 1800 (549 of 2,004 polities;
      ancient ones mostly capital only). Possible: a hand-written or Wikipedia-list pass for big ancient empires.
- [ ] Cities as dated points: start with about 200 major historical capitals.
- [ ] Wars as dated areas/spans, not only point events.

## 4. Exploring
- [x] Guided tours: Fall of Rome, Mongol Empire, Breakup of the USSR. See `docs/tours.md`.
- [ ] More tours: World War I (large, with alliances; next release), then European empires 1886–1975 and WWII.
- [ ] Tour or feature suggestion box (Google Form or GitHub issue form; not decided).
- [ ] Quiz mode: "Who ruled here in 1200?" Tap the map, then see the answer.

## 5. Data housekeeping
- [ ] Clean `pipeline/unmatched.txt` (blank lines, fragments like "(Russian and Japanese claim)"), then give
      peoples/cultures a plain "people / culture" card without a Wikipedia link.

## Strategy
- **Stay free and non-commercial for now.** CShapes (CC BY-NC-SA) gives the best data (day-exact borders 1886 to
  2019) and rules out ads, paid features and in-app purchases. We will not ask the CShapes authors for a licence.
- **Make the free app feature rich** (sections 2 to 4 above), then release.
- **Ko-fi donation link** (voluntary, no features behind it): https://ko-fi.com/J2Y62A9SV0 (in About, the menu and
  the README); a web page link is still to do.
- **Paid features only if we find comparably good free-to-sell data.** Plan and evidence: `docs/market-research.md`
  (Cliopatria CC BY base + Wikidata day dates + our overrides + filtered OpenHistoricalMap). Trial data is in
  git-ignored `pipeline/raw/cliopatria/`; probes in `pipeline/probes/`. Revisit when the free app's feature list is done.
