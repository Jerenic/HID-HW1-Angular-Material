# Grid-Begruendung fuer ActiveTogether

Gewaehlte Technologie: CSS Grid.

Warum CSS Grid?
- Erfuellt das 12-Spalten-Raster ohne Zusatz-Frameworks.
- Desktop: 10 Spalten zentriert via `grid-column: 2 / 12`.
- Mobile: volle Breite via `grid-column: 1 / -1`.
- Feste Zeilenhoehe + vertikale Zentrierung mit `min-height: 60px` und `align-items: center`.
- Schlank und wartbar, weil reine CSS-Loesung.

Umsetzung im Projekt
- Styles liegen in `aero-style.scss` (Grid-Layout fuer Kurse und Anmeldungen).
- Desktop: 12-Spalten-Raster, Content auf 10 Spalten zentriert.
- Mobile: 12 Spalten volle Breite.

Fazit
- CSS Grid deckt alle Vorgaben ab und haelt das Bundle klein.
