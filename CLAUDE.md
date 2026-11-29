# NotenLernen

Einfache App zum Noten lesen lernen (eine Datei: `index.html`, kein Build).

## Git

- Alle Änderungen werden immer direkt auf `main` eingecheckt und gepusht.
- Keine Feature-Branches, keine Pull Requests.

## App

- Deutsche Notennamen (C D E F G A H, H = B).
- Stufen 1–3, Violin- und Bassschlüssel, Ton über Web Audio.
- Notenkarte: pro Note und Schlüssel werden die letzten Erstversuche (richtig + Reaktionszeit) in `localStorage` (`noten.hist`) gespeichert. Stufen: neu, unsicher, bronze, silber (≥80 %, Ø ≤4 s), gold (5 von 5 richtig, Ø ≤2,5 s). Unsichere und langsame Noten werden häufiger gewählt.
- PWA für iPhone: `manifest.json`, `sw.js`, Icons. Läuft über GitHub Pages (Pfad relativ, kein führender Slash).
