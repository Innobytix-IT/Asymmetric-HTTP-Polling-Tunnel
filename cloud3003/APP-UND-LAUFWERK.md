# cloud3003 — App und Laufwerk

*Entwurf vom 30.12.2026. Status: Vorschlag, noch nicht umgesetzt.*

> ## Verhältnis zu cloud3000 — wichtig
>
> **`cloud3003` ist keine eigenständige Protokoll-Variante.** Es teilt
> sich Drahtebene, Umschlag-Schema und WebDAV-Transport-Code mit
> [`cloud3000/`](../cloud3000/). Was `cloud3003` ausmacht, ist nicht ein
> anderes Protokoll, sondern ein **anderes Produkt-Ziel**:
>
> > *Eine Familien-Cloud, die eine Person ohne Linux- oder Netzwerk-
> > Kenntnisse in unter zehn Minuten einrichten und danach nie wieder
> > anfassen muss.*
>
> Diese Zielsetzung führt zu vier konkreten Entscheidungen, die sich
> von `cloud3000/` unterscheiden:
>
> 1. **Agent mit grafischer Einrichtungs-Oberfläche**, nicht nur
>    `config.toml` von Hand. Erstlauf startet einen Wizard mit
>    Hoster-Dropdown, Zugangsdaten-Eingabe, automatischem Mount-Test
>    und Pairing-Token-Erzeugung für das erste Nutzergerät.
> 2. **Agent als Hintergrund-Daemon mit Autostart**, auf allen drei
>    Desktop-Betriebssystemen (systemd auf Linux, launchd auf macOS,
>    Autostart-Dienst auf Windows). Nach der Einrichtung läuft der
>    Agent dauerhaft; der Nutzer muss nichts aktiv starten.
> 3. **App bzw. Mini-App als primärer Client**, auf allen drei Desktop-
>    Betriebssystemen und mobil. Die App spricht WebDAV direkt (kein
>    OS-Mount nötig) und zeigt eine Datei-Oberfläche. Ein OS-Laufwerks-
>    Mount wird vom Agent-Wizard **zusätzlich** angeboten, als Bonus
>    für den schnellen Blick ins Transit-Verzeichnis; für den eigentlichen
>    Datentransfer (insbesondere Großdateien, siehe unten) ist die App
>    der zuverlässige Weg, weil OS-Mounts Betriebssystem-abhängige
>    Grenzen haben (siehe Abschnitt "Zum Explorer-Mount-Problem").
> 4. **Explizite TTL-Räumung** auf dem Rendezvous-Speicher
>    (`MAX_VERWEIL_3003 = 15 min`), damit ein kostenloser
>    E-Mail-Account nicht als Datei-Deponie vollläuft. Der Agent räumt
>    aktiv, nicht die Clients.
>
> Ein zusätzlicher kleiner Protokoll-Zusatz
> (`quittung_<marke>.json` als Fertig-Signal) ist rückwirkungsfrei zu
> `cloud3000/`, weil die TTL ohnehin greift.
>
> Dieser Zweig ist also eher eine **Produkt-Linie mit eigenem
> UX-Anspruch** als eine eigenständige Entwicklungslinie. Protokoll-
> Grundlagen, WebDAV-Client-Code, Noise-Modul und Agent-Kern bleiben
> gemeinsam mit `cloud3000/`. Was hinzukommt, ist die GUI-Schicht,
> die Mount-Automation und die Autostart-Integration pro
> Betriebssystem.
>
> Eine spätere Umbenennung zu `cloud3000/MOUNT-UND-APP.md` oder eine
> Verschmelzung der Code-Basen ist ausdrücklich offen und wird erwogen,
> sobald das Konzept an einem echten WebDAV-Account erprobt ist.

## Was dieser Zweig ist

`cloud3003/` ist ein **zusätzlicher Betriebsmodus** neben `cloud/` und
`cloud3000/`. Er baut auf der gleichen Protokoll-Grundlage (AHPT/1
gemäß [`AHPT-1-Spec.md`](../AHPT-1-Spec.md)) auf, nutzt aber ein anderes
Zugangsmuster: **der WebDAV-Speicher eines gewöhnlichen E-Mail-Kontos
wird als Rendezvous-Speicher genutzt, und die Konversation zwischen
Agent und Client läuft über Marker-Dateien in diesem Speicher** —
nicht über `relay.php` auf einem Webspace.

Die primäre Client-Komponente ist eine kleine App bzw. Mini-App, die
WebDAV direkt spricht und auf allen drei Desktop-Systemen wie auf iOS
und Android läuft. Zusätzlich — als Bonus und Sichtprüfungs-Hilfe —
bietet der Agent-Wizard an, den WebDAV-Account als Netzlaufwerk im
Betriebssystem einzubinden, so dass ein Nutzer das Transit-Verzeichnis
auch im Explorer, Finder oder Nautilus betrachten kann. Für den
eigentlichen Transfer ist aber die App der zuverlässige Weg (siehe
Abschnitt "Zum Explorer-Mount-Problem" für die Gründe).

Der WebDAV-Speicher bleibt in `cloud3003` ausschließlich **Durchgangs-
Puffer**. Dateien liegen dort nur so lange, bis sie zugestellt und
quittiert sind. Der eigentliche Datenbestand liegt unverändert zu
Hause auf dem Agent-Rechner.

## Abgrenzung zu den Nachbarn

| Zweig | Rendezvous | Transport-Modell | Primärer Client |
|---|---|---|---|
| [`cloud/`](../cloud/) | PHP-Webspace | Durchgangs-Puffer (TTL 120 s) | Portal / App |
| [`cloud3000/`](../cloud3000/) | mehrere Transporte, u. a. WebDAV | Durchgangs-Puffer je Vorgang (PUT + GET + DELETE); Räumung durch die Beteiligten | Portal / App / CLI |
| **`cloud3003/`** | WebDAV (und nur WebDAV) | **Durchgangs-Puffer mit expliziter Agent-TTL (15 min)** | **App bzw. Mini-App; OS-Dateibrowser-Mount als optionaler Bonus** |

Der echte Unterschied zu `cloud3000/` ist **nicht** die Lebensdauer der
Dateien am Rendezvous — auch `cloud3000/` benutzt WebDAV nur als
Durchgangs-Transport, legt Dateien pro Vorgang ab und löscht sie durch
die Beteiligten wieder weg. Der Unterschied ist die **UX-Schicht**:
grafischer Einrichtungs-Assistent, Hintergrund-Daemon mit Autostart,
explizite Räumungs-TTL im Agent (statt Beteiligten-Verantwortung), und
optionales OS-Mount-Angebot. Protokoll und WebDAV-Transport-Code sind
im Kern dieselben.

## Grundprinzip

Der WebDAV-Account wird vom Agenten und von allen Clients mit denselben
Zugangsdaten verwendet. Die Clients werden dem Agenten **im Chiffre-
Modus** per Pubkey-Zuordnung bekannt (wie in `cloud3000/`;
Familien- oder Vertrauensdomänen-Modell).

Im **Klartext-Modus** (`krypto="keine"`, siehe unten) gibt es keine
Pubkey-Signatur im JSON, und der Agent kann nicht kryptografisch
unterscheiden, welcher Client eine Anfrage geschrieben hat. Die
Authentifizierung ist dort allein das gemeinsame WebDAV-Konto: wer das
Konto-Passwort hat, darf Anfragen stellen. Für lesende Vorgänge
(`datei.hole`) innerhalb einer vertrauten Familie ist das akzeptabel;
schreibende Aktionen (`datei.lege`, `ordner.erstellen` usw.) **DÜRFEN**
im Klartext-Modus **nicht** angeboten werden — sie setzen den
Chiffre-Modus mit Pubkey-Identität voraus. Diese Regel ist aus
`cloud3000/` übernommen und bewusst strikter als in AHPT/1 §4.

Im eingebundenen Laufwerk liegt ein fester Unterordner, in dem die
Konversation stattfindet:

```
/<WebDAV-Root>/ahpt3003/
    anfrage_<marke>.json         ← vom Client geschrieben
    lieferung_<marke>.json       ← vom Agent geschrieben (Antwort oder Verzeichnisdatei bei Stückelung)
    lieferung_<marke>_<teil>_<disk>.json  ← Stücke, falls teile > 1, Format nach AHPT/1 §4.4.2
    quittung_<marke>.json        ← vom Client geschrieben; signalisiert "empfangen, löschen"
```

Alle Dateien sind AHPT/1-Umschläge mit JSON-Body. Stücke enthalten
Base64-kodierte Rohbyte-Blöcke in ihrer `nutzlast.inhalt` gemäß
[`AHPT-1-Spec.md` §4.4.2](../AHPT-1-Spec.md). Es gibt **keine** rohen
`.bin`-Stücke; der Nutzer sieht im Explorer also auch bei kleinen
Lieferungen eine `.json`-Datei, deren Inhalt erst von der App oder
einem Hilfsprogramm in die eigentliche Datei zurückverwandelt werden
muss (siehe Abschnitt "Zum Explorer-Mount-Problem" unten).

Alle Marken folgen der AHPT/1-Konvention (`^[0-9a-f]{32}$`,
128 Bit Entropie). Die `disk`-Hex-Komponente der Stück-Namen wird
gemäß [`AHPT-1-Spec.md` §4.4.4](../AHPT-1-Spec.md) berechnet, so dass
sich `cloud3003` die bereits in `AHPT/1` erarbeiteten Fallen
(`mod_speling`, ETag-Kollision — letzteres hier nicht relevant, weil
kein ETag-Polling, aber die Namens-Härtung schadet nicht) erspart.

## Betriebsmodi

### Zum Explorer-Mount-Problem (wichtige Einschränkung)

Ein eingebundener WebDAV-Mount zeigt im Explorer/Finder die
JSON-Dateien des Protokolls — nicht die darin verpackten PDF-, Foto-
oder Dokumenten-Dateien. Ein Doppelklick auf
`lieferung_a2b4...e8f0.json` öffnet den Standard-Editor mit JSON-
Text, nicht die enthaltene Rechnung. Der Mount-als-UI-Gedanke
funktioniert also **nur** mit einem kleinen Hilfsprogramm daneben:
entweder die vollwertige App oder ein Kommandozeilen-Werkzeug
(`ahpt3003-cli`), das die Anfrage-JSON schreibt und die Lieferung in
die eigentliche Datei zurückverwandelt.

Daraus folgt eine praktische Umgewichtung gegenüber dem ursprünglichen
Produkt-Entwurf: **die App ist auf allen drei Desktop-Systemen der
zuverlässige Primärweg**, nicht der reine Mount. Der Mount bleibt als
*Bonus* nützlich — man sieht, dass etwas in Transit ist, man kann
Dateien per Drag-and-Drop in einen Abholordner ziehen —, aber die
Produkt-Story "ein Doppelklick im Explorer liefert deine PDF" wird mit
AHPT-konformen JSON-Umschlägen allein nicht erfüllt.

**Alternative, falls das Mount-als-UI-Ziel unbedingt gehalten werden
soll:** der Agent könnte im Klartext-Modus die entpackte Zieldatei
zusätzlich in einem Abholordner (`eingang/`) direkt ablegen — dann aber
außerhalb des AHPT/1-Umschlag-Schemas. Das wäre eine protokollfremde
Bequemlichkeits-Erweiterung, die eigens als solche benannt und von der
Standard-Lieferung getrennt gehalten werden müsste. Die saubere
Alternative ist, die App als Pflicht-Komponente anzuerkennen.

### Modus 1: Desktop mit OS-Mount, ohne vollwertige App

Für Nutzer, die ein Kommandozeilen-Werkzeug akzeptieren. Der Nutzer
bindet den WebDAV-Account als Netzlaufwerk ein:

- **Windows:** *Dieser PC → Netzwerkadresse hinzufügen → `https://…`*
- **macOS:** *Finder → Gehe zu → Mit Server verbinden → `https://…`*
- **Linux:** `gvfs-mount` oder `davfs2` (Dateimanager-abhängig)

Im Laufwerk öffnet er `ahpt3003/` und schreibt eine `anfrage_<marke>.json`
mit folgendem Inhalt:

```json
{
  "v": 1,
  "marke": "7f3a1b9e4d2c6a8f0b1e3d5c7a9f2b4d",
  "teil": 0,
  "teile": 1,
  "krypto": "keine",
  "nutzlast": {
    "dienst": "datei",
    "aktion": "hole",
    "daten": { "pfad": "dokumente/steuer/2026-rechnung.pdf" }
  }
}
```

Das Aufsetzen der Marke und das Schreiben der JSON-Datei kann der Nutzer
mit einem Mini-Werkzeug erledigen (Rechtsklick-Menü-Erweiterung, Shell-
Skript, `curl`-Aufruf) — oder manuell mit einem Editor, wenn er das
akzeptiert. Für den produktiven Alltag ist letzteres mühsam; deshalb
entsteht im parallelen Entwicklungszweig ein kleines
**Kommandozeilen-Werkzeug `ahpt3003-cli`**, das die Marken-Erzeugung
und JSON-Formatierung übernimmt:

```
ahpt3003-cli hole dokumente/steuer/2026-rechnung.pdf
```

Der Agent zu Hause sieht die neue `anfrage_<marke>.json` beim nächsten
PROPFIND, verarbeitet sie (Handler `datei.hole`), legt die Antwort als
`lieferung_<marke>.json` (plus ggf. Stücke) ab. Der Nutzer-Client sieht
die Lieferung im Explorer, kopiert sie lokal, schreibt eine
`quittung_<marke>.json` zurück.

### Modus 2: Desktop mit OS-Mount und App

Wie Modus 1, zusätzlich läuft im Hintergrund die `cloud3003`-App und
leistet:

- **Push-Benachrichtigungen** über Betriebssystem-Notifications bei
  neuer Lieferung
- **Komfort-UI** für häufige Operationen (Rechtsklick „Als Anfrage
  senden“, Fortschrittsbalken bei großen Dateien)
- **Automatische Quittung**, sobald die Datei lokal gesichert ist
- **Automatische Spiegelung** ausgewählter Ordner im Modus „pull on
  interval“ (etwa: einmal pro Nacht alle Rechnungs-PDFs holen)

Die App ist hier **optional** — der Mount allein reicht für den
Basisbetrieb.

### Modus 3: Mobile, nur App

iOS und Android handhaben WebDAV-Mounts nicht so nahtlos wie Desktop-
Systeme. Hier spricht die App direkt mit dem WebDAV-Account (eigener
WebDAV-Client) und zeigt eine eigene Dateibrowser-Oberfläche. Push-
Benachrichtigung über die System-Push-Infrastruktur (APNS / Firebase),
wenn der Nutzer dem zustimmt — oder, datenschutzfreundlicher, über
periodisches Hintergrund-Polling (Android drosselt das; alle 15 min
funktioniert zuverlässig).

Die App übernimmt in diesem Modus beide Rollen gleichzeitig: Dateibrowser
(zeigt angeforderte Dateien) und Kommandozentrale (schreibt Anfragen,
quittiert Lieferungen).

## Die zwei Verschlüsselungsmodi

Pro Anfrage entscheidet der Client, ob der Transport im Klartext oder
verschlüsselt erfolgen soll. Dies ist **nicht** per Ordner konfiguriert,
weil die Dateien ja ohnehin nicht dauerhaft am WebDAV liegen — der
Entscheid ist pro Vorgang.

**Modus Klartext:**

- `anfrage_<marke>.json`, `lieferung_<marke>.*`, `quittung_<marke>.json`
  liegen im Klartext.
- Dateinamen sprechend, Inhalte normal im Explorer lesbar.
- Hoster sieht Inhalte während der Transit-Zeit.
- Für den Familien-Fall mit nicht-vertraulichen Dateien angemessen.

**Modus Chiffre:**

- Nutzlast wird mit Noise IK verschlüsselt, bevor sie in die JSON-Datei
  geschrieben wird (`krypto: "noise_ik"`).
- Dateinamen bleiben erhalten (für die Agent-Zuordnung), aber Inhalte
  sind Chiffre.
- Im Explorer sichtbar als unlesbare JSON-Dateien — über den Mount nicht
  komfortabel nutzbar.
- Nur die App kann in diesem Modus den Inhalt entschlüsseln.

Der Chiffre-Modus bricht den Mount-als-UI-Vorteil für den betreffenden
Vorgang — das ist der Preis für Vertraulichkeit vor dem Hoster. Die
pragmatische Empfehlung: Klartext für Alltags-Übergaben, Chiffre für
Dokumente, die der Hoster nicht sehen soll (Arztbriefe, Zeugnisse,
Steuerunterlagen).

Hinweis zur künftigen Spec: `krypto: "noise_ik"` ist in
[`AHPT-1-Spec.md`](../AHPT-1-Spec.md) **nicht** erlaubt (§4.1 verlangt
`krypto: "keine"`). Die Noise-Variante von `cloud3003/` entsteht
daher erst mit AHPT/2 oder bleibt als protokollfremde Erweiterung auf
`cloud3003/` beschränkt. Für die erste Umsetzung wird empfohlen, mit
**Modus Klartext** zu starten und den Chiffre-Modus bis AHPT/2 zu
vertagen.

## Lifecycle und Aufräum-Regeln (normativ)

Der WebDAV-Speicher ist **kein Lager, sondern ein Umschlagplatz**. Die
folgenden Regeln sind verbindlich:

### Agent-Pflichten

1. Der Agent liest `ahpt3003/` periodisch per PROPFIND, mit Mindestabstand
   `POLL_ABSTAND_3003 = 5 s`.
2. Für jede gefundene `anfrage_<marke>.json`: verarbeiten, Lieferung
   schreiben, Anfrage löschen. Reihenfolge: **erst Lieferung schreiben,
   dann Anfrage löschen** (atomar aus Sicht des Clients; kein Zustand, in
   dem weder Anfrage noch Lieferung sichtbar ist).
3. Für jede `quittung_<marke>.json`, die eintrifft: zugehörige
   `lieferung_<marke>.json` (plus alle Stücke) **sofort löschen**,
   anschließend die Quittung selbst löschen.
4. **TTL-Räumung:** Dateien, die älter als `MAX_VERWEIL_3003 = 15 min`
   sind, löscht der Agent bei seiner nächsten Räumungsrunde (mindestens
   alle 5 Minuten eine Räumungsrunde). Das gilt für alle drei Datei-
   Typen — insbesondere für Lieferungen, die nie quittiert wurden (Client
   abgestürzt, offline, Vorgang aufgegeben).
5. Bei Auffinden einer `anfrage_<marke>.json`, deren Zeitstempel älter
   als `MAX_VERWEIL_3003` ist: löschen ohne zu bearbeiten (verlassener
   Vorgang).

### Client-Pflichten

1. Der Client wählt seine `marke` zufällig, 128 Bit Entropie,
   konvention nach AHPT/1.
2. Nach erfolgreichem lokalen Speichern der Lieferung **MUSS** der Client
   eine `quittung_<marke>.json` schreiben.
3. Kommt binnen `WARTEZEIT_3003 = 10 min` keine Lieferung, **MUSS** der
   Client den Vorgang als fehlgeschlagen betrachten und die eigene
   Anfrage-Datei löschen (soweit sie noch existiert).
4. Der Client **DARF NICHT** fremde Marken (die eines anderen Clients)
   löschen.

### Zahlenübersicht

| Konstante | Wert | Bedeutung |
|---|---|---|
| `POLL_ABSTAND_3003` | 5 s | Mindestabstand Agent-PROPFIND auf `ahpt3003/` |
| `MAX_VERWEIL_3003` | 15 min **Inaktivitäts-TTL** | Vorgang wird geräumt, wenn seit dem letzten vom Agenten **beobachteten** Fortschritt 15 min vergangen sind (siehe Begründung unten). |
| `WARTEZEIT_3003` | 10 min | Client wartet höchstens so lange auf Lieferung |
| `RAEUMUNG_3003` | 5 min | Mindestabstand Agent-Räumungslauf |
| `GROSSDATEI_SCHWELLE_3003` | 1 MiB Rohdaten | Ab dieser Rohbyte-Grenze wechselt der Agent auf den Großdatei-Modus (siehe Abschnitt "Großdateien") |
| `GROSSDATEI_STUECK_3003` | 64 MiB Rohdaten | Stückgröße im Großdatei-Modus |
| `SLIDING_FENSTER_3003` | 8 Stücke | Höchstzahl gleichzeitig auf WebDAV liegender Stücke eines Großdatei-Vorgangs (= max. 512 MiB in Transit) |

Begründung **Inaktivitäts-TTL** statt starrer TTL: Ein Großdatei-Upload
(5 GB auf einer 50-Mbit/s-Leitung) dauert leicht 15–30 Minuten. Eine
starre 15-Minuten-Frist ab Vorgangsbeginn würde mitten im Transfer
greifen.

**Was der Agent als Fortschritt werten darf:**
Ein normaler WebDAV-Server (GMX, freenet) aktualisiert die
`getlastmodified`-Zeit einer Datei bei einem `GET` **nicht** — der
Agent kann also per PROPFIND nicht sehen, wann der Client zuletzt ein
Stück heruntergeladen hat. Die Inaktivitäts-TTL zählt deshalb je
Vorgang ab dem späteren von zwei Zeitpunkten, die der Agent direkt
beobachten kann:

1. dem letzten eigenen PUT (ein vom Agenten hochgeladenes Stück oder
   eine Manifest-Aktualisierung), oder
2. dem Eintreffen der letzten `quittung_<marke>_<teil>.json` des
   Clients (vom Agent im PROPFIND sichtbar).

Steht beides 15 Minuten still, gilt der Vorgang als aufgegeben und
wird geräumt. Reine Client-GETs ohne anschließende Quittung reichen
nicht — der Client **MUSS** periodisch Quittungen schreiben, damit
der Vorgang lebendig bleibt.

Begründung `MAX_VERWEIL_3003 = 15 min`: deutlich länger als AHPT/1-
Marken-TTL (120 s), weil Clients auch manuell arbeiten können. Trotzdem
kurz genug, dass ein freier GMX-Account (1 GB) oder vergleichbare
Kleinspeicher bei normaler Nutzung nicht vollläuft.

Rechenbeispiel Kleindateien: 10 Lieferungen je 20 MB in Transit = 200 MB
belegt. Nach 15 min Inaktivität alles weg.

Rechenbeispiel Großdatei: 5 GB in 64-MiB-Stücken = 80 Stücke; davon max.
`SLIDING_FENSTER_3003 = 8` gleichzeitig = 512 MiB Spitzenbelegung. Auf
einem 1-GB-Konto noch unter 50 % Füllung, auch während des Transfers.

**Obergrenze im aktuellen Entwurf:** Der Großdatei-Modus übernimmt das
AHPT/1-Feld `teile` mit seiner Obergrenze `MAX_TEILE = 256` (Spec §8).
Bei `GROSSDATEI_STUECK_3003 = 64 MiB` ergibt das eine Dateigröße von
**16 GiB pro Vorgang** (`256 × 64 MiB`). Für die meisten Haushalts-
Anwendungen (Foto-Sammlungen, Jahres-Backups kleinerer Systeme) reicht
das. Eine spätere Anhebung des `teile`-Limits speziell für den
Großdatei-Modus ist konzeptionell möglich (etwa `MAX_TEILE_3003 = 1024`
= 64 GiB oder `2048` = 128 GiB); sie wird hier bewusst nicht normiert,
weil 16 GiB derzeit die ehrlich zugesagte Obergrenze ist.

## Großdateien (ab ca. 1 MiB bis in den Gigabyte-Bereich)

Dieser Abschnitt beschreibt den Transfer von Dateien, deren Größe über
`GROSSDATEI_SCHWELLE_3003` liegt. Er ist der zweite Sonderfall neben
dem AHPT/1-konformen Standardfall für kleine Antworten.

### Warum ein zweites Verfahren nötig ist

AHPT/1 §4.4 stückelt in 48-KiB-Base64-Nutzlasten innerhalb von
JSON-Umschlägen (siehe [`AHPT-1-Spec.md` §4.4.2](../AHPT-1-Spec.md)).
Für kleine Antworten (bis zur 8-MiB-Gesamtgrenze der Spec) ist das
richtig dimensioniert. Für eine 5-GB-Lieferung wäre es ungeeignet:

- 5 GB roh × 4/3 Base64-Overhead = 6,67 GB in JSON-Strings
- Bei 48 KiB pro Stück ergeben sich über 100.000 Stücke
- JSON-Parsing eines 5-GB-Antwort-Baums würde Mobilgeräte überfordern
- Ein 1-GB-Freemail-Account könnte den ganzen Transfer gar nicht halten

Für solche Dateien führt `cloud3003` daher — als ausdrückliche,
protokollfremde Erweiterung gegenüber AHPT/1 — ein zweites
Übertragungs-Verfahren ein.

### Dateischema für Großdateien

```
/<WebDAV-Root>/ahpt3003/
    anfrage_<marke>.json             ← AHPT/1-Umschlag, wie gewohnt
    lieferung_<marke>.json           ← Manifest-Datei (siehe unten)
    lieferung_<marke>_<teil>_<disk>.bin  ← reine Binärstücke, kein JSON-Umschlag
    quittung_<marke>.json            ← wie gewohnt; trägt zusätzlich teil-Nummer bei Großdateien
```

Die **Manifest-Datei** `lieferung_<marke>.json` ist ein AHPT/1-Umschlag
mit erweiterter Nutzlast:

```json
{
  "v": 1,
  "marke": "a2b4...",
  "teil": 0,
  "teile": 80,
  "krypto": "keine",
  "nutzlast": {
    "gefunden": true,
    "titel": "backup-2026-12.tar.gz",
    "quelle": "dokumente/backup",
    "inhalt_typ": "application/octet-stream",
    "inhalt": "",
    "stuecke_binaer": [
      { "teil": 0, "datei": "lieferung_a2b4..._0_3f1a.bin", "bytes": 67108864 },
      { "teil": 1, "datei": "lieferung_a2b4..._1_8d02.bin", "bytes": 67108864 }
    ],
    "bytes_gesamt": 5368709120,
    "sha256_gesamt": "e3b0c4..."
  }
}
```

Unterschiede zur AHPT/1-Verzeichnisdatei (§4.4.1):

1. Feld `stuecke_binaer` statt `stuecke` — markiert das abweichende
   Format eindeutig.
2. `inhalt_typ` darf einen MIME-Typ tragen (hier
   `application/octet-stream`), nicht nur `"text"` oder `"base64"`.
3. Neues Feld `sha256_gesamt` zur Integritätsprüfung über die
   rekombinierte Datei. Im Großdatei-Modus **MUSS** der Client diesen
   Hash nach dem Zusammensetzen prüfen.
4. Die referenzierten Stück-Dateien sind **`.bin`**, nicht `.json`, und
   enthalten den Rohblock **ohne** Umschlag und **ohne** Base64.

Die `disk`-Hex-Komponente der Stück-Namen wird wie in AHPT/1 §4.4.4
berechnet (`sha256(marke || "|" || teil)` → erste 4 Hex).

### Sliding-Window-Protokoll

Der Agent hält höchstens `SLIDING_FENSTER_3003 = 8` Stücke gleichzeitig
auf dem WebDAV-Speicher. Ablauf:

1. Agent erzeugt das Manifest mit allen `teile` Einträgen und lädt es
   hoch (zuerst das Manifest, damit der Client die Gesamtsicht hat).
2. Agent lädt Stücke `0..7` hoch.
3. Client beginnt mit Herunterladen von Stück `0`, sobald es sichtbar
   ist.
4. Nach erfolgreichem Download schreibt der Client eine Quittungs-Datei
   `quittung_<marke>_<teil>.json` (mit `teil=0`).
5. Agent sieht die Quittung, löscht Stück `0` und lädt Stück `8` nach.
6. Wiederholung bis `teile - 1`.
7. Nach dem letzten Stück und seiner Quittung: Agent löscht Manifest
   und Vorgangs-Reste, Client prüft `sha256_gesamt`.

Nebeneffekt des Sliding-Windows: der Client kann mit dem Download
beginnen, sobald Stück `0` sichtbar ist — nicht erst nach Ende des
Komplett-Uploads. Bei einem 5-GB-Transfer über 20 Mbit/s spart das die
15–30 Minuten Wartezeit, die ein einteiliger Upload verursachen würde.

### Verschlüsselung im Großdatei-Modus (optional, AHPT/2)

Im Chiffre-Modus wird jedes Binärstück **vor** dem Upload mit einer
AEAD-Chiffre (AES-GCM oder ChaCha20-Poly1305) aus einem aus der
Noise-Sitzung abgeleiteten Schlüssel verschlüsselt. Nonce pro Stück
ist die `teil`-Nummer, codiert gemäß der Chiffre-Konvention. Der
`sha256_gesamt` bezieht sich auf die Klartext-Datei.

Dieser Modus kommt frühestens mit AHPT/2 (Noise IK normativ) in die
Spec. Für den Start bleibt der Großdatei-Modus im Klartext-Modus
nutzbar — mit allen in dieser Datei bereits genannten Einschränkungen
(Hoster sieht Inhalte, Klartext nur für Lesevorgänge).

### Mount-Nutzbarkeit bei Großdateien

Der OS-Mount **kann Großdateien nicht sinnvoll transportieren**:

- Windows-WebClient: hartes 32-Bit-Limit bei ~4 GiB, zusätzliches
  Default-Limit 50 MB.
- macOS Finder und Linux GVFS: oft Timeout bei großen Single-PUTs.

Daraus folgt eine harte Regel: **Großdatei-Vorgänge gehen ausschließlich
über die App bzw. das CLI**, nicht über einen OS-Mount. Der Mount kann
die Manifest-Datei sichtbar machen (Hinweis "Transfer läuft"); die
Binärstücke erscheinen als `.bin`-Dateien, die im Explorer sichtbar,
aber nicht sinnvoll anklickbar sind (siehe Abschnitt "Robustheits-Regeln
für den Agent": die strikte Namensprüfung sorgt agent-seitig dafür, dass
nichts verwechselt wird).

## Konkurrenz zwischen Clients

Mehrere Clients im selben Haushalt greifen auf denselben
`ahpt3003/`-Ordner zu. Konflikte entstehen, wenn zwei Clients
gleichzeitig ähnliche Marken erzeugen (praktisch ausgeschlossen bei
128 Bit Entropie) oder sich gegenseitig stören.

**Regeln:**

- Jede Marke gehört genau einem Client. Der Agent speichert sich
  (Pubkey → Marken)-Zuordnung im Arbeitsspeicher, solange die Marke
  aktiv ist.
- Ein Client **DARF** nur Lieferungen zu eigenen Marken quittieren und
  löschen. Zuordnung über die lokale Marken-Liste des Clients.
- PROPFIND ist für alle authentifizierten Clients sichtbar. Metadaten
  (welche Marken gerade offen sind, Datei-Größen, Zeitstempel) sind
  damit im Vertrauenskreis bekannt. Das ist für Familien- und Haushalts-
  Nutzung akzeptabel (siehe `cloud3000/SICHERHEIT.md`).

## Was `cloud3003` nicht leistet

- **Keine dauerhafte Datei-Spiegelung.** Weder `cloud3003/` noch
  `cloud3000/` sind Dropbox-Ersatz; beide bewegen Dateien nur bei
  konkretem Bedarf. Wer permanente Spiegelung auf mehreren Geräten
  sucht, braucht dafür ein anderes Werkzeug (Syncthing, Nextcloud,
  echtes Dropbox).
- **Keine Freigabe an externe Dritte.** Der WebDAV-Account ist
  familien-/haushalts-intern. Freigabe-Links an Fremde gibt es nicht;
  dafür ist `cloud/` mit Portal besser geeignet.
- **Keine Echtzeit-Push-Nachrichten.** Push an die App geht über die
  System-Push-Infrastruktur und ist kein Protokoll-Feature.
- **Keine Mehrbenutzer-ACL auf Datei-Ebene.** Alle Clients am selben
  WebDAV-Account sind gleichberechtigt. Berechtigungen prüft der Agent
  anhand des aufrufenden Pubkey im verschlüsselten Payload, falls
  Modus Chiffre genutzt wird.

## Produkt-Ziel: niedrigste mögliche UX-Hürde

Das Zielbild von `cloud3003` ist konkret: **eine Person ohne Linux-,
Netzwerk- oder Server-Kenntnisse kann die eigene Familien-Cloud in
unter zehn Minuten einrichten und benutzen.** Die bisherigen AHPT-
Zweige haben diesen Anspruch nicht; sie richten sich an Nutzer, die
`config.toml` lesen und FTP bedienen können. `cloud3003` ist der
Versuch, dieselbe Technik für einen breiteren Nutzerkreis
anschlussfähig zu machen.

Daraus ergeben sich konkrete Komponenten-Anforderungen, die in den
anderen Zweigen bisher nicht existieren oder nur rudimentär angelegt
sind.

### Agent-GUI (Desktop, alle drei OS)

Beim ersten Start öffnet sich ein grafisches Fenster mit einem
Setup-Assistenten. Die Schritte sind:

1. **Willkommen und Kurzbeschreibung** — ein Absatz Erklärung, was
   `cloud3003` ist und was im nächsten Schritt passiert.
2. **Hoster-Wahl** — Dropdown mit vorgetesteten Anbietern (GMX, WEB.DE,
   freenet, Strato HiDrive, "Anderer Anbieter…"). Die Profile sind im
   Programm vorverdrahtet, so dass der Nutzer nur E-Mail-Adresse und
   anwendungsspezifisches Passwort eingibt. Für "Anderer Anbieter"
   erscheinen Felder für Server-URL und Zugangsdaten.
   
   **Hinweis im Wizard:** Der Nutzer wird ausdrücklich ermutigt, für
   `cloud3003` ein **separates, leeres Mail-/WebDAV-Konto** anzulegen,
   nicht das private Haupt-Postfach zu verwenden. Grund: der
   Pairing-QR-Code überträgt das WebDAV-Passwort an alle Client-Geräte;
   bei Verlust eines Geräts ist das Konto betroffen. Ein dediziertes
   Nebenkonto schützt das Haupt-Postfach und erlaubt eine saubere
   Trennung von privaten Mails und Familien-Cloud-Verkehr.
3. **Verbindungstest** — der Agent probiert PROPFIND, PUT und DELETE
   auf dem Zielkonto und zeigt entweder ✓ oder eine verständliche
   Fehlermeldung mit Lösungsvorschlägen.
4. **Mount-Angebot** — der Agent fragt, ob er das WebDAV-Konto gleich
   als Netzlaufwerk einbinden soll. Nach Zustimmung führt er die
   OS-spezifische Mount-Operation automatisch aus (siehe unten).
5. **Pairing-Token-Ausgabe** — der Agent zeigt einen QR-Code und einen
   Text-Token (`ahpt://pair#…`), den der Nutzer an die erste
   Client-App (Smartphone) weitergibt. Weitere Geräte werden später per
   zweitem Token eingeladen.
6. **Autostart-Einrichtung** — der Agent trägt sich im
   Betriebssystem-Autostart ein, damit er nach dem nächsten Boot
   automatisch im Hintergrund läuft.
7. **Fertig** — der Wizard schließt sich, ein Tray- bzw. Menüleisten-
   Icon zeigt den laufenden Agent und erlaubt Kontextmenü-Aktionen
   (Status, Protokoll ansehen, Pairing-Token für weiteres Gerät
   erzeugen, Agent beenden).

### Autostart und Hintergrund-Betrieb (OS-spezifisch)

| Betriebssystem | Autostart-Mechanismus | Hintergrund-Icon |
|---|---|---|
| Linux (systemd-basiert) | systemd `--user`-Service, aktiviert per `systemctl --user enable` | Tray-Icon über libappindicator (Ubuntu, Fedora) oder XDG-StatusNotifier |
| macOS | `launchd` Plist in `~/Library/LaunchAgents/` | Menüleisten-Icon (NSStatusItem) |
| Windows | Autostart-Eintrag in `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` oder Task Scheduler | Tray-Icon (NotifyIcon) |

Der Agent läuft **als Nutzerprozess**, nicht als System-Dienst — das
spart Administrator-Rechte bei der Installation und passt zum
Familien-Vertrauensmodell.

### WebDAV-Mount-Automation (OS-spezifisch)

| Betriebssystem | Mount-Werkzeug | Besonderheiten |
|---|---|---|
| Linux | `davfs2` oder GVFS (`gio mount`) | GVFS ist in GNOME/KDE voreingestellt und braucht keinen Root; davfs2 ist zuverlässiger, aber verlangt `sudo` beim Mount |
| macOS | AppleScript-Aufruf von `mount_webdav` oder `tell application "Finder" to mount volume` | funktioniert als Nutzer, Finder zeigt das Volume automatisch |
| Windows | `net use <Laufwerk>: \\<server>@SSL@DavWWWRoot\<pfad>` (nutzt WebClient-Dienst) | **in der Praxis zickig:** der WebClient-Dienst steht häufig auf "Manuell / gestoppt" und erfordert für den Start Administrator-Rechte; es existiert ein Standard-Limit von ca. 50 MB je Datei (`FileSizeLimitInBytes` in der Registry, Änderung ebenfalls Admin-pflichtig); der Explorer cached aggressiv. **Konsequenz:** Auf Windows ist die direkte WebDAV-App (Modus 2/3) der zuverlässigere Standardweg; der OS-Mount ist nur Zusatzangebot. |

Der Agent führt die passende Operation beim Setup aus und dokumentiert
die Rückgabe. Scheitert der Mount automatisiert (häufig auf Windows),
zeigt die GUI eine Anleitung, wie der Nutzer ihn von Hand nachträgt
(mit kopierbarem Befehl) — und empfiehlt gleichzeitig, mit der App statt
dem Mount zu arbeiten.

### Robustheits-Regeln für den Agent (OS-Schmutz)

OS-Mounts erzeugen Datei-Artefakte, die der Agent **nicht** als
AHPT-Nachrichten fehldeuten darf:

- macOS legt `.DS_Store` und `._*`-AppleDouble-Dateien an.
- Windows legt `desktop.ini` und `Thumbs.db` an.
- Linux-Dateimanager erzeugen je nach Umgebung `.hidden` oder
  `.directory`.

Daraus folgen zwei verbindliche Regeln:

1. **Strikte Namensprüfung beim PROPFIND.** Der Agent **MUSS** jede
   Datei im `ahpt3003/`-Ordner ignorieren, deren Name nicht einem der
   folgenden Muster entspricht:
   - `^(anfrage|lieferung|quittung)_[0-9a-f]{32}\.json$` — Standard-Umschläge
   - `^lieferung_[0-9a-f]{32}_[0-9]+_[0-9a-f]{4}\.json$` — AHPT/1-Stücke
   - `^lieferung_[0-9a-f]{32}_[0-9]+_[0-9a-f]{4}\.bin$` — Großdatei-Binärstücke (§Großdateien)
   - `^quittung_[0-9a-f]{32}_[0-9]+\.json$` — Stück-Quittung im Sliding-Window
2. **Atomare Schreibreihenfolge für Lieferungen.** Der Agent **MUSS**
   Lieferungen zunächst unter einem `.tmp`-Namen (z. B.
   `lieferung_<marke>.json.tmp`) schreiben und erst nach vollständigem
   Schreiben per WebDAV-MOVE auf den Zielnamen umbenennen. Damit kann
   ein OS-Mount niemals eine halbfertige Datei lesen und als Lieferung
   interpretieren.

### Client-App (Mobile)

Die App ist eine angepasste Variante der bestehenden `cloud/`-App und
unterscheidet sich von ihr in genau zwei Punkten:

1. **Einrichtung über Pairing-Token.** Der Nutzer tippt in der App
   "Mit Agent verbinden", scannt den QR-Code vom Agent-Wizard, und die
   App übernimmt automatisch Relay-URL (bei `cloud3003/`: WebDAV-URL),
   Zugangsdaten und Noise-Schlüsselpaar. Keine manuelle Konfiguration.
2. **Dateibrowser als Haupt-Oberfläche** (statt der bisherigen
   Nachrichten-Ansicht). Der Nutzer sieht Ordner und Dateien, tippt,
   bekommt Lieferungen, kann Fotos hochladen. Push-Benachrichtigung
   bei neuer Datei vom Agent, wenn erlaubt.

Beide Anpassungen sind inkrementell — der bestehende Noise-IK- und
Transport-Code bleibt, nur die obere Hälfte der App wird neu
geschrieben.

### Was das Produkt-Ziel ausdrücklich nicht ist

- **Keine App-Store-Pflicht für den Desktop-Agent.** Die Installation
  läuft über eine portable Datei (z. B. `.AppImage` auf Linux, `.dmg`
  auf macOS, `.exe` auf Windows), die vom GitHub-Release-Bereich
  heruntergeladen wird. Niemand muss ein Konto bei Apple, Microsoft
  oder Google haben, um `cloud3003` zu benutzen.
- **Keine Telemetrie, keine Fehler-Phone-Home.** Was lokal passiert,
  bleibt lokal. Der Agent protokolliert in eine lokale Log-Datei; der
  Nutzer kann sie bei Bedarf selbst einsehen und einsenden.
- **Keine Pflicht-Updates.** Der Agent prüft auf Wunsch nach neuen
  Versionen (opt-in beim Setup); automatisches Hintergrund-Update gibt
  es nicht.

## Offene Punkte

- **Chiffre-Modus und AHPT/1-Konformität:** Noise IK ist in AHPT/1
  nicht vorgesehen. Entweder `cloud3003` wartet auf AHPT/2, oder der
  Chiffre-Modus wird als protokollfremde Erweiterung in `cloud3003/`
  gesondert spezifiziert.
- **`ahpt3003-cli` als kleines Werkzeug:** noch zu bauen (einige
  hundert Zeilen Python).
- **App-Erweiterung:** die bestehende `cloud/`-App muss um WebDAV-Client
  und Marker-Datei-Konversation ergänzt werden. Umfang schätzbar, aber
  nicht trivial — der bestehende Noise-IK-Code bleibt für Modus Chiffre
  erhalten.
- **Betriebssystem-Spezifika des WebDAV-Mounts:** Windows cached
  aggressiv (Nutzer müssen eventuell F5 im Explorer drücken, bis eine
  neue Lieferung sichtbar wird), macOS ist pflegeleichter, Linux hängt
  vom Dateimanager ab. Diese Reibungen sollten als Troubleshooting-
  Abschnitt in eine spätere `cloud3003/BETRIEB.md` einfließen.
- **Messungen:** `cloud3003` ist noch nicht gegen einen echten WebDAV-
  Account gemessen. Die Reaktionszeiten (PROPFIND-Intervall + Transfer)
  sind nur geschätzt.

## Verhältnis zur AHPT/1-Spec

`cloud3003` ist eine **Betriebsvariante**, keine Protokoll-Variante. Die
Drahtebene der `anfrage_<marke>.json` und `lieferung_<marke>.json`-
Dateien folgt dem Umschlag- und Nutzlast-Schema aus
[`AHPT-1-Spec.md` §4](../AHPT-1-Spec.md). Was in AHPT/1 `relay.php?action=frage`
leistet, macht in `cloud3003` ein `PUT anfrage_<marke>.json`. Was
`?action=antwort` macht, ist ein `PUT lieferung_<marke>.json`. Die
semantischen Rollen sind identisch.

Vier protokoll-nahe Erweiterungen gegenüber AHPT/1 sind spezifisch für
`cloud3003`:

1. **`quittung_<marke>.json`** als Löschsignal des Clients an den Agent.
   In AHPT/1 übernimmt der Vermittler die Räumung selbst nach TTL; hier
   gibt der Client ein explizites Fertig-Signal, weil er näher am Inhalt
   ist als ein PHP-Skript.
2. **Mehrere parallele Marken pro Client.** AHPT/1 erlaubt bereits
   `MAX_JE_IP = 20` offene Marken pro Absender (§8); `cloud3003`
   übernimmt diese Zahl sinngemäß als Obergrenze pro Client-Pubkey.
   Das ist keine Erweiterung gegenüber AHPT/1, sondern eine
   Konkretisierung der dort bereits vorgesehenen Grenzen auf das
   Client-Identitätsmodell von `cloud3000/`-/`cloud3003/`.
3. **Großdatei-Modus mit Binärstücken, Manifest und Sliding-Window**
   (siehe Abschnitt "Großdateien"). Dies ist eine **echte Abweichung**
   von AHPT/1 §4.4.2 und wird nur innerhalb von `cloud3003/`
   verwendet. Begründung: der Base64-in-JSON-Modus skaliert nicht auf
   Gigabyte-Transfers. Der Modus wird ausschließlich oberhalb von
   `GROSSDATEI_SCHWELLE_3003 = 1 MiB` eingesetzt; kleine Antworten
   bleiben AHPT/1-konform. Diese Trennung ist absichtlich: die
   AHPT/1-Konformität des Standardfalls bleibt erhalten, der
   Großdatei-Modus ist eine klar benannte Produkt-Erweiterung.
4. **Inaktivitäts-TTL statt starrer TTL** (§Lifecycle). AHPT/1-Vermittler
   räumen nach `MARKE_TTL` ab Vorgangsstart; `cloud3003` zählt die TTL
   ab dem letzten Zugriff, damit langlaufende Großdatei-Transfers nicht
   mittendrin abgebrochen werden.

Diese vier Erweiterungen sind **rückwirkungsfrei zur AHPT/1-Spec**: sie
finden in einem eigenen Dateinamensraum (`ahpt3003/`) statt, verwenden
keine `action=…`-Werte eines AHPT/1-Vermittlers und beeinflussen weder
die Umschlag-Struktur (§4.1) noch die Konformitätskriterien (§12) der
Spezifikation. Ein AHPT/1-Vermittler muss `cloud3003` nicht
unterstützen; ein `cloud3003`-Agent wird gegen eine AHPT/1-Testsuite
auf dem Standardfall (Kleindateien, keine Quittungen, starre TTL) nicht
getestet, weil er dort nicht spielt — AHPT/1-Vermittler und
`cloud3003`-WebDAV-Transport sind zwei verschiedene Deployment-Welten,
die sich nur die Drahtebene der Umschläge teilen.

---

*Ende Entwurf `cloud3003/APP-UND-LAUFWERK.md` vom 30.12.2026.*
