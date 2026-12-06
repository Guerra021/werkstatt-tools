# 🪚 Schrank-Konfigurator

Ein Rechner im Browser für einen einfachen Korpusschrank mit aufliegenden Türen. Du gibst die Maße ein und bekommst sofort Zuschnittliste, Materialkosten und Fertigungszeit.

## Starten

`index.html` im Browser öffnen (Doppelklick genügt). Es braucht keine Installation und keine Internetverbindung.

## Als App aufs Handy

Der Konfigurator ist eine installierbare Web-App (PWA). Dafür muss er über eine Web-Adresse erreichbar sein, z. B. über GitHub Pages:

1. Im Repo auf GitHub **Settings → Pages** öffnen.
2. Unter *Build and deployment* als Quelle **Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`, speichern.
3. Nach ein bis zwei Minuten ist die App erreichbar unter `https://<benutzername>.github.io/werkstatt-tools/schrank-konfigurator/`. Diesen Link kannst du an andere weitergeben.

Installieren:

- **Android (Chrome)**: Link öffnen und auf **App installieren** oben in der Leiste tippen. Alternativ im Menü ⋮ → *App installieren*.
- **iPhone / iPad (Safari)**: Link öffnen, dann auf **Teilen** tippen und **Zum Home-Bildschirm** wählen.
- **PC (Chrome / Edge)**: Installieren-Symbol in der Adresszeile oder **App installieren** oben in der Leiste.

Nach dem ersten Öffnen läuft die App auch **offline**. Updates kommen automatisch an, sobald das Gerät wieder online ist und die App neu geöffnet wird. Die eingegebenen Werte bleiben auf jedem Gerät einzeln gespeichert.

## Was berechnet wird

- **Vorderansicht**: maßstäbliche Skizze mit Bemaßung. Die Türen lassen sich ein- und ausblenden.
- **Zuschnittliste**: alle Teile mit Fertigmaßen in mm, Material und Kantenangabe (Kante L / B = Anzahl bekanteter Längs- bzw. Breitseiten).
- **Material & Beschläge**: Plattenfläche inkl. Verschnitt, Kanten inkl. Zugabe, Topfbänder, Bodenträger, Griffe und Kleinmaterial.
- **Zeitermittlung**: Fertigung in der Werkstatt ohne Montage beim Kunden. Lohn = Zeit × Stundensatz, ohne Zuschläge.
- **Hinweise**: Warnungen z. B. bei durchbiegenden Einlegeböden (über ca. 800 mm), zu breiten Türen (über 600 mm) oder wenn die Türanzahl nicht zu den Feldern passt.

## Einstellbare Werte

| Gruppe | Werte |
|---|---|
| Projekt | Kunde / Projektname |
| Außenmaße | Breite, Höhe, Korpustiefe, Plattenstärke, Sockelhöhe |
| Aufteilung | Mittelseiten, Einlegeböden pro Feld, Rücksprung der Böden, Türen, Türfuge |
| Rückwand | eingenutet oder aufgesetzt, Dicke, Nuttiefe |
| Preise | €/m² für Korpus, Front und Rückwand, Verschnitt, Kante, Beschläge, Kleinmaterial |
| Zeitwerte | Minuten je Arbeitsgang, Stundensatz |

Alle Eingaben werden automatisch im Browser gespeichert. **Zurücksetzen** stellt die Beispielwerte wieder her.

## Export

- **Zuschnitt → Excel**: lädt die Zuschnittliste als CSV-Datei (Semikolon-getrennt, öffnet direkt in Excel).
- **Drucken / PDF**: druckfertige Ansicht ohne Eingabefelder.
