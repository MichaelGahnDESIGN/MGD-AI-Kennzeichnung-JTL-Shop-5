# Datenschutz: MGD AI Kennzeichnung (JTL-Shop 5)

**Entwurf, bitte anwaltlich prüfen lassen.** Grundlage ist nur der Programmcode. Was auf den Gegenstellen (Servern) passiert, wurde nicht geprüft.

## Kurz gesagt

- Besucher- und Kundendaten werden laut Code nicht an andere Stellen gesendet. Es gehen auch keine Bilder an einen KI-Dienst.
- Aus der Verwaltung heraus spricht das Plugin mit theme.michael-gahn.de.
- Automatische Updates sind **ab Werk aus**. Erst wenn du sie einschaltest, meldet sich das Plugin bei theme.michael-gahn.de.

## Welche Daten werden gespeichert?

| Daten | Wo |
|---|---|
| Lokale Bildpfade, Fundstellen, Kennzeichnungsstatus, Texte zur KI-Philosophie | Eigene Tabellen in der Shop-Datenbank |
| Anzeigeeinstellungen | Plugin-Einstellungen von JTL |
| Zufällige Installations-ID, Schlüssel, Zeitpunkt der letzten Meldung, Zwischenspeicher | Dateien im Ordner `templates_c` |
| Bilder für die Liste „Weitere Plugins“ | Ordner `mediafiles/mgd-kit-catalog` |

## Was passiert beim Deinstallieren?

- Der Eintrag auf der Plattform wird gelöscht (wenn sie erreichbar ist).
- Wählst du „Daten löschen“: eigene Tabellen (nur unveränderte eigene), Datenordner und Katalogbilder werden entfernt.
- Wählst du „Daten behalten“: die Daten bleiben im Shop.

## Was geht wohin?

Alle Verbindungen in dieser Tabelle startet der Server deines Shops. Die Gegenstelle sieht dabei technisch bedingt die IP-Adresse des Servers und eine Programmkennung.

| Zweck und Zeitpunkt | Ziel-Adresse | Gesendete Angaben |
|---|---|---|
| Automatische Updates, nur wenn du sie einschaltest: beim Einschalten, Installieren, Aktivieren, Aktualisieren, dann höchstens 1x am Tag in der Verwaltung | `https://theme.michael-gahn.de/api/v1/updates/mgd-ai-kennzeichnung.json` | Installations-ID, Shopsystem, Shop-Domain, Plugin-Version, später zusätzlich der vergebene Schlüssel |
| Abmelden: Schalter aus oder Deinstallation | `https://theme.michael-gahn.de/api/v1/installs` | Produktname, Installations-ID, Schlüssel |
| Klick auf „Jetzt prüfen“ (geht auch mit ausgeschaltetem Schalter) | `https://theme.michael-gahn.de/plugin-updates/mgd-ai-kennzeichnung.json` | keine Shopdaten |
| Update herunterladen, nur auf Klick | `https://theme.michael-gahn.de/download/paket/…`, ersatzweise `github.com` | keine Shopdaten |
| Liste „Weitere Plugins“ samt Bildern | `https://theme.michael-gahn.de/api/v1/recommendations/jtl5.json` | keine Shopdaten |
| Konto verbinden: Statusabfrage in der Übersicht, Verbinden und Trennen | `https://theme.michael-gahn.de/api/connect/…` | Produktname, Installations-ID, Schlüssel. Beim Verbinden ruft die Plattform zur Bestätigung deinen Shop auf. |

- Lizenzprüfung: in diesem Plugin laut Code ausgeschaltet.
- Eine Feedback-Funktion wurde im Code nicht gefunden.
- Schriften oder Skripte von fremden Netzwerken (CDN) wurden im Code nicht gefunden.

**Abschalten:** In der Verwaltung des Plugins den Schalter „Automatische Updates“ ausschalten. Dann wird der Eintrag gelöscht und nicht mehr gemeldet. Die anderen Abfragen oben bleiben möglich.

## Cookies und Browser-Speicher

- Shop-Besucher: Im Plugin-Code wurden keine Cookies und kein Browser-Speicher gefunden.
- Verwaltung: Im Browser (localStorage) merken sich die Plugin-Seiten die Hell/Dunkel-Wahl und zuletzt benutzte Farben.

## Textbaustein für die Datenschutzerklärung

> **Kennzeichnung von KI-Bildern**
> Verantwortlich ist [Name und Anschrift]. Wir nutzen in unserem Shop die Erweiterung „MGD AI Kennzeichnung“, um Bilder als KI-erzeugt zu kennzeichnen. Die Kennzeichnung läuft auf unserem eigenen Server. Dabei werden keine zusätzlichen Daten von Ihnen an den Anbieter der Erweiterung übermittelt, und die Erweiterung setzt keine eigenen Cookies.

Nur für dich als Shopbetreiber (Verzeichnis der Verarbeitungen): Die oben genannten Verbindungen zu theme.michael-gahn.de eintragen. Die Shop-Domain kann bei Einzelunternehmen ein personenbezogenes Datum sein. Rechtsgrundlage anwaltlich prüfen lassen.

## Nicht geprüft

- Speicherdauer, Protokolle und Empfänger auf theme.michael-gahn.de und github.com. Im Programmcode steht als Hinweis, dass alte Meldungen nach 12 Monaten gelöscht werden.
- Verhalten von JTL-Shop selbst und von anderen Erweiterungen.
