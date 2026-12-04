# Grümpelturnier FC Dussnang – Spielplan-Website

Live-Spielplan für das Grümpelturnier des FC Dussnang: Spielplan, Resultate, Tabellen, KO-Runden, Rangliste und Diashow – für Zuschauer ohne Konto, mit Eingabe per Handy für Schiris, Teamcaptains und Jury.

- **Live:** https://gruempeli-dussnang.netlify.app
- **Hosting:** Netlify (statische Seite, kein Build-Schritt)
- **Datenbank:** Firebase Realtime Database (Projekt `gruempeli-dussnang`, Region `europe-west1`) + Firebase Anonymous Auth
- **Anleitung für die Turnierleitung:** Word-Dokument «Anleitung Spielplan.docx» (liegt beim Verein, nicht im Repo)
- **Ersteinrichtung Firebase/Netlify:** siehe [ANLEITUNG.md](ANLEITUNG.md)

---

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Die ganze App: HTML, CSS und JavaScript (Vanilla JS, kein Framework, kein Build) |
| `firebase-config.js` | Firebase-Web-Konfiguration (`window.FIREBASE_CONFIG`). Nicht geheim – Zugriff wird über die Datenbank-Regeln und PINs geschützt. `null` = Demo-Modus |
| `database.rules.json` | Sicherheitsregeln der Realtime Database. **Werden nicht automatisch deployt** – nach Änderungen in der Firebase-Konsole (Realtime Database → Regeln) einfügen |
| `logo.png` | Vereinswappen; wird automatisch verwendet, falls in der Jury kein Logo hochgeladen ist |
| `ANLEITUNG.md` | Schritt-für-Schritt-Einrichtung von Firebase und Netlify |

Externe Skripte (per CDN): Firebase compat SDK 10.12.2 (app, auth, database), qrcodejs 1.0.0, Google Fonts (Barlow, Barlow Condensed).

---

## Lokal starten

Die Seite muss über HTTP laufen (nicht `file://`), weil `firebase-config.js` und `logo.png` nachgeladen werden. Zum Beispiel:

```bash
npx serve .
```

oder

```bash
python -m http.server 8080
```

### Nicht gegen die Live-Datenbank entwickeln!

Auf der Live-Datenbank liegen echte Turnierdaten. Zum Entwickeln:

1. **Demo-Modus:** In `firebase-config.js` lokal `window.FIREBASE_CONFIG = null;` setzen. Dann speichert die App alles im `localStorage` des Browsers, alle Rollen sind ohne PIN verfügbar (Helfer-Login → «Als Jury fortfahren»). In der Jury gibt es «Beispielturnier laden» und unter «Spiele & Resultate» einen **Probelauf** mit Zufallsresultaten. **Diese Änderung nie committen.**
2. **Eigenes Test-Firebase-Projekt:** Kostenloses zweites Projekt anlegen (Anonymous Auth aktivieren, Realtime Database anlegen, `database.rules.json` einfügen) und dessen Konfiguration nur lokal verwenden.

---

## Architektur (index.html)

Alles in einer Datei, grob in diese Abschnitte gegliedert (jeweils mit Kommentar-Überschrift `/* ===== … ===== */`):

| Abschnitt | Inhalt |
|---|---|
| Zustand | globales Objekt `S` (cfg, results, role, view, Filter …) |
| Speicher | Firebase-Anbindung bzw. Demo-Modus (`localStorage`), `saveConfig`, `writeResult`, Login/PINs, Polling |
| Berechnungen | Tabellen (`standing`), Sieger (`winnerLoser`, `tieWL`), Platzhalter auflösen (`resolve`), Spieltage, Captain-Index |
| Spielplan erstellen | `generate` → `generateDay` → `schedule` (siehe unten) |
| Vereinsdesign | Farbe, Logo, Sponsoren, Footer |
| Darstellung | `render()` und die Views (`vLive`, `vPlan`, `vTables`, `vKO`, `vRanks`, `vSchiri`, `vJury`, `vShare`, `vPrint`, `vShow` …) |
| Ereignisse | ein globaler `click`-, `change`- und `input`-Listener mit `data-act`, `data-d`, `data-filter` usw. |

Rendering: `render()` baut die aktuelle Ansicht komplett als HTML-String neu. `schedRender()` verschiebt das Neuzeichnen, solange ein Eingabefeld Fokus hat. `memo` cached Berechnungen pro Render.

Routing: Hash (`#live`, `#plan`, `#tabellen`, `#ko`, `#rangliste`, `#schiri`, `#jury`, `#login`, `#teilen`, `#anzeige` = Diashow, `#druck`). Query-Parameter: `?tag=<dayId>` (Spieltag), `?dauer=<sek>` (Diashow-Intervall).

### Datenmodell

**`pub/config`** (ein Dokument, nur Jury schreibt):

```text
name, place, refRest (Mindestpause Schiris), updatedAt
days[]       {id, name, date, start, breakFrom, breakTo, refs[]}
fields[]     Platznamen (Index = Platznummer)
referees[]   {id, name}
comps[]      Kategorie: {id, name, kind, day, mode: groups|groups_ko|ko, groupsCount, advance,
             doubleRound, thirdPlace, ptsWin/Draw/Loss, duration, gap, startTime, fields[],
             captains, scoreLabel, higherWins, disciplines[] {name, dur, fields[], low},
             teams[] {id, name, group}}
matches[]    {id, comp, day, phase: group|ko, group, round, label, start (Min. ab 0:00), dur,
             field, ref, home, away, tie?, tieLabel?, disc?, seq?}
             home/away = {team} | {ref:'grp', comp, group, pos} | {ref:'win'|'lose', match}
news[]       {id, text, at}
brand        {club, primary, logo (Data-URL), welcome, url, sponsors[] {name, url, logo}}
planHashes   {dayId: Fingerabdruck} – erkennt «Spielplan veraltet»
```

Disziplinen: Eine Begegnung mit mehreren Disziplinen wird beim Erstellen in mehrere Spiele mit gemeinsamem `tie` (= Begegnungs-ID) aufgeteilt. KO-Platzhalter `{ref:'win', match:<tie>}` zeigen dann auf die Begegnung.

**`pub/results/{matchId}`** `{h, a, ph?, pa?, status: live|done, at, test?}` – `ph/pa` = Entscheidung (Penalty/Stechen), `test` = Probelauf.

**`pub/meta`** `{cfgAt, resAt}` – Zeitstempel; Zuschauer pollen nur das und laden Config/Resultate bei Änderung.

**`pub/mteams/{matchId}`** `{teamId: true}` – welche Teams ein Spiel als Captain eintragen dürfen (wird von einem angemeldeten Jury-Gerät für KO-Spiele nachgeführt).

**`log/{pushId}`** Protokoll (nur Jury liest). **`archive/index|data/{id}`** Archiv (nur Jury).

**`pins/jury/{PIN}`**, **`pins/ref/{PIN}` = refId**, **`pins/team/{PIN}` = teamId**, **`sessions/{uid}` = PIN**.

### Rollen und Sicherheit

- Alle Helfer melden sich mit **Firebase Anonymous Auth** an und schreiben ihre PIN nach `sessions/{uid}`. Die Regeln prüfen bei jedem Schreibzugriff, ob diese PIN unter `pins/jury`, `pins/ref` oder `pins/team` existiert.
- **Zuschauer:** nur lesen (`pub/*`), kein Login, Polling alle 15 s per REST (schont das Firebase-Gratiskontingent, keine Dauerverbindung).
- **Schiri:** Resultate schreiben. **Captain:** nur Resultate von Spielen in `pub/mteams`, an denen sein Team beteiligt ist. **Jury:** alles.
- Die erste Jury-PIN kann gesetzt werden, solange `pins/jury` leer ist.

### Spielplan-Algorithmus (`schedule`)

- Pro Spieltag separat. Runden werden zu **Blöcken** (Runde 1 Kategorie A, Runde 1 Kategorie B, Runde 2 Kategorie A …).
- Ein Block startet erst, wenn auf seinen Plätzen der vorherige Block fertig ist («Kategorien überschneiden sich nicht»); Kategorien auf disjunkten Plätzen laufen parallel. Ausgewählt wird jeweils der Block mit dem frühesten möglichen Start.
- Beachtet: frühester Start pro Kategorie, Mittagspause, Pause zwischen Spielen eines Teams (`gap`), Teams mit gleichem Namen in mehreren Kategorien (nie gleichzeitig), KO-Abhängigkeiten.
- Disziplinen mit eigenen Plätzen werden als **Kette** geplant (Station 1 → Station 2 → …, direkt nacheinander).
- Schiri-Einteilung danach: gleichmässig verteilt, mit Mindestpause `refRest`; Schiris pro Tag über `days[].refs`.

---

## Veröffentlichen

**Mit GitHub verbunden (empfohlen):** Netlify veröffentlicht automatisch bei jedem Push auf `main`. Einstellungen: kein Build-Befehl, Publish-Verzeichnis `.` (Wurzel). Pull Requests erhalten eine Deploy-Vorschau.

**Ohne GitHub:** Ordner auf Netlify unter *Deploys* per Drag & Drop hochladen.

**Datenbank-Regeln:** nach jeder Änderung an `database.rules.json` in der Firebase-Konsole einfügen und veröffentlichen.

## Zusammenarbeit

- Auf eigenen Branches arbeiten, Änderungen per Pull Request auf `main`.
- Vor dem Merge in der Netlify-Vorschau testen (am besten mit Demo-Modus oder Test-Firebase).
- `firebase-config.js` auf `main` muss immer die Live-Konfiguration enthalten.
- Geplante Erweiterung: Online-Anmeldung der Teams (Konzept als Word-Dokument «Konzept Online-Anmeldung» beim Verein).
