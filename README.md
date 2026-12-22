# pairo

Haushaltsbuch für CHF und EUR. Läuft als Web-App auf iPhone, iPad und Mac und gleicht die Einträge über dein Konto zwischen allen Geräten ab. Alle Einträge werden auf dem Gerät mit AES-256 verschlüsselt, bevor sie das Gerät verlassen.

## Einrichten (einmalig, etwa 15 Minuten)

### 1. Supabase: Konto und Abgleich

1. Auf [supabase.com](https://supabase.com) ein kostenloses Projekt anlegen (Region z. B. Frankfurt oder Zürich).
2. **SQL Editor** öffnen, den Inhalt von `supabase/schema.sql` einfügen und ausführen.
3. **Authentication > Sign In / Providers > Email**: „Confirm email“ ausschalten. (Bleibt es an, musst du nach dem Erstellen des Kontos einmal einen Link in einer E-Mail öffnen und unter *Authentication > URL Configuration* die Adresse deiner App als „Site URL“ eintragen.)
4. **Project Settings > API**: „Project URL“ und den öffentlichen Schlüssel („anon“ bzw. „publishable“) kopieren und in `config.js` eintragen:

   ```js
   window.JUMA_CONFIG = {
     supabaseUrl: 'https://deinprojekt.supabase.co',
     supabaseKey: 'eyJ…'
   };
   ```

   Beide Werte sind öffentlich und dürfen auf GitHub liegen. Den „service_role“- bzw. „secret“-Schlüssel niemals eintragen.

### 2. GitHub: App veröffentlichen

1. Neues Repository anlegen (öffentlich, damit GitHub Pages kostenlos ist) und alle Dateien dieses Ordners hochladen.
2. **Settings > Pages**: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Nach ein bis zwei Minuten ist die App unter `https://DEINNAME.github.io/REPONAME/` erreichbar.

### 3. Konto erstellen

1. Die Adresse öffnen, „Neues Konto erstellen“ wählen, E-Mail und Passwort eingeben.
2. Danach in Supabase unter **Authentication > Sign In / Providers** „Allow new users to sign up“ ausschalten. So kann sich niemand sonst in deinem Projekt registrieren.

### 4. Auf den Geräten installieren

- **Mac:** Adresse in Safari öffnen, dann *Ablage > Zum Dock hinzufügen*. pairo liegt danach als eigene App im Dock und im Launchpad. (In Chrome: Symbol „Installieren“ in der Adresszeile.)
- **iPhone und iPad:** Adresse in Safari öffnen, *Teilen > Zum Home-Bildschirm*.

Auf jedem Gerät einmal mit E-Mail und Passwort anmelden. Danach fragt die App nur noch nach dem Passwort.

## Funktionen

- **Übersicht:** auf einen Blick: Ausgaben des Monats mit Ring (Anteil an den Einnahmen) und Vergleich zum Vormonat, die letzten sieben Tage zum Antippen, Ausgaben nach Kategorie, Monatsverlauf gegen den Vormonat, letzte Einträge und Arbeitsweg.
- **Rein und raus:** Einnahmen und Ausgaben stehen gleich gross nebeneinander; ein Glas zeigt, wie viel von den Einnahmen noch da ist. Umschaltbar zwischen allen Einträgen bisher und dem Monat; ein Tipp auf die Zahl listet die Einträge dahinter. In der Monatsansicht rechnet das Glas vor dem Zahltag mit dem Vormonat.
- **Lohn am Monatsende:** Gehalt, das in den letzten zwei Tagen eines Monats oder am letzten Werktag kommt, zählt für den nächsten Monat. Der Eintrag behält sein Datum.
- **Einträge:** Ausgaben und Einnahmen in CHF und EUR mit Kategorie-Symbolen, Summe zu jeder Suche und jedem Filter, Monatskalender nach Höhe der Ausgaben eingefärbt, CSV-Import von der Bank.
- **Planung:** drei Ansichten. Fixkosten: was bis Monatsende noch frei ist, was noch kommt und was schon eingetragen ist, Kündigungsfristen und die teuersten Posten. Budgets: Stand je Kategorie und Festlegen mit dem üblichen Monatsbetrag. Sparziele mit Fortschritt.
- **Prognose:** Die Übersicht zeigt, was nach den noch ausstehenden Fixkosten bis Monatsende frei bleibt.
- **Kurse:** Apple, On, SpaceX, Tesla, Palantir, Bitcoin und Fetch.ai auf einer eigenen Seite, bei jedem Öffnen neu geladen, mit Tagesveränderung als Balken und Wechselkursen. Liefert die Funktion Tageskurse mit, erscheint dazu eine Verlaufslinie. Die Kurse holt die Supabase-Funktion `kurse` (einmalig einspielen: `supabase functions deploy kurse --no-verify-jwt`).
- **Tage:** Ausgaben pro Tag als Diagramm mit Durchschnitt, heutigen Ausgaben und dem höchsten Tag; ein Tipp auf einen Tag zeigt seine Einträge. Die Eintragsliste zeigt die Summe je Tag.
- **Auswertung:** drei Ansichten. Monat: Ausgaben pro Tag, Kategorien mit Budget-Strich, Einträge des gewählten Tages, letzte Woche. Vergleich: Einnahmen und Ausgaben je Monat und die grössten Veränderungen je Kategorie. Steuern: markierte Einträge mit CSV-Export.
- **Vermögen:** drei Ansichten. Überblick: Nettovermögen heute mit Verlauf, Zusammensetzung, Notgroschen und Konten. Anlagen: Werte mit Entwicklung, Verteilung und Hinweis auf veraltete Stände. Schulden: Restschuld, Tilgungsfortschritt und Raten.
- **Steuern:** Einträge und Fixposten als Werbungskosten, Sonderausgaben, aussergewöhnliche Belastungen oder Schweizer Quellensteuer markieren; Jahresübersicht und CSV-Export.
- **Dranbleiben:** Wochen-Rückblick, Hinweis am Abend, wenn heute nichts erfasst ist, und Sparquote.
- **Arbeitsweg:** Fahrten im Kalender antippen, Fortschritt bis zum vollen Pendlerpauschale, Fahrtage im Jahr, Schätzung und CSV-Export.
- **Mehr:** Wechselkurs (wird bei jedem Öffnen und stündlich aktualisiert, abschaltbar), eigene Kategorien und Konten mit Startsaldo, Backup mit eigenem Passwort. Die Übersicht erinnert einmal pro Woche; ein Tipp auf „Backup“ schreibt die Datei in den gewählten Ordner (Chrome und Edge am Mac), sonst zu den Downloads oder über das Teilen-Menü. Für Safari am Mac steht in der App eine Anleitung, mit der der Mac die Backups selbst in einen Ordner verschiebt.

## Gut zu wissen

- **Ein Passwort für alles.** Es meldet dich an und verschlüsselt deine Einträge. An den Server geht nur ein daraus abgeleiteter Wert, nie das Passwort selbst. Es lässt sich nicht zurücksetzen: Ohne Passwort sind die Einträge nicht wiederherstellbar.
- **Abgleich.** Änderungen erscheinen auf den anderen Geräten innerhalb von Sekunden, spätestens wenn die App wieder in den Vordergrund kommt.
- **Offline.** Die App startet auch ohne Internet mit dem letzten Stand des Geräts. Offline erfasste Einträge werden hochgeladen, sobald die Verbindung zurück ist. Wird derselbe Monat gleichzeitig auf zwei Geräten offline geändert, gewinnt das Gerät, das zuletzt abgleicht.
- **Supabase kostenlos.** Kostenlose Projekte können nach längerer Zeit ohne Nutzung pausiert werden. Die Daten bleiben erhalten; im Supabase-Dashboard lässt sich das Projekt wieder starten.
- **Ohne `config.js`-Werte** läuft die App weiter, speichert dann aber nur auf dem jeweiligen Gerät.

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | Die ganze App |
| `config.js` | Verbindung zu deinem Supabase-Projekt |
| `supabase/schema.sql` | Tabelle und Zugriffsregeln |
| `supabase/functions/kurse/index.ts` | Holt die Kurse für die Rubrik „Kurse“ |
| `sw.js`, `manifest.webmanifest`, `icons/` | Installation und Offline-Betrieb |
| `vendor/supabase.js` | Supabase-Bibliothek (v2.45.4) |
