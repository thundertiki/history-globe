# Guided tours

What a tour is, the rules for its text and what is still to build. Read before writing or changing a tour.

## How they work
- One hand-written `public/data/tours/<id>.json` per tour, listed in `public/data/tours/index.json`; the schema is
  the types and `validateTour` in `src/tours.ts`.
- Step-through, no autoplay. Each section intro and item sets date and camera, and optionally highlight, bloc
  shading, treaty lines (`arrows`) and flat view. Bloc membership follows the stop's date; neutrals are unshaded.
- Polity refs: CShapes `gwcode` from 1886 to 2019, snapshot `NAME` before (the same convention as share links).
- The tour closes on ✕, a date changed by hand, or a search, and must leave the map as it was (projection, shading,
  filters, padding). `#tour=<tour>/<stop>` links straight to a stop.

## Rules
- Ben reads the tour text before release.
- No text that shoehorns ideology: no flourishes or sentences added for "vibes" (see Tone).
- No unhedged figures, and no disputed claims stated as fact.
- No runtime calls to other sites. Links that open Wikipedia in a new tab are fine.
- Web research is allowed at build time. Check every fact and figure against the item's linked Wikipedia article
  (and its cited sources where the article is unclear); the `wiki` link is the item's source, so there is no
  separate citation field.
- Tour text is our own writing. A new data source needs a row in `public/data/LICENSES.md`.

## Tone (rule for all tour text)
Explain causes concretely and plainly. Use material causes (economic, imperial, territorial, demographic) where
they are the real explanation, and individuals and diplomacy as the decisions made within those conditions. Argue
the explanation directly; do not label it as a school ("Marxist") or attribute it to one group's view. No
flourishes, no sentences that exist only to make a point, no focus on any one class unless it is the subject.
Hedge figures ("about 700,000"), word disputed claims as claims ("Falkenhayn later claimed"), and say how precise
the borders are wherever a date is shown (e.g. "Borders from a 400 AD snapshot").

Write all tour text to the standard of the agreed samples at the end of this doc.

## Checks
`npm run check:tours` (data: refs exist on the map at each stop's date) and `node tests/tours-ui-check.mjs` (uses
`tests/fixtures/sample-tour.json`).

## World War I tour (not built)
- Title "World War I", 1886-1923. Sections: Causes (alliances, imperial rivalry, naval race, Balkans; map dates
  from 1886, earlier causes in text only), 1914, Stalemate 1915-16, 1917, 1918, The peace and new borders 1919-23.
- 40 to 60 items is a target, not a floor: quality and accuracy win; no fewer than about 30, never padded.
- About 15 to 20 curated major battles, referencing `events.json` article titles. Flat view for Western Front items.
- Blocs: Entente / Allies and Central Powers, with join and leave dates (e.g. Italy and Bulgaria 1915, Romania
  1916, the US 1917, Russia leaves 1918; verify each). At least one `alliances` item per period where membership
  changed.
- Treaty lines: Dual Alliance 1879, Triple Alliance 1882, Franco-Russian 1894, Entente Cordiale 1904,
  Anglo-Russian 1907, others where useful.
- Use the sample texts below verbatim for their items.

Later: European empires 1886-1975 and WWII. Not planned: a tour editor, translations, autoplay.

## Agreed sample text
**The outbreak of WWI** — By 1914 the great powers had divided most of Africa and Asia between them. Germany's
industry had overtaken Britain's, but its empire was small, and its attempts to expand, in Morocco in 1905 and
1911 and in a naval race with Britain, pushed Britain closer to France and Russia. Austria-Hungary, ruling a dozen
nationalities, saw Serbia's support for South Slav nationalism as a threat to its existence. When a Bosnian Serb
student killed Archduke Franz Ferdinand on 28 June, Vienna saw a chance to crush Serbia, and Kaiser Wilhelm
promised Germany's backing on 5 July. Russia mobilised to support Serbia. Germany's war plan assumed a two-front
war and called for defeating France quickly, through Belgium, before Russia's larger but slower army was ready.
So once Russia mobilised, Germany declared war on Russia and France within days, and Britain entered when Belgium
was invaded.

**Franco-Russian Alliance (1894)** — After losing to Germany in 1871, France was isolated. In 1890 Germany let its
secret treaty with Russia lapse, leaving Russia without a partner too. Despite having opposite political systems,
a republic and an autocracy, the two agreed in 1894 that each would fight if Germany attacked the other. French
loans to Russia helped tie the alliance together. It meant Germany now faced the prospect of a war on two fronts.

**Verdun (21 Feb - 18 Dec 1916)** — Germany attacked the fortress city of Verdun, which France would defend at
almost any cost. Falkenhayn later claimed his aim was to wear down the French army rather than capture the city.
Both sides poured in men and artillery for ten months. About 700,000 were killed or wounded, and the front ended
close to where it began. Britain's offensive on the Somme in July was launched partly to relieve the pressure on
Verdun.
