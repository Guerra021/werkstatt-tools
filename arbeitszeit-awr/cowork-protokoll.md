# Übergabe: Google-Formular für „To-Do für Moritz“ einrichten

## Ausgangslage
Ich habe in Claude eine Seite (Artefakt) **„Hausmeister AVIA“**:
https://claude.ai/artifact/7E4qbiBWXgUk1RNXewLhRU
(Slug: `3269ddbc-d320-42c7-9a5e-da238d8ca9a3`)

Darauf erfasse ich meine Arbeitszeiten. Es gibt dort auch eine Liste **„To-Do für Moritz“**. Meine Mitarbeiter sollen mir darüber Kleinarbeiten schicken können, **ohne ein Konto anzulegen**. Dafür soll ein Google-Formular dienen. Seine Antworten landen in einer Google-Tabelle, und die Seite liest diese Tabelle über meine Google-Sheets-Verbindung (Tool `get_values`, Bereich `A:C` des ersten Blatts) und zeigt die Einträge an.

## Deine Aufgabe
Bitte richte das in meinem Browser ein (ich bin bei Google angemeldet) und frag mich, bevor du etwas abschickst oder freigibst.

### 1. Formular anlegen
- Unter https://forms.google.com ein **leeres Formular** anlegen.
- Titel: **Aufgaben für Moritz**
- Beschreibung: „Kleinarbeiten für den Hausmeister eintragen. Keine Anmeldung nötig.“
- Frage 1: **Was ist zu tun?** – Typ **Absatz**, **Pflichtfrage**
- Frage 2: **Dein Name** – Typ **Kurzantwort**, keine Pflichtfrage
- Keine weiteren Fragen und genau diese Reihenfolge. Die Seite erkennt die Spalten an den Wörtern „zu tun“ und „Name“ in der Kopfzeile und erwartet Zeitstempel | Aufgabe | Name in den Spalten A–C.

### 2. Einstellungen (wichtig, damit niemand sich anmelden muss)
- Einstellungen → Antworten: **E-Mail-Adressen erfassen: Nicht erfassen**
- **Auf 1 Antwort beschränken: AUS**
- Bestätigungsnachricht (optional): „Danke, ist angekommen!“

### 3. Antworten mit einer Tabelle verknüpfen
- Reiter **Antworten** → **In Google Tabellen verknüpfen** → **Neue Tabelle erstellen** (keine vorhandene Tabelle wählen, sonst liegt das Antwortblatt nicht an erster Stelle).
- Prüfen, dass das Antwortblatt das **erste Blatt** der Tabelle ist und die Spalten Zeitstempel, „Was ist zu tun?“, „Dein Name“ heißen.
- Den **Link der Tabelle** notieren (enthält `/spreadsheets/d/…`).

### 4. Link für Mitarbeiter
- **Senden** → Ketten-Symbol → **URL kürzen** → Link notieren (`https://forms.gle/…`).
- Kurz in einem privaten Fenster prüfen, dass das Formular **ohne Anmeldung** aufgeht.

### 5. Mit der Seite verbinden
Weg A, bevorzugt, wenn du Zugriff auf meine Claude-Artefakte hast:
- In die Datenbank des Artefakts `3269ddbc-d320-42c7-9a5e-da238d8ca9a3` das Dokument **`einstellungen/formular`** schreiben (Operation `set`):
  `{"sheetId": "<ID aus dem Tabellen-Link, der Teil zwischen /d/ und /edit>", "formUrl": "https://forms.gle/…"}`
- Das Artefakt ist öffentlich geteilt, deshalb braucht der Schreibaufruf `shared_live: "public"`.

Weg B, sonst:
- Die Seite öffnen, im Bereich „To-Do für Moritz“ **Google-Formular verbinden** aufklappen, beide Links einfügen und **Verbinden** drücken.
- Wenn Claude fragt, ob die Seite Google Sheets lesen darf: **Erlauben**.

### 6. Test
- Über den Formular-Link eine Testantwort schicken: „Test – bitte löschen“, Name „Test“.
- Auf der Seite „Jetzt aktualisieren“ drücken. Die Aufgabe muss mit dem Hinweis „Formular“ erscheinen.
- Danach den Testeintrag auf der Seite über ✕ löschen. In der Google-Tabelle darf er bleiben.

## Was ich am Ende brauche
- Formular-Link für die Mitarbeiter
- Link zur Antwort-Tabelle
- Bestätigung, dass der Test geklappt hat, oder was nicht ging (genaue Fehlermeldung von der Seite)

## Bitte nicht
- Die Seite „Hausmeister AVIA“ selbst nicht verändern oder neu veröffentlichen.
- Keine Freigaben ändern außer dem Formular-Link.
