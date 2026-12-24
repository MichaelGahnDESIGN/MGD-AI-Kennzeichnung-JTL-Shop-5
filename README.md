<!-- MGD-HEADER -->
<p align="center"><a href="https://Michael-Gahn.de"><img src="assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>

<p align="center"><img src="assets/banner.svg" alt="MGD AI Kennzeichnung JTL Shop 5" width="100%"></p>

<p align="center">
  <img alt="Lizenz" src="https://img.shields.io/github/license/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5?label=Lizenz">
  <a href="https://github.com/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5?label=Release"></a>
  <img alt="Sprache" src="https://img.shields.io/badge/Sprache-PHP-2f6fed">
  <a href="https://Michael-Gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

# MGD AI Kennzeichnung für JTL-Shop 5

Transparente Kennzeichnungen für KI-generierte und KI-bearbeitete Bilder – direkt in JTL-Shop 5, ohne die Originalbilder zu verändern und ohne Bilddaten an externe KI-Dienste zu senden.

> **Aktueller Paketstand:** 2.1.4 – aktueller Baukasten, einheitliche Version
> **Hinweis:** Meldet sich höchstens einmal am Tag bei theme.michael-gahn.de (Plugin, Version, Shopsystem, Domain, zufällige ID). Abschaltbar in den Einstellungen.
> **Download:** [Release 2.1.4 mit Installations-ZIP und Prüfsumme](https://github.com/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5/releases/tag/v2.1.4). Bestehende Shops müssen separat aktualisiert werden.
> **Voraussetzungen:** JTL-Shop 5.7.2, PHP 8.1 oder neuer, NOVA oder ein kompatibles NOVA-basiertes Template
> **Prüfstand:** Die lokalen Prüfungen und der gesonderte Installationsstand sind in [Release 1.5.0](Dokumentation/Release-1.5.0.md) dokumentiert. Eine Veröffentlichung aktualisiert bestehende Shops nicht automatisch.
> **Wichtig:** Das Plugin erkennt KI-Inhalte nicht automatisch. Die fachliche Prüfung und Einstufung erfolgt bewusst durch einen berechtigten Menschen.

Es gibt **keine automatische KI-Erkennung**. Dadurch bleibt jede veröffentlichte Einstufung eine nachvollziehbare redaktionelle Entscheidung.

## MGD Tools (ab Version 2.1.4)

Im Bereich **MGD Tools** siehst du alle MGD-Plugins an einem Ort. Dort kannst du dieses Plugin **aktivieren und deaktivieren** und siehst, ob eine **Lizenz** nötig ist (Free oder Pro) und ob sie gültig ist.

## Wofür ist das Plugin gedacht?

Online-Shops verwenden zunehmend Bilder, die vollständig oder teilweise mit künstlicher Intelligenz erstellt wurden. Das Plugin hilft Shopbetreibern dabei, diese Bilder nachvollziehbar zu verwalten und im Shop sichtbar zu kennzeichnen.

Es verbindet drei Aufgaben:

1. **Bilder finden:** Lokale Bilder aus Artikeln, Kategorien, Herstellern, Bannern und dem OnPage Composer werden in einer zentralen Galerie zusammengeführt.
2. **Bilder bewerten:** Ein berechtigter Mitarbeiter vergibt pro Bild einen eindeutigen Status, eine Position und eine Darstellungsvariante.
3. **Kennzeichnung anzeigen:** Sichtbare Hinweise werden als barrierearmes Overlay innerhalb der Bildfläche ausgegeben.

Das Plugin verändert keine Bilddatei, brennt keinen Text in ein Bild ein und veröffentlicht keine OPC-Seite automatisch. Technische Bildzuordnungen speichert es in eigenen Plugin-Tabellen für Bildzuordnungen; globale Darstellungswerte liegen getrennt davon in der JTL-Plugin-Konfiguration für Darstellungswerte.

## Die wichtigsten Vorteile

- zentrale, responsive Bildgalerie statt unübersichtlicher technischer Pfadlisten;
- visuelle Prüfung mit lokalen Vorschaubildern;
- sechs klar getrennte Prüf- und Kennzeichnungsstatus;
- direkte Einzelbearbeitung mit Live-Vorschau und eindeutigem Speichern-Button;
- eigener zweispaltiger Darstellungstab mit lokaler Live-Vorschau, Zahlenfeldern und Schiebereglern;
- abgesicherte Stapelbearbeitung für bis zu 500 ausgewählte Einträge;
- Ausgabe an normalen Bildern, verlinkten Bildern, responsiven `picture`-Elementen und lokalen OPC-Hintergrundbildern;
- Unterstützung für Produkt-, Kategorie-, Hersteller-, Banner-, Slider- und OPC-Bilder;
- Integration in den OnPage Composer und optional in dessen JTL-Dateimanager;
- deutsch- und englischsprachige, barrierearme Kennzeichnungstexte;
- eigene AI-Philosophie als OPC-Portlet unter **MGD Tools**;
- vollständig lokaler Editor für die AI-Philosophie mit visuellem Modus,
  optionalem HTML-Modus und großen deutschen sowie englischen Textfeldern;
- eigener, rein lesender Impressum-Tab mit transparenten Herstellerangaben;
- keine automatische Übertragung von Bildern oder Kundendaten an externe Dienste;
- sichere JTL-Admin-Integration mit Berechtigungs- und CSRF-Prüfung;
- kontrollierter Scan, Vorschau vor Stapeländerungen und sicherer Umgang mit veralteten Fundstellen;
- optionale Herstellernennung **supported by: Michael Gahn DESIGN**;
- Update-Prüfung nur über den MGD Update Client (Backend-Reiter **Übersicht**), nie im Hintergrund.

## Kennzeichnungsstatus

| Status | Sichtbar im Shop? | Bedeutung |
|---|---:|---|
| Ungeprüft | Nein | Das Bild wurde erfasst, aber noch nicht fachlich bewertet. |
| Keine Kennzeichnung | Nein | Das Bild wurde geprüft und benötigt nach der redaktionellen Entscheidung keine sichtbare Kennzeichnung. |
| KI-generiert | Ja | Das Bild wurde vollständig mit KI erzeugt. |
| Teilweise KI-generiert | Ja | Wesentliche Bildbestandteile wurden mit KI erzeugt oder zusammengesetzt. |
| KI-bearbeitet | Ja | Ein vorhandenes Bild wurde mit KI verändert oder erweitert. |
| Deepfake | Ja | Das Bild stellt einen KI-generierten oder manipulierten Deepfake dar. |

Das Plugin trifft diese Entscheidung nicht selbst. So bleibt die Bewertung nachvollziehbar und unter menschlicher Kontrolle.

## Unterstützte Bildquellen

Der sichere Bildscan kann lokale Referenzen aus folgenden Bereichen erfassen:

- **Artikel:** Produkt- und Artikeldarstellungen;
- **Kategorien:** Kategorie- und Navigationsbilder;
- **Hersteller:** lokale Herstellerbilder;
- **Banner oder Slider:** über JTL verwaltete Bannerbilder;
- **OnPage Composer:** lokale Bilder und Hintergrundbilder aus OPC-Inhalten;
- **Manuell hinzugefügt:** lokale Rasterbilder, die über die OPC- oder Dateimanager-Integration gekennzeichnet wurden;
- **Unbekannte Quelle:** neutraler technischer Fallback für ältere oder nicht eindeutig zuordenbare Datensätze.

Externe URLs, SVG-Dateien, Videos und unsichere oder nicht eindeutig lokale Pfade werden bewusst nicht zur direkten Kennzeichnung angeboten.

## So sieht die Kennzeichnung aus

Für jedes Bild lassen sich vier Positionen wählen:

- oben links;
- oben rechts;
- unten links;
- unten rechts.

Außerdem stehen drei Darstellungen bereit:

- **Automatisch:** orientiert sich am Farbschema des Endgeräts;
- **Hell:** heller Hintergrund mit dunkler Schrift;
- **Dunkel:** dunkler Hintergrund mit heller Schrift.

Schriftgröße, Außenabstand, Innenabstand, Eckenradius, Hintergrundunschärfe und Transparenz können innerhalb sicherer Grenzen angepasst werden. **0 % Transparenz** bedeutet einen deckenden Hintergrund, **90 %** einen nahezu durchsichtigen Hintergrund. Das Label bleibt innerhalb des erkannten Bildrahmens. Bei verlinkten Bildern bleibt das Linkziel unverändert.

Die sichtbaren Texte werden je nach Shop- oder Plugin-Sprache auf Deutsch oder Englisch ausgegeben. Zusätzlich erhält das Label eine ausführliche Beschreibung für assistive Technologien.

## Schnellstart

### 1. Paket herunterladen

Das Installationspaket heißt `MGD_AI_Kennzeichnung-2.5.4.zip`. Sie finden veröffentlichte Pakete unter [GitHub Releases](https://github.com/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5/releases). Lokal liegen fertige ZIP-Dateien im Hauptprojekt unter `plugin/`. Verwenden Sie immer das angehängte Plugin-ZIP, nicht den automatisch von GitHub erzeugten Quellcode-Download.

Das öffentlich zugängliche Repository stellt Release-Hinweise bereit, aber
keinen Auto-Updater. Die Aktualisierung erfolgt als **manueller ZIP-Upload** im
JTL-Plugin-Manager; das Plugin installiert keine Updates automatisch.

### 2. Vorher sichern

Erstellen Sie vor Installation oder Update mindestens:

- eine vollständige Datenbanksicherung;
- eine Sicherung des Shop-Dateisystems;
- einen dokumentierten Wiederherstellungspunkt für das Pluginverzeichnis;
- ein Wartungsfenster, in dem ein Rollback möglich ist.

### 3. Plugin installieren

1. JTL-Backend öffnen.
2. **Plugins → Plugin-Manager → Upload** wählen.
3. `MGD_AI_Kennzeichnung-2.5.4.zip` zuerst auf der getrennten Dev-Installation hochladen.
4. Das Plugin installieren beziehungsweise aktualisieren.
5. Plugin aktivieren.
6. Plugin öffnen und die gewünschte Ansicht prüfen. Seit Version 1.3.4 verwendet das Plugin über den ausdrücklich erzeugten JTL-Backend-Renderer dessen tatsächlich aktive Smarty-Engine, verwirft dort gezielt kompilierte Vorlagen dieses Plugins und startet den lokalen Philosophie-Editor JTL-kompatibel im nachgeladenen AJAX-Tab; andere Shop-Caches bleiben unberührt.

### 4. Bilder einlesen

1. **Plugins → MGD AI Kennzeichnung → Bildverwaltung** öffnen.
2. **Sicheren Bildscan starten** wählen.
3. Nach Abschluss zur Galerie zurückkehren.
4. Mit Filtern und Sortierung die gewünschten Bilder eingrenzen.

### 5. Ein Bild kennzeichnen

1. Auf der Bildkarte **Kennzeichnen** wählen.
2. Status, Position und Darstellung festlegen.
3. Live-Vorschau prüfen.
4. **Kennzeichnung speichern** anklicken.
5. Die zugehörige Shopseite im Frontend kontrollieren.

## Bildverwaltung im Detail

Die Galerie bietet:

- Filter nach Status, Quelle und vorhandener beziehungsweise veralteter Fundstelle;
- Sortierung nach ID, Status oder Änderungsdatum;
- auf- und absteigende Reihenfolge;
- 10, 25, 50 oder 100 Einträge pro Seite;
- sichere lokale Vorschau oder neutralen Platzhalter;
- Dateiname, Status, Quelle, Fundstellenzahl und Änderungsdatum pro Karte;
- technische Detailansicht;
- Einzelauswahl und Stapelbearbeitung;
- erneuten Bildscan;
- getrennte Prüfung veralteter Fundstellen.

### Installation melden (ab Version 1.5.0)

Das Plugin meldet sich einmal bei theme.michael-gahn.de an. Danach meldet es
sich höchstens einmal am Tag. Gesendet werden nur:

- der Plugin-Name;
- die Version;
- das Shopsystem (JTL-Shop 5);
- die Domain Ihres Shops;
- eine zufällige Installations-ID.

Es werden keine Kunden-, Bestell- oder Besucherdaten gesendet und keine Bilder.
Die Meldung läuft nur im Administrationsbereich, nie im Shop-Frontend.

So schalten Sie die Meldung ab:

1. Im JTL-Backend das Plugin öffnen.
2. Den Reiter **Übersicht** öffnen.
3. Den Haken bei **Installation bei Michael Gahn DESIGN melden** entfernen und
   speichern.

Danach sendet das Plugin nichts mehr, und der Eintrag auf theme.michael-gahn.de
wird gelöscht. Das Plugin funktioniert weiter wie vorher. Es funktioniert auch,
wenn theme.michael-gahn.de nicht erreichbar ist.

### OPC-Uploads aus Unterordnern

Version 1.5.0 findet zusätzlich alle
unterstützten Uploads im OPC-Dateispeicher – auch ohne Verwendung auf einer Seite.
Das schließt beispielsweise `opc/banner/2026`, `opc/bilder/2026` und tiefere
Unterordner ein. Nach **Sicheren Bildscan starten** wählen Sie die Quelle
**OnPage Composer** und klicken auf **Galerie anzeigen**. Die bisherigen
Status-, Fundstellen- und Sortierfilter bleiben erhalten.

Gleiche Dateinamen in verschiedenen Ordnern bleiben getrennte Bilder. Dieselbe
Datei wird dagegen nur einmal angezeigt, auch wenn der Scan sie im Speicher
und auf OPC-Seiten findet. Ihre bereits gespeicherten Kennzeichnungen bleiben
unverändert. Grenzen, sichere Fehlerbehandlung und Hinweise zu Umbenennungen
finden Sie unter [OPC-Dateispeicherscan](Dokumentation/OPC-Dateispeicherscan.md).

### Stapelbearbeitung

Bei einer Stapelbearbeitung werden nur die ausdrücklich aktivierten Felder geändert. Vor der Ausführung zeigt das Plugin eine Zusammenfassung. Die Bestätigung ist an die aktuelle Admin-Sitzung gebunden, kurzlebig und nur einmal verwendbar.

### Veraltete Fundstellen

Wird ein zuvor gefundenes Bild an einer Stelle nicht mehr verwendet, markiert der nächste Scan diese konkrete Fundstelle als veraltet. Die Bilddatei und der Bilddatensatz werden nicht automatisch gelöscht. Über die Bereinigungsansicht können ausschließlich ausgewählte, nachweislich veraltete Plugin-Fundstellen entfernt werden.

## OnPage Composer und Dateimanager

Im OnPage Composer erscheint bei eindeutig erkannten lokalen Bildfeldern die Funktion **KI-Kennzeichnung bearbeiten**. Unterstützt werden insbesondere:

- Bild-Portlets;
- statische Container-Hintergrundbilder;
- eindeutig erkannte Banner- und Slider-Bildfelder.

Die Kennzeichnung wird separat gespeichert. Die OPC-Seite selbst wird dadurch weder gespeichert noch veröffentlicht.

Die optionale Dateimanager-Erweiterung erscheint nur, wenn JTLs lokaler elFinder-Dateimanager sicher erkannt wird, genau eine lokale Rasterbilddatei ausgewählt ist und die bestehende Admin-Sitzung verwendet werden kann. Nach inkompatiblen JTL-Updates fällt diese Komfortfunktion kontrolliert aus; die zentrale Bildverwaltung bleibt verfügbar.

## AI-Philosophie

Unter **Plugins → MGD AI Kennzeichnung → AI-Philosophie** können eine deutsche und eine englische Fassung der eigenen KI-Grundsätze gepflegt werden. Das zugehörige OPC-Portlet befindet sich unter **MGD Tools → AI-Philosophie**.

So funktioniert die Bearbeitung:

1. Sprachkarte **Deutsch** oder **Englisch** öffnen.
2. Im Modus **Visuell** schreiben und mit der lokalen Werkzeugleiste
   formatieren.
3. Optional in den Modus **HTML** wechseln, um den bereinigten Quelltext zu
   bearbeiten.
4. **Beide Sprachfassungen speichern** wählen. Dadurch werden Deutsch und
   Englisch in einem geschützten Vorgang gespeichert.

Erlaubt sind Absätze, Überschriften, Listen, Hervorhebungen und sichere
HTTPS-Links. Die technische Positivliste umfasst `p`, `h2`, `h3`, `ul`, `ol`,
`li`, `strong`, `em` und `a`. Scripts, Styles, Bilder, Iframes, Formulare,
eingebettete Objekte und fremde Attribute werden entfernt. Links mit unsicherem
Protokoll, Zugangsdaten oder fremdem Port werden nicht übernommen.

Der Editor lädt **keine externen** Drittinhalte, Bibliotheken, Fonts, Icons,
CDN-Ressourcen oder Telemetrie. Alle Bestandteile liegen lokal im Plugin. Ohne
JavaScript bleiben die großen Textfelder als **No-JavaScript-Fallback**
vollständig nutzbar.

Typische Inhalte einer AI-Philosophie sind:

- wofür KI im Unternehmen eingesetzt wird;
- wie menschliche Kontrolle sichergestellt wird;
- welche Inhalte gekennzeichnet werden;
- welche Datenschutzgrundsätze gelten;
- wie Kunden Fragen oder Hinweise melden können.

## Plugin-Impressum

Unter **Plugins → MGD AI Kennzeichnung → Impressum** finden Betreiber die
geschäftlichen Kontaktdaten des Plugin-Herstellers. Der Tab ist nur im
Administrationsbereich erreichbar und dient ausschließlich der transparenten
Herstellerinformation.

Die Seite ist statisch und rein lesend: Sie verwendet keine Datenbank, nimmt
keine Eingaben entgegen, lädt keine Drittanbieter und verarbeitet keine Kunden-
oder Administratordaten. Sie ersetzt nicht das öffentliche Impressum des Shops.
Telefonnummer und E-Mail-Adresse sind für berechtigte Administratoren direkt
anklickbar.

## Plugin-Einstellungen

| Einstellung | Standard | Zweck |
|---|---:|---|
| Herstellernennung im Footer | Aus | Zeigt optional „supported by: Michael Gahn DESIGN“. |
| Sprache der Kennzeichnung | Automatisch | Verwendet Shopsprache, Deutsch oder Englisch. |
| Schriftgröße | 12 px | Zulässig: 8 bis 48 px. |
| Außenabstand | 8 px | Zulässig: 0 bis 64 px. |
| Innenabstand | 6 px | Zulässig: 0 bis 32 px. |
| Eckenradius | 4 px | Zulässig: 0 bis 32 px. |
| Hintergrundunschärfe | 0 px | Zulässig: 0 bis 24 px. |
| Transparenz | 8 % | Zulässig: 0 bis 90 %. |

### Darstellung mit Live-Vorschau

Unter **Plugins → MGD AI Kennzeichnung → Darstellung** stehen links die
globalen Werte und rechts ein lokales Beispielbild. Eckenradius,
Hintergrundunschärfe und Transparenz besitzen ein Zahlenfeld und einen
Schieberegler. Jede Änderung wird sofort in der **Live-Vorschau** gezeigt.

Position und Farbschema am Beispielbild sind ausdrücklich **Nur Vorschau**. Sie
werden in diesem Tab nicht gespeichert. Position, Darstellung und Status werden
weiterhin pro Bild im Kennzeichnungsdialog oder in der Stapelbearbeitung
festgelegt. Die Vorschau bleibt vollständig lokal; erst **Speichern** ändert
globale Shopwerte.

## Übersicht und Weitere Plugins (ab Version 1.6.0)

Ab Version 1.6.0 gibt es im Backend zwei neue Reiter:

1. **Übersicht:** Version, Updates, Weitere Plugins und der Schalter
   **Installation bei Michael Gahn DESIGN melden** auf einer Seite.
2. **Weitere Plugins:** andere Plugins von Michael Gahn DESIGN für JTL-Shop 5.

Ab Version 1.6.1 zeigt **Weitere Plugins** Karten mit Bild, Kategorie und den
wichtigsten Punkten. Die Bilder holt der Shop-Server einmal von
theme.michael-gahn.de und speichert sie lokal. Ihr Browser lädt nichts von fremden Seiten.

Der frühere Reiter **Updates** ist weg. Der Update-Bereich steht jetzt in der
**Übersicht**. Ihre Einstellungen, Kennzeichnungen und die Anmeldung bleiben erhalten.

## Updates

**Was der Bereich macht:**

1. Er prüft, ob es eine neuere Version gibt.
2. Er lädt das Paket nur nach Ihrer Bestätigung herunter.
3. Er prüft das Paket (Signatur, Prüfsumme und Inhalt).
4. Er zeigt Ihnen die Schritte für die JTL-Pluginverwaltung.

**Was der Bereich nicht macht:**

- Er installiert nichts. Die Installation machen Sie selbst in der JTL-Pluginverwaltung.
- Er tauscht keine Dateien im Plugin-Ordner aus.
- Er aktiviert nichts automatisch.
- Er läuft nicht im Hintergrund.

**So gehen Sie vor:**

1. Öffnen Sie im Backend **Plugins → MGD AI Kennzeichnung → Übersicht**.
2. Klicken Sie **Jetzt nach Updates suchen**. Erst dieser Klick ruft den Update-Server ab.
3. Wollen Sie das regelmäßig, setzen Sie das Häkchen **Update-Prüfung einschalten** und klicken **Speichern**. Standard ist aus.
4. Gibt es ein Update: Häkchen setzen und **Paket herunterladen und prüfen** klicken.
5. Klicken Sie **Geprüftes Paket als ZIP speichern**.
6. Machen Sie eine Datensicherung des Shops.
7. Laden Sie die ZIP-Datei in der JTL-Pluginverwaltung hoch.

**Datenschutz:** Beim Prüfen sieht der Update-Server die IP-Adresse Ihres
Servers. Es werden keine Besucher-, Kunden- oder Bestelldaten gesendet. Das
Plugin ist kostenlos und sendet deshalb auch keinen Lizenz-Token.

**Wo liegen die Daten?** Der Bereich speichert seinen Zustand und das geprüfte
Paket ab Version 1.6.0 unter `templates_c/mgd_ai_kennzeichnung_update/` im Shop-Ordner
(bis 1.5.0: `templates_c/mgd-update-client/MGD_AI_Kennzeichnung/`, wird beim Update übernommen).
Dort sperrt eine `.htaccess` den Webzugriff. Bei Nginx muss der Ordner
in der Serverkonfiguration gesperrt werden.

**So arbeitet der Update-Kanal (Stand 10.11.2026):**

- ⚠️ Der Update-Kanal arbeitet im einfachen Modus: Eine kleine Textdatei auf theme.michael-gahn.de (`plugin-updates/mgd-ai-kennzeichnung.json`) nennt Version und SHA-256-Prüfsumme, das ZIP kommt von GitHub, die Prüfsumme wird beim Download nachgerechnet. Das ist eine Prüfsumme, keine Signatur.
- Die signierte Variante (mit Schlüsseln in `update/root-keys.json`) ist vorbereitet, aber noch nicht aktiv.

Die frühere GitHub-Abfrage (Einstellung „Updatehinweise über GitHub“) gibt es
nicht mehr. Der Update-Bereich in der **Übersicht** ersetzt sie.

## Datenschutz und Sicherheit

Das Plugin wurde nach dem Prinzip der Datenminimierung entwickelt:

- keine automatische KI-Analyse;
- kein Upload von Bildern zu KI- oder Cloud-Diensten;
- keine Verarbeitung von Kunden-, Bestell- oder Zahlungsdaten;
- keine eigenen öffentlichen Admin-Endpunkte;
- Nutzung der bestehenden JTL-Admin-Sitzung und Pluginberechtigung;
- CSRF-Schutz für schreibende Aktionen;
- geschlossene Positivlisten für Status, Position, Darstellung und Quellen;
- ausschließlich lokale Vorschaupfade aus erlaubten Rasterbildbereichen;
- begrenzte Scan-, Listen- und Stapelgrößen;
- HTML-Bereinigung für die AI-Philosophie;
- keine Drittinhalte, externen Editorbibliotheken, Webfonts, Icons oder
  Telemetrie im Philosophie-Editor;
- Update-Prüfung nur auf Ihren Klick im Reiter **Updates**, ohne Secrets, Tokens oder Bildinhalte.

Weitere Details stehen in [Datenschutz und Sicherheit](Dokumentation/Datenschutz-und-Sicherheit.md) und im [vollständigen GitHub-Handbuch](https://github.com/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5/blob/main/wiki/Home.md).

## Voraussetzungen

- JTL-Shop 5.7.2 oder neuer;
- PHP 8.1 oder neuer;
- HTTPS;
- Schreibrechte für die regulären JTL-Plugin- und Cacheverzeichnisse;
- ein berechtigtes JTL-Admin-Konto;
- empfohlen: Standardtemplate NOVA oder ein sauber abgeleitetes NOVA-Child-Theme.

Die Bildausgabe wurde mit Version 1.1.1 unter NOVA sowie OnvisTheme auf Basis NOVA 1.7.1 geprüft. Version 1.2.0 ergänzte den geschützten Impressum-Tab, Version 1.2.1 die globale Darstellung und Transparenz, Version 1.3.0 den vollständig lokalen Philosophie-Editor, Version 1.3.3 die Neucompilierung über JTLs tatsächlich aktive Backend-Smarty-Engine und Version 1.3.4 den zuverlässigen Editorstart im AJAX-Tab. Andere Templates können funktionieren, sollten aber zuerst in einer getrennten Testumgebung geprüft werden.

## Bewusste Grenzen

- Das Plugin ist kein KI-Detektor und keine Rechtsberatung.
- Es kann nicht entscheiden, ob eine Kennzeichnung gesetzlich erforderlich ist.
- Es verändert keine Medienmetadaten und erzeugt keine unsichtbaren Wasserzeichen.
- Externe Bilder werden nicht heruntergeladen oder analysiert.
- SVG wird nicht als Galerie-Vorschau oder direkte Dateimanager-Auswahl zugelassen.
- Die Dateimanager-Komfortfunktion hängt von der intern verwendeten JTL/elFinder-Struktur ab und kann nach JTL-Updates kontrolliert deaktiviert bleiben.
- Das Frontend verarbeitet aus Sicherheits- und Leistungsgründen höchstens 500 sichtbare Kennzeichnungen pro Seitenaufruf.

## Update und Rollback

Neue Versionen sollten immer zuerst auf einer getrennten Testinstallation geprüft werden. Verwenden Sie für Dev und Live exakt dasselbe, per SHA-256 geprüfte ZIP.

Der sichere Ablauf lautet: Pflichtbackup, manueller ZIP-Upload auf Dev,
Funktions- und Sichtprüfung, neues Live-Backup und erst danach dasselbe Paket auf
Live. Halten Sie das bisherige Pluginverzeichnis für einen schnellen Rollback
bereit und leeren Sie nach Update oder Rückfall Shop-, Plugin- und
Template-Cache.

Bei einem Fehler:

1. Plugin im JTL-Plugin-Manager deaktivieren.
2. Shop- und Template-Cache leeren.
3. gesichertes Pluginverzeichnis wiederherstellen;
4. falls erforderlich die gesicherten Plugin-Tabellen wiederherstellen;
5. Frontend und Backend erneut prüfen.

Eine Deinstallation mit Datenlöschung ist kein normaler Rollback. Ohne ausdrücklich ausgewählte Datenlöschung bleiben die Kennzeichnungsdaten für eine spätere Neuinstallation erhalten.

## Dokumentation

- [GitHub-Handbuch – vollständige Wiki-Dokumentation](https://github.com/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5/blob/main/wiki/Home.md)
- [Admin-Bildverwaltung](Dokumentation/Admin-Bildverwaltung.md)
- [OPC-Kennzeichnung](Dokumentation/OPC-Kennzeichnung.md)
- [Installation, Test und Rollback](Dokumentation/Installation-und-Livetest.md)
- [Datenschutz und Sicherheit](Dokumentation/Datenschutz-und-Sicherheit.md)
- [Darstellung und Live-Vorschau](Dokumentation/Darstellung.md)
- [Release 1.5.0](Dokumentation/Release-1.5.0.md)
- [Release 1.4.0](Dokumentation/Release-1.4.0.md)
- [Release 1.3.11](Dokumentation/Release-1.3.11.md)
- [Release 1.3.10](Dokumentation/Release-1.3.10.md)
- [Release 1.3.9](Dokumentation/Release-1.3.9.md)
- [Release 1.3.4](Dokumentation/Release-1.3.4.md)
- [Release 1.3.3](Dokumentation/Release-1.3.3.md)
- [Release 1.3.2](Dokumentation/Release-1.3.2.md)
- [Release 1.3.1](Dokumentation/Release-1.3.1.md)
- [Release 1.3.0](Dokumentation/Release-1.3.0.md)
- [Monetarisierung und Marketplace-Regeln](Dokumentation/Monetarisierung-und-Marketplaces.md)
- [Plugin-Impressum](Dokumentation/Impressum.md)
- [Technische Dokumentationsübersicht](Dokumentation/README.md)
- [Änderungsprotokoll](CHANGELOG.md)
- [Sicherheitsmeldungen](SECURITY.md)

## Entwicklung und Qualitätssicherung

```bash
composer install
composer validate --strict
composer test
composer test:js
composer analyse
composer style
bash scripts/build-release.sh
unzip -t dist/MGD_AI_Kennzeichnung-2.5.4.zip
shasum -a 256 dist/MGD_AI_Kennzeichnung-2.5.4.zip
```

Die Testumgebung umfasst PHP-Unit- und Integrationstests, JavaScript-Tests, statische PHP-Analyse, Formatprüfung, Strukturverträge und die Prüfung des installierbaren ZIP-Pakets.

## Support und Beiträge

- Fehler bitte über [GitHub Issues](https://github.com/MichaelGahnDESIGN/MGD-AI-Kennzeichnung-JTL-Shop-5/issues) melden.
- Sicherheitsrelevante Hinweise bitte gemäß [SECURITY.md](SECURITY.md) vertraulich übermitteln.
- Bei Fehlerberichten keine Passwörter, Tokens, Kundendaten, Bestelldaten, vollständigen Datenbankauszüge oder personenbezogenen Serverprotokolle anhängen.
- Beiträge sind willkommen; technische Hinweise stehen in [CONTRIBUTING.md](CONTRIBUTING.md).

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | `/doku` | Lebendige Dokumentation: keine Entscheidung geht verloren |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |
| [MGD_Divi5-Dev_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL) | `/divi` | WordPress und Divi 5: Animationen, Plugins, Child-Themes |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) holst du alle lokal installierten MGD-Skills auf den neuesten Stand.
<!-- MGD-RELATED:END -->

Alle MGD-Plugins für WordPress, Shopware, JTL und Shopify findest du im Katalog: [theme.michael-gahn.de/plugins](https://theme.michael-gahn.de/plugins).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Projekt steht unter der [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html). Den vollständigen Text enthält die Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->


## Lizenzwechsel und Dienste (Entwurf)

Bis Version 2.5.9: GPL (`LICENSE-GPL-bis-v2.5.9.txt`), diese Versionen bleiben GPL. Ab der nächsten Hauptversion (3.0.0) gilt der **MGD-Lizenzvertrag**: https://theme.michael-gahn.de/lizenzvertrag (ab Veröffentlichung). Kostenlose Nutzung bleibt möglich; keine Weitergabe/kein Weiterverkauf, Hinweise auf Michael Gahn DESIGN bleiben. Updates und Support mit Konto auf https://theme.michael-gahn.de und nur für unveränderte Installationen. Nach dem Update erscheint einmal ein Hinweis-Modal. _Entwurf, anwaltlich zu prüfen._
