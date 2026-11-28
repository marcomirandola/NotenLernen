# NotenLernen

Einfache App zum Noten lesen lernen (eine Datei: `index.html`, kein Build).

## Git

- Alle Änderungen werden immer direkt auf `main` eingecheckt und gepusht.
- Keine Feature-Branches, keine Pull Requests.

## App

- Deutsche Notennamen (C D E F G A H, H = B).
- Stufen 1–3, Violin- und Bassschlüssel, Ton über Web Audio.
- Lernt aus Fehlern: Fehlerquote pro Note (erster Versuch) liegt in `localStorage` (`noten.hist`), schwache Noten werden häufiger gewählt.
- PWA für iPhone: `manifest.json`, `sw.js`, Icons. Läuft über GitHub Pages (Pfad relativ, kein führender Slash).
