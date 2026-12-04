# Grümpelturnier-Spielplan: Einrichtung

Die Website besteht aus diesen Dateien:

| Datei | Zweck |
|---|---|
| `index.html` | die ganze Website |
| `firebase-config.js` | Verbindung zur Datenbank (musst du einmal ausfüllen) |
| `database.rules.json` | Sicherheitsregeln für die Datenbank |

Zuschauer brauchen kein Konto und keine App. Schiris und Jury melden sich mit einer PIN an.
Solange `firebase-config.js` leer ist, läuft die Seite im **Demo-Modus** (Daten nur im eigenen Browser) – praktisch zum Ausprobieren.

---

## 1. Firebase-Datenbank anlegen (kostenlos, ca. 10 Min.)

1. Auf <https://console.firebase.google.com> mit einem Google-Konto anmelden.
2. **Projekt hinzufügen** → Name z. B. `gruempelturnier` → Google Analytics kannst du ausschalten → **Projekt erstellen**.
3. Links **Build → Authentication** → **Jetzt starten** → Reiter **Sign-in method** → **Anonym** aktivieren → Speichern.
4. Links **Build → Realtime Database** → **Datenbank erstellen** → Standort **Belgien (europe-west1)** → **Im gesperrten Modus starten**.
5. In der Realtime Database den Reiter **Regeln** öffnen, alles löschen, den kompletten Inhalt von `database.rules.json` hineinkopieren → **Veröffentlichen**.
6. Zahnrad oben links → **Projekteinstellungen** → ganz unten **Deine Apps** → Web-Symbol `</>` → App-Name z. B. `spielplan` → **App registrieren** (Firebase Hosting nicht ankreuzen).
7. Firebase zeigt jetzt einen Code mit `const firebaseConfig = { ... }`. Kopiere den Teil in den geschweiften Klammern.
8. Öffne `firebase-config.js` mit einem Texteditor und ersetze `null` durch diesen Teil, also:

   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "…",
     authDomain: "…",
     databaseURL: "https://…europe-west1.firebasedatabase.app",
     projectId: "…",
     storageBucket: "…",
     messagingSenderId: "…",
     appId: "…"
   };
   ```

   Fehlt `databaseURL`? Dann steht sie oben in der Realtime Database (Adresse, die mit `https://` beginnt) – einfach ergänzen.

Diese Werte sind nicht geheim, sie dürfen in der Website stehen. Geschützt werden die Daten durch die Regeln aus Schritt 5 und die PINs.

## 2. Website veröffentlichen (kostenlos, ca. 5 Min.)

Am einfachsten mit **Netlify**:

1. <https://app.netlify.com/drop> öffnen und ein kostenloses Konto erstellen.
2. Den ganzen Ordner `turnier-website` auf die Seite ziehen.
3. Netlify zeigt die Adresse an, z. B. `https://lustiger-name-123.netlify.app`. Unter **Site configuration → Change site name** kannst du sie ändern, z. B. `gruempi-musterdorf.netlify.app`.

Änderst du später etwas an den Dateien: in Netlify unter **Deploys** den Ordner erneut hineinziehen.

## 3. Jury-PIN festlegen (sofort nach dem Veröffentlichen!)

1. Die Website öffnen → Reiter **Helfer-Login** → **Erstes Mal? Jury-PIN festlegen**.
2. Eine PIN mit mindestens 6 Zeichen wählen (Buchstaben und Ziffern, z. B. `GRUEMPI2026`).
3. Du bist jetzt als Jury angemeldet. Weitere Jury-Mitglieder melden sich mit derselben PIN an.

Das geht nur einmal. Mach es gleich nach dem Veröffentlichen, damit niemand anderes zuvorkommt. Später änderst du die PIN unter **Jury → Turnier → Jury-PIN ändern**.

## 4. Turnier einrichten

1. **Jury → Turnier:** Name, Datum, Startzeit, Mittagspause, Plätze und Schiris eintragen → **Speichern**.
2. **Jury → Wettbewerbe:** Fussball- und Plauschwettbewerbe anlegen, Modus wählen, Teams eintragen → **Speichern**.
3. **Jury → Spiele & Resultate → Spielplan erstellen.**
4. **Jury → Turnier → Zugänge für Schiris:** pro Schiri **PIN erzeugen** und mit **WhatsApp** Link und PIN schicken.

## 5. Teilen

Oben rechts **Teilen**: Link per WhatsApp oder E-Mail senden, Link kopieren oder den QR-Code ausdrucken und am Platz aufhängen.

---

## Gut zu wissen

- **Aktualisierung:** Zuschauer sehen neue Resultate nach höchstens 15 Sekunden. Schiris und Jury sehen sie sofort.
- **Gratis-Kontingent:** Firebase erlaubt im Gratis-Plan 10 GB Datenübertragung pro Monat. Für ein Grümpelturnier mit einigen hundert Zuschauern an einem Tag reicht das. Für sehr grosse Anlässe kannst du in Firebase auf den Plan «Blaze» wechseln (Kosten nur bei Überschreitung, meist wenige Franken).
- **Berechtigungen:** Schiris können Spiele starten, den Spielstand führen und Spiele beenden. Korrigieren, löschen, verschieben und den Spielplan ändern kann nur die Jury. Alle Eingaben stehen im **Protokoll**.
- **Netz weg?** Eingaben von Schiris werden zwischengespeichert und gesendet, sobald das Handy wieder Empfang hat.
