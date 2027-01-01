# AHPT/1 — Asymmetrischer HTTP-Polling-Tunnel, Fassung 1

**Status:** Freigabefassung (mehrere Pruefdurchgaenge am 29.12.2026, gegengelesen mit einem KI-Modell; kein unabhaengiges menschliches Audit). Eine Implementierung produktiv (`Innobytix-IT/Ilija-OS`, Komponente `vendor/ahpt`); das cloud-Profil zusaetzlich in `Innobytix-IT/ha-ahpt` (Home-Assistant-Integration, fruehe Testphase).
**Dokumentfassung:** 1.0.1.
**Freigabedatum:** 29.12.2026 (1.0); 29.12.2026 (1.0.1, nur redaktionell).
**Autor:** Manuel Person, InnoBytix-IT. Kontakt über das Projekt-Repository.
**Lizenz dieses Dokuments:** CC BY 4.0. Implementierungen dürfen jede Lizenz wählen; als "AHPT/1-konform" dürfen sie sich bezeichnen, wenn sie diese Spezifikation vollständig erfüllen (§12).
**Vorarbeiten:** OWLP (Eulennetzwerk, 2024–2026) im selben Hause.

## 0. Vorbemerkung

Dieses Dokument spezifiziert die **Drahtebene** des asymmetrischen HTTP-Polling-Tunnels in der Fassung 1 (`v=1`). Es ist implementierungsneutral; es verweist nirgendwo auf eine konkrete Programmiersprache, ein Betriebssystem oder einen Webspace-Anbieter.

Nicht Gegenstand dieses Dokuments: Verschlüsselung über die Drahtebene hinaus (vorgesehen für AHPT/2), Benutzer-/Ordnerverwaltung (Gegenstand von Aufsätzen wie `cloud3000`), Mobil- und Browser-Clients, Portal-Oberflächen.

### 0.1 Schlüsselwörter

Dieses Dokument nutzt die Schlüsselwörter **MUSS**, **DARF NICHT**, **SOLLTE**, **SOLLTE NICHT**, **DARF**, **KANN** gemäß RFC 2119 und RFC 8174:

- **MUSS** / **DARF NICHT**: zwingende Vorgabe. Eine Verletzung macht die Implementierung nicht konform.
- **SOLLTE** / **SOLLTE NICHT**: starke Empfehlung. Begründete Abweichung ist zulässig, muss aber nachvollziehbar sein.
- **DARF** / **KANN**: Wahlfreiheit. Beide Varianten sind konform.

### 0.2 Kodierung

- JSON-Nachrichten: UTF-8 ohne Byte-Order-Mark, nach RFC 8259.
- Base64: Standard-Alphabet nach RFC 4648 Abschnitt 4, Padding verpflichtend. Base64 wird pro Stück oder pro Antwort einzeln angewendet (siehe §4.4.3), nie über Stückgrenzen hinweg.
- Zeitstempel: ISO 8601 in UTC mit Sekunden-Genauigkeit und abschließendem `Z`. Beispiel: `2026-12-29T14:21:08Z`.
- Hex-Zeichen: Kleinbuchstaben (`0–9`, `a–f`). Großbuchstaben sind nicht konform.
- "Zeichen" (in Längenangaben) bezeichnet Unicode-Codepoints, nicht UTF-8-Bytes.

## 1. Einführung

AHPT/1 erlaubt es einem Heim-Dienst (**Agent**), Anfragen aus dem öffentlichen Internet zu beantworten, ohne eingehende Verbindungen anzunehmen. Alle Beteiligten bauen ausschließlich **ausgehende** Verbindungen auf. Als gemeinsamer Treffpunkt dient ein Webspace mit einer kleinen, zustandslosen PHP-Komponente (dem **Vermittler**) und ansonsten statischen Dateien.

Die zentrale Eigenschaft:

> *Was geschehen kann, wird nur zu Hause festgelegt; von außen kommt nur die Auswahl.*

Der Vermittler ist **inhaltsblind**: er kennt keine Dienstkennungen, keine Pfade, keine Kommandos.

## 2. Terminologie

- **Besucher** (visitor): Teilnehmer, der eine Frage stellt und eine Antwort entgegennimmt.
- **Vermittler** (relay): PHP-Komponente auf einem öffentlich erreichbaren Webspace plus deren Verzeichnis.
- **Agent**: Prozess auf dem Heim-Rechner, der ausgehende Verbindungen zum Vermittler aufbaut.
- **Marke** (`marke`): 32 Kleinbuchstaben-Hexziffern aus einer Zufallsquelle mit ≥128 Bit Entropie.
- **Vorgang**: Paar aus einer Frage und ihrer Antwort, zusammengehalten durch dieselbe Marke.
- **Stück**: Teil einer gestückelten Antwort (`antwort_<marke>_<teil>_<disk>.json`).
- **Verzeichnisdatei**: `antwort_<marke>.json` einer gestückelten Antwort.
- **Geheimnis**: Zeichenkette, mit der der Agent sich gegenüber dem Vermittler ausweist.

## 3. Rollen und Vertrauensmodell

### 3.1 Vertrauensannahmen

- Der **Agent** ist vertrauenswürdig. Er allein entscheidet, welche Dienste bedient werden.
- Der **Vermittler** ist teilweise vertrauenswürdig. Er sieht alle Chiffren und Metadaten, kann aber den fachlichen Inhalt nicht deuten.
- Der **Besucher** ist nicht vertrauenswürdig. Er darf keine Datei abrufen oder schreiben, die der Vermittler nicht freigegeben hat.

### 3.2 Was AHPT/1 nicht schützt

- Inhalts-Vertraulichkeit gegenüber dem Vermittler (`v=1` sendet Klartext).
- Metadaten (Marken, Zeitstempel, Paketgrößen) gegenüber Dritten.
- Verfügbarkeit gegenüber Hoster-Ausfällen.

AHPT/2 adressiert Punkt 1 durch Noise IK.

## 4. Nachrichtenformat

Alle Nachrichten sind JSON-Objekte nach §0.2.

### 4.1 Umschlag (allgemein)

Ein vollständiger AHPT/1-Umschlag:

| Feld       | Typ      | Pflicht | Beschreibung                                                                 |
|------------|----------|---------|------------------------------------------------------------------------------|
| `v`        | Ganzzahl | ja      | Muss `1` sein.                                                               |
| `marke`    | String   | ja      | `^[0-9a-f]{32}$`.                                                            |
| `teil`     | Ganzzahl | ja      | `0 <= teil < teile`.                                                         |
| `teile`    | Ganzzahl | ja      | `1 <= teile <= MAX_TEILE`.                                                   |
| `krypto`   | String   | ja      | Muss `"keine"` sein.                                                         |
| `nutzlast` | Objekt   | ja      | Fachliche Inhalte, siehe §4.2–§4.4.                                          |

**Ausnahme:** Bei der Nachricht `action=frage` (§6.2) sendet der Besucher ausschließlich `v`, `krypto` und `nutzlast`. Die Felder `marke`, `teil`, `teile` **MÜSSEN** fehlen. Sendet der Besucher sie trotzdem, **MUSS** der Vermittler mit HTTP 400 ablehnen. Der Vermittler erzeugt die Marke und beantwortet den POST mit ihr (§6.2).

In allen anderen Nachrichten (Frage-Datei nach Zuweisung, Stück, Verzeichnisdatei, Einzelantwort) **MÜSSEN** alle sechs Felder gesetzt sein.

**Vorwärts-Kompatibilitätsregel (Umschlag):** Felder im Umschlag, die über die obige Liste hinausgehen, **MÜSSEN** zur Ablehnung der Nachricht führen (Umschlagfelder ändern die Transportsemantik).

**Vorwärts-Kompatibilitätsregel (Nutzlast):** Felder in `nutzlast`, die über die in §4.2–§4.4 genannten hinausgehen (einschließlich `stuecke` und `bytes_gesamt` in der Verzeichnisdatei), **MÜSSEN** von Empfängern ignoriert werden, ohne die Nachricht zu entwerten.

### 4.2 Frage-Nutzlast

| Feld     | Typ    | Pflicht | Beschreibung                                                               |
|----------|--------|---------|----------------------------------------------------------------------------|
| `dienst` | String | ja      | `^[a-z][a-z0-9_]{0,31}$`.                                                  |
| `aktion` | String | ja      | `^[a-z][a-z0-9_]{0,31}$`.                                                  |
| `daten`  | Objekt | ja      | Handler-spezifische Parameter, vom Vermittler nur auf Größe geprüft.     |

### 4.3 Antwort-Nutzlast (ungestückelt)

Gilt für ungestückelte Antworten (`teile=1`):

| Feld          | Typ     | Pflicht | Beschreibung                                                                   |
|---------------|---------|---------|--------------------------------------------------------------------------------|
| `gefunden`    | Boolean | ja      | `false` ≠ Fehler.                                                              |
| `titel`       | String  | ja      | Entschärft gemäß §10.4. Länge ≤ `MAX_TITEL`.                                  |
| `quelle`      | String  | ja      | Entschärft gemäß §10.4. Länge ≤ `MAX_QUELLE`.                                 |
| `inhalt_typ`  | String  | ja      | Genau `"text"` oder `"base64"`.                                                |
| `inhalt`      | String  | ja      | Bei `"text"`: UTF-8-Text. Bei `"base64"`: Base64 nach §0.2.                     |

### 4.4 Stückelung

Wenn die **gemessene Byte-Länge** von `inhalt` den Grenzwert `MAX_INHALT_UNGESTUECKELT` (§8) überschreitet, **MUSS** die Antwort gestückelt werden. Die Messung erfolgt:

- bei `inhalt_typ="text"`: an der UTF-8-Byte-Kodierung des Textes (nicht an der Zahl der Unicode-Codepoints);
- bei `inhalt_typ="base64"`: an der Länge der Base64-Zeichenkette selbst.

**Zusätzliche Stückelungs-Pflicht bei JSON-Overhead.** Auch wenn `inhalt` unter `MAX_INHALT_UNGESTUECKELT` liegt, **MUSS** gestückelt werden, falls die vollständig serialisierte JSON-Einzelantwort (Umschlag + Nutzlast) `MAX_ANTWORT` überschreiten würde. Dieser Fall tritt bei `inhalt_typ="text"` mit vielen JSON-escape-pflichtigen Zeichen (Anführungszeichen, Backslash, Zeilenumbrüche, Steuerzeichen wie `\u0001`, die 6 Bytes JSON pro UTF-8-Byte benötigen) oder bei sehr langen `titel`/`quelle` auf. Der Agent **MUSS** die JSON-Länge vor dem Einreichen prüfen.

#### 4.4.1 Verzeichnisdatei

Die Verzeichnisdatei `antwort_<marke>.json` hat denselben Umschlag wie eine Antwort, mit `teil=0`, `teile=<N>` (`N >= 2`). Ihre Nutzlast trägt den **ursprünglichen** `inhalt_typ` (den der rekombinierten Antwort), ein **leeres** `inhalt`-Feld, sowie das Feld `stuecke`:

```json
{
  "v": 1,
  "marke": "<marke>",
  "teil": 0,
  "teile": <N>,
  "krypto": "keine",
  "nutzlast": {
    "gefunden": true,
    "titel": "<text>",
    "quelle": "<text>",
    "inhalt_typ": "text" | "base64",
    "inhalt": "",
    "stuecke": [
      { "teil": 0, "datei": "antwort_<marke>_0_<disk0>.json", "bytes": <b0> },
      { "teil": 1, "datei": "antwort_<marke>_1_<disk1>.json", "bytes": <b1> }
    ],
    "bytes_gesamt": <summe>
  }
}
```

- `inhalt_typ` sagt, welches Format nach dem Zusammensetzen (§4.4.3) herauskommt.
- `bytes` je Stück und `bytes_gesamt` sind **Rohbyte-Längen vor Base64-Kodierung**. Sie summieren sich exakt zu `bytes_gesamt`.
- `stuecke` **MUSS** aufsteigend nach `teil` sortiert sein, mit `teil` von `0` bis `teile - 1` lückenlos. Damit sind `stuecke[k].teil == k` und `bytes[k]` eindeutig über die Position erreichbar.

#### 4.4.2 Stück-Nachricht

Jedes Stück `antwort_<marke>_<teil>_<disk>.json` ist eine vollständige AHPT/1-Nachricht mit eigenem Umschlag. Seine Nutzlast ist minimal:

```json
{
  "v": 1,
  "marke": "<marke>",
  "teil": <k>,
  "teile": <N>,
  "krypto": "keine",
  "nutzlast": {
    "inhalt_typ": "base64",
    "inhalt": "<base64 dieses Stück-Rohblocks>"
  }
}
```

- Stück-Nutzlast hat **ausschließlich** `inhalt_typ` und `inhalt`. `gefunden`, `titel`, `quelle` sind **nicht** gesetzt (sie stehen nur in der Verzeichnisdatei).
- `inhalt_typ` im Stück **MUSS** `"base64"` sein, unabhängig vom ursprünglichen `inhalt_typ`. Grund: das Stück transportiert einen Rohbyte-Block, der nur nach vollständiger Rekombination den ursprünglichen Typ ergibt.
- `inhalt` ist ein **gültiges, eigenständiges Base64** mit Padding — jedes Stück für sich korrekt dekodierbar.

#### 4.4.3 Chunking-Verfahren (normativ)

Der Agent berechnet die Rohbytes der Antwort:

- Bei `inhalt_typ="text"`: die UTF-8-Kodierung des Textes.
- Bei `inhalt_typ="base64"`: der Base64-dekodierte Rohblock.

Diese Rohbytes werden in **N Blöcke** von je bis zu `MAX_STUECK_ROH` Bytes zerlegt (letzter Block darf kleiner sein). Jeder Block wird **einzeln** Base64-kodiert und als `inhalt` seines Stücks eingesetzt.

Der Besucher kehrt den Vorgang um: jedes Stück dekodieren, in `teil`-Reihenfolge konkatenieren, anhand des `inhalt_typ` der Verzeichnisdatei als Text oder Binärdaten verwenden. Vor der Verwendung **MUSS** der Besucher prüfen, ob die rekombinierte Byte-Länge gleich `bytes_gesamt` ist.

#### 4.4.4 Dateinamen der Stücke

```
antwort_<marke>_<teil>_<disk>.json
```

wobei

```
disk = die ersten 4 Kleinbuchstaben-Hexziffern von
       SHA-256( marke || "|" || dezimale_darstellung(teil) )
```

Der `disk`-Suffix überdauert fehlerhafte automatische Dateinamens-Korrekturen am Webspace (z. B. Apache `mod_speling`).

**Kollisionswahrscheinlichkeit** (nicht-normativ): 4 Hex = 16 Bit. Bei `teile = MAX_TEILE = 256` ist die erwartete Zahl kollidierender Paare ≈ 0,5. Zwei kollidierende Stücke unterscheiden sich im Dateinamen nur in der `teil`-Zahl; die Pflichtprüfung des Besuchers (§4.5) fängt das ab.

### 4.5 Reihenfolge, Prüfpflichten und Bereinigung

1. **Schreibreihenfolge.** Der Agent **MUSS** erst alle Stücke erfolgreich einreichen und **dann** die Verzeichnisdatei bzw. die ungestückelte Antwort. Umgekehrte Reihenfolge ist nicht konform.

2. **Agenten-Verhalten bei Teilausfall.** Scheitert das Einreichen irgendeines Stücks dauerhaft (nach dem vorgeschriebenen Rückzug, §6.6), **MUSS** der Agent den Vorgang als dauerhaft gescheitert behandeln und die Verzeichnisdatei bzw. Einzelantwort **nicht** einreichen. Eine Lösch-Operation auf dem Vermittler ist in AHPT/1 **nicht vorgesehen**; bereits abgelegte Stücke werden durch den Vermittler nach §7 beim `MARKE_TTL`-Ablauf geräumt. Der Agent **DARF NICHT** eine unvollständige Verzeichnisdatei einreichen.

3. **Besucher-Prüfpflichten.** Bei jedem geholten Stück **MUSS** der Besucher prüfen:
   - `marke`, `teil`, `teile` im Umschlag stimmen mit der Erwartung (aus der Verzeichnisdatei) überein.
   - Der Dateiname entspricht dem Muster `^antwort_<erwartete_marke>_<erwartetes_teil>_[0-9a-f]{4}\.json$`.
   - Die aus `inhalt` dekodierte Byte-Länge stimmt mit `bytes[teil]` aus der Verzeichnisdatei überein.
   
   Jede Abweichung gilt als Umleitungsangriff; der Besucher **MUSS** den Vorgang abbrechen.

4. **disk-Berechnung.** Der Besucher **DARF NICHT** die `disk`-Komponente selbst berechnen. Er **MUSS** die Dateinamen aus der Verzeichnisdatei übernehmen.

## 5. Vermittler

### 5.1 Dateistruktur

```
<basis>/
  relay.php                 (einzige ausgeführte Datei; nur POST)
  relay_token.php           (enthält das Geheimnis; NIE ausgeliefert)
  relay_state.php           (interner Zustand; NIE ausgeliefert)
  ahpt/
    warteschlange.json      (statisch; vom Agenten gelesen)
    frage_<marke>.json      (statisch; vom Agenten geholt; vom Vermittler gelöscht)
    antwort_<marke>.json    (statisch; vom Besucher geholt; vom Vermittler gelöscht)
    antwort_<marke>_<teil>_<disk>.json  (statisch; Stücke)
```

Das Lesen einer statischen Datei durch den Agenten oder Besucher verändert sie nicht. Löschungen erfolgen ausschließlich durch den Vermittler, ausgelöst durch `action=antwort` oder TTL-Ablauf nach §7.

**Operator-Pflichten (vorausgesetzt, nicht-normativ in der Protokoll-Prüfung):** die HTTP-Server-Konfiguration (`.htaccess` bei Apache) **MUSS** verhindern, dass Dateien unter `<basis>/ahpt/*` als `.php` ausgeführt werden und dass `relay_token.php` oder `relay_state.php` lesbar sind. `relay_token.php` und `relay_state.php` **SOLLTEN** mit `<?php exit; ?>` beginnen.

Alle vom Vermittler erzeugten statischen Dateien **MÜSSEN** atomar geschrieben werden (schreiben in Temporärdatei im selben Verzeichnis, danach umbenennen).

### 5.2 Warteschlange

`warteschlange.json`:

```json
{
  "stand": "2026-12-29T14:21:08Z",
  "folge": 4827,
  "offen": [
    { "marke": "7f3a1b9e4d2c6a8f0b1e3d5c7a9f2b4d", "ts": "2026-12-29T14:21:03Z" }
  ]
}
```

- `stand`: Zeitpunkt der letzten Änderung (§0.2).
- `folge`: monoton steigend, mindestens +1 je Änderung; Rückwärtszählen ist nicht konform.
- `offen`: Marken mit noch nicht abgelegter Antwort. Pro Marke genau ein Eintrag.
- Absender, Dienst und Inhalt **DÜRFEN NICHT** in `warteschlange.json` erscheinen.

## 6. Operationen

### 6.1 Transport

HTTPS, Ausnahme nur echte Loopback-Adressen (`127.0.0.1`, `::1` oder ein Name, dessen Auflösung auf eine Loopback-Adresse zeigt). Die Ausnahme gilt gleichermaßen für **Agent, Besucher und Vermittler** — sie ist nicht rollenspezifisch, sondern eine Eigenschaft der Zieladresse. Eine durch `/etc/hosts` o. ä. umdirigierte Nicht-Loopback-Auflösung von `localhost` hebt die HTTPS-Pflicht **nicht** auf.

Weiterleitungen (HTTP 3xx) **DÜRFEN NICHT** befolgt werden.

**HTTP-Methoden.** Statische Dateien unter `<basis>/ahpt/*`: nur `GET` oder `HEAD`. `relay.php`: nur `POST`. Jede andere Methode **SOLLTE** der Vermittler mit HTTP 405 beantworten.

### 6.2 Frage einreichen (Besucher → Vermittler)

```
POST <basis>/relay.php?action=frage
Content-Type: application/json
Body: { "v": 1, "krypto": "keine", "nutzlast": { ... } }
```

`marke`, `teil`, `teile` **MÜSSEN** fehlen (siehe §4.1).

Antwort bei Erfolg:

```json
{
  "ok": true,
  "marke": "<marke>",
  "ttl": 120,
  "abholen": "https://<host>/<pfad>/ahpt/antwort_<marke>.json"
}
```

`abholen` **MUSS** eine absolute URL auf denselben Host und Basispfad wie `<basis>` sein. Der Besucher **DARF** die URL direkt verwenden und **MUSS** verifizieren, dass sie zum erwarteten Host/Pfad gehört.

| HTTP | Bedeutung                                                                     |
|------|-------------------------------------------------------------------------------|
| 200  | Frage angenommen.                                                              |
| 400  | Umschlag fehlerhaft oder `v` unbekannt oder unerlaubte Umschlagfelder gesetzt. |
| 413  | Frage überschreitet `MAX_FRAGE`.                                              |
| 429  | Zu viele offene Fragen dieses Absenders.                                      |
| 500  | Ablage nicht schreibbar.                                                      |
| 503  | Vermittler ausgelastet.                                                        |

### 6.3 Warteschlange lesen (Agent → Vermittler)

```
GET <basis>/ahpt/warteschlange.json
If-None-Match: <letzter-etag>
```

| HTTP | Bedeutung                                               |
|------|---------------------------------------------------------|
| 200  | Neue Warteschlange, Body nach §5.2.                      |
| 304  | Keine Änderung. Normalfall.                              |
| 404  | Warteschlange existiert noch nicht. Kein Fehler.         |

Der Agent **MUSS** eine lokale Erinnerung an bereits bearbeitete Marken für mindestens 600 Sekunden halten und Marken aus `offen` ignorieren, die er bereits beantwortet hat.

### 6.4 ETag-Behandlung

`warteschlange.json` wird statisch ausgeliefert. Apache mit `FileETag MTime Size` kann für zwei inhaltlich verschiedene, gleich große Warteschlangen denselben ETag liefern, wenn die mtime auf Sekunden gerundet wird.

Ein AHPT/1-Agent **MUSS**:

1. Spätestens alle `UNBEDINGT_NACH` Sekunden (§8) eine unbedingte Anfrage ohne `If-None-Match` senden. Der Zähler beginnt mit der letzten unbedingten Anfrage.
2. Das Feld `folge` aus jeder 200-Antwort speichern. Wenn eine 200-Antwort mit `folge_neu > folge_zuletzt + 1` eintrifft, **SOLLTE** der Agent `(folge_neu - folge_zuletzt - 1)` als "übersehene Änderungen" protokollieren.

Ein Betreiber eines AHPT/1-Vermittlers **SOLLTE** `FileETag INode MTime Size` oder Gleichwertiges setzen.

Verlass allein auf `If-None-Match` ist **nicht konform**.

### 6.5 Frage holen (Agent → Vermittler)

```
GET <basis>/ahpt/frage_<marke>.json
```

| HTTP | Bedeutung                                                                  |
|------|----------------------------------------------------------------------------|
| 200  | Frage-Datei, mit Umschlag und Nutzlast nach §4.1/§4.2.                     |
| 404  | Marke unbekannt, bereits beantwortet (§7) oder nach `MARKE_TTL` abgelaufen. |

Der Vermittler löscht `frage_<marke>.json` erst beim Austritt der Marke aus `offen` (§7), nicht als Folge eines GET. Ein wiederholter GET auf dieselbe Frage ist zulässig und liefert idempotent `200` oder (nach Austritt) `404`.

Fragen mit `(jetzt - ts) > FRAGE_MAX_ALTER` **SOLLTEN** vom Agenten nicht mehr beantwortet werden.

### 6.6 Antwort einreichen (Agent → Vermittler)

Bei `teile > 1` reicht der Agent zuerst jedes Stück einzeln ein:

```
POST <basis>/relay.php?action=stueck
X-AHPT-Auth: <geheimnis>
Content-Type: application/json
Body: <Stück nach §4.4.2>
```

Nachdem **alle** Stücke angenommen wurden (oder als einziger Schritt bei `teile = 1`), reicht er die Verzeichnisdatei bzw. die ungestückelte Antwort ein:

```
POST <basis>/relay.php?action=antwort
X-AHPT-Auth: <geheimnis>
Content-Type: application/json
Body: <Verzeichnisdatei nach §4.4.1 oder Einzelantwort nach §4.3>
```

**Umschlag-Bedingung bei `action=stueck`.** Eine Stück-Nachricht **MUSS** `teile >= 2` tragen. Ein `action=stueck`-Upload mit `teile = 1` ist semantisch sinnlos (ungestückelte Antworten gehen direkt über `action=antwort`) und **MUSS** mit HTTP 400 abgelehnt werden.

**Idempotenz von `action=stueck`.** Empfängt der Vermittler ein Stück für eine `(marke, teil)`-Kombination, zu der bereits ein Stück vorliegt, **MUSS** er die bestehende Stück-Datei ersetzen und die interne Stück-Liste **nicht** duplizieren. Diese Regel deckt den häufigen Fall ab, dass der Agent bei einem Netzwerk-Timeout einen bereits erfolgreich zugestellten Stück-Upload wiederholt. `teil` **MUSS** dabei im gültigen Bereich `0 <= teil < teile` liegen; andere Werte: HTTP 400.

**Vermittler-Prüfpflicht bei `action=antwort`.** Enthält die Verzeichnisdatei `stuecke`, **MUSS** der Vermittler prüfen, ob die interne Stück-Liste zu dieser Marke exakt `teile` Einträge mit `teil`-Werten `0` bis `teile - 1` aufweist und ob die `datei`-Felder in `stuecke` mit den tatsächlich abgelegten Stück-Dateinamen übereinstimmen. Fehlt ein Stück, ist eines zuviel oder stimmt ein Dateiname nicht: HTTP 400.

| HTTP | Bedeutung                                                                     |
|------|-------------------------------------------------------------------------------|
| 200  | Abgelegt.                                                                     |
| 400  | Umschlag fehlerhaft, oder bei `action=antwort` fehlen/überzählige Stücke.    |
| 403  | Geheimnis fehlt oder ist falsch.                                             |
| 404  | Marke unbekannt oder abgelaufen.                                              |
| 413  | Nutzlast überschreitet `MAX_STUECK` (bei `action=stueck`) bzw. `MAX_ANTWORT` (bei `action=antwort`). |
| 503  | Vermittler ausgelastet, wiederholen.                                          |

**Rückzugs-Regel bei 503.** Der Agent **MUSS** bei HTTP 503 mit exponentiellem Rückzug wiederholen: mindestens 4 Versuche, Anfangs-Wartezeit 0,4 s, Verdopplung je Versuch (`0,4 → 0,8 → 1,6 → 3,2 s`). Nach dem letzten erfolglosen Versuch **MUSS** der Agent den Vorgang als dauerhaft gescheitert behandeln (§4.5 Punkt 2).

Bei HTTP 403 **DARF** der Agent **nicht** wiederholen; er **MUSS** stoppen und den Fehler lokal melden.

### 6.7 Antwort holen (Besucher → Vermittler)

```
GET <basis>/ahpt/antwort_<marke>.json
```

Mindestabstand zwischen Abrufen: `POLL_ABSTAND`.

Der Besucher **DARF** vom Zeitpunkt der Fragestellung bis `MARKE_TTL + ANTWORT_TTL` pollen (praktisch max. 240 s). Zeitlich präziser: solange die Antwort noch nicht vorliegt, höchstens bis `MARKE_TTL`. Sobald `antwort_<marke>.json` als Verzeichnisdatei vorliegt, gilt für die anschließenden Stück-Abrufe `ANTWORT_TTL` ab Vorliegen der Verzeichnisdatei.

| HTTP | Bedeutung                                              |
|------|---------------------------------------------------------|
| 200  | Antwort oder Verzeichnisdatei liegt vor.                |
| 404  | Noch nicht bereit. Kein Fehler, weiter pollen.          |

Bei einer gestückelten Antwort (`teile > 1`) holt der Besucher anschließend die Stücke nach §4.4 und §4.5.

## 7. Aufräumen

Der Vermittler **MUSS** zwei getrennte Listen führen:

- **`offen`** (öffentlich in `warteschlange.json`, §5.2):
  - Eintritt: Frage angenommen (§6.2).
  - Austritt: Antwort abgelegt (§6.6) **oder** `MARKE_TTL` ab Eintrittszeitpunkt abgelaufen.
  - Bei Austritt: der Vermittler **MUSS** löschen: `frage_<marke>.json`, sowie alle bereits via `action=stueck` zu dieser Marke abgelegten `antwort_<marke>_<teil>_<disk>.json`-Stücke (anhand der internen Stück-Liste des Vermittlers, nicht anhand eines Verzeichnis-Listings).

- **`fertig`** (interner Zustand, **nicht** in `warteschlange.json`):
  - Eintritt: Antwort abgelegt. Der `ANTWORT_TTL`-Zähler beginnt zu diesem Zeitpunkt.
  - Austritt: `ANTWORT_TTL` abgelaufen.
  - Bei Austritt: `antwort_<marke>.json` sowie alle `antwort_<marke>_*.json`-Stücke **MÜSSEN** gelöscht werden (anhand der internen Liste).

Alle Löschungen beziehen sich auf die interne Vermittler-Liste, nie auf ein Dateisystem-Listing. Das schützt vor untergeschobenen Dateien gleichen Namensschemas.

## 8. Grenzwerte (normativ)

| Konstante                | Wert           | Bedeutung                                                               |
|--------------------------|----------------|-------------------------------------------------------------------------|
| `MARKE_TTL`              | 120 s          | Höchstalter einer Marke in `offen`.                                    |
| `ANTWORT_TTL`            | 120 s          | Höchstalter einer abgelegten Antwort in `fertig`.                      |
| `FRAGE_MAX_ALTER`        | 110 s          | Höchstalter, bis zu dem der Agent eine Frage noch beantworten sollte.  |
| `MAX_OFFEN`              | 40             | Höchstzahl gleichzeitig offener Marken im Vermittler.                  |
| `MAX_JE_IP`              | 20             | Höchstzahl offener Marken pro Absender-Kennung.                        |
| `MAX_FRAGE`              | 4 KiB          | Höchstgröße eines `action=frage`-Request-Body (gesamter HTTP-Body).    |
| `MAX_STUECK`             | 48 KiB         | Höchstgröße eines `action=stueck`-Request-Body (gesamter HTTP-Body).   |
| `MAX_STUECK_ROH`         | 32 KiB         | Höchstgröße eines Roh-Blocks vor Base64 (ergibt ca. 43,7 KiB Base64, plus Umschlag passt innerhalb `MAX_STUECK`). |
| `MAX_ANTWORT`            | 48 KiB         | Höchstgröße eines `action=antwort`-Request-Body. Deckt ungestückelte Antworten mit `inhalt` bis `MAX_INHALT_UNGESTUECKELT` sowie Verzeichnisdateien mit bis zu `MAX_TEILE` Einträgen (~25 KiB) ab. |
| `MAX_INHALT_UNGESTUECKELT` | 40 KiB       | Oberhalb dieser **`inhalt`-Byte-Länge** (UTF-8 bei `"text"`, Base64-Zeichenlänge bei `"base64"`) **MUSS** gestückelt werden (§4.4). |
| `MAX_TEILE`              | 256            | Höchstzahl der Stücke (Gesamt-Rohdaten max. `MAX_STUECK_ROH * MAX_TEILE` ≈ 8 MiB). |
| `MAX_TITEL`              | 200 Zeichen    | Höchstlänge `titel`.                                                    |
| `MAX_QUELLE`             | 200 Zeichen    | Höchstlänge `quelle`.                                                   |
| `POLL_ABSTAND`           | 1,0 s          | Mindestabstand zwischen Abrufen durch Agent **oder** Besucher.         |
| `UNBEDINGT_NACH`         | 30 s           | Höchstabstand zwischen unbedingten Warteschlangen-Abrufen des Agenten. |

Invarianten:
- `FRAGE_MAX_ALTER < MARKE_TTL`.
- `MAX_FRAGE < MAX_STUECK`.
- `MAX_INHALT_UNGESTUECKELT + Umschlag-Overhead < MAX_ANTWORT` (praktisch: `MAX_INHALT_UNGESTUECKELT = 40 KiB`, `MAX_ANTWORT = 48 KiB` lässt ~8 KiB Umschlag-Puffer für `titel`, `quelle` und JSON-Rahmen).
- `MAX_JE_IP <= MAX_OFFEN`.
- `MAX_STUECK_ROH * MAX_TEILE` ≈ 8 MiB (Rohdaten-Deckel einer gestückelten Antwort).

Absender-Kennung ist die aufrufende IPv4-Adresse oder, bei IPv6, das `/64`-Präfix.

**Annahme- und Verdrängungsregel** bei neuer Frage:

1. Zählt der Absender bereits `MAX_JE_IP` oder mehr Plätze → HTTP 429, **keine** Verdrängung.
2. Ist `MAX_OFFEN` nicht erreicht → annehmen.
3. Ist `MAX_OFFEN` erreicht und Absender unter `MAX_JE_IP` → der Vermittler **MUSS** den ältesten Platz jenes Absenders freigeben, der die meisten Plätze belegt. Bei Gleichstand mehrerer Absender: unter diesen den **ältesten Eintrag** freigeben.

## 9. Fehlercodes-Übersicht

| HTTP | `action=frage` | `action=stueck`/`antwort` | `ahpt/*.json` (GET) |
|------|----------------|---------------------------|---------------------|
| 200  | angenommen     | abgelegt                  | geliefert           |
| 304  | n.v.           | n.v.                      | unverändert         |
| 400  | Umschlag       | Umschlag, fehlende/überzählige Stücke (§6.6) | n.v. |
| 403  | n.v.           | Geheimnis falsch          | n.v.                |
| 404  | n.v.           | Marke unbekannt           | nicht bereit        |
| 405  | andere Methode | andere Methode            | andere Methode      |
| 413  | zu groß        | zu groß                   | n.v.                |
| 429  | zu viele       | n.v.                      | n.v.                |
| 500  | Ablage         | Ablage                    | n.v.                |
| 503  | ausgelastet    | ausgelastet               | n.v.                |

**Trennung 400 ↔ 413:** 400 = Syntax/Schema/unerlaubte Felder. 413 = reine Größenüberschreitung. Beide gelten für `action=frage`, `action=stueck` und `action=antwort`.

## 10. Sicherheitsanforderungen

### 10.1 Geheimnis

- Länge: **≥ 16 Zeichen** (Betreiber: **≥ 32 Zeichen**).
- Transport: nur im Header `X-AHPT-Auth`, nur über HTTPS (Ausnahme nur echtes Loopback, §6.1).
- Vergleich in **konstanter Zeit**.
- Ausgabe: niemals in Fehlermeldungen, Logs oder Diagnose-Endpunkten. Ein Self-Test **DARF** melden, ob ein Geheimnis gelesen werden kann, niemals welchen Wert.

### 10.2 Agent-Verbote

Ein AHPT/1-Agent **DARF NICHT**:

1. Ein Zieladress-Feld aus einer eingehenden Nachricht entnehmen und ansteuern.
2. HTTP-Weiterleitungen befolgen.
3. Einen nicht lokal konfigurierten Dienst bedienen.
4. Unbekannte Werte von `v` oder `krypto` deuten.
5. Das Geheimnis an irgendwen ausgeben.
6. Einen Fehlschlag verschweigen.
7. Sich ausschließlich auf `If-None-Match` verlassen.

### 10.3 Vermittler-Verbote

Der Vermittler **DARF NICHT**:

1. Daten aus `warteschlange.json`, `frage_*` oder `antwort_*` an einen nicht-`relay.php`-Pfad ausliefern.
2. Eine Leseaktion über `relay.php` anbieten.
3. Antwortinhalte deuten oder transformieren.

### 10.4 Entschärfung

`titel` und `quelle` **MÜSSEN** entschärft sein, in genau dieser Reihenfolge:

1. Steuerzeichen (`U+0000`–`U+001F`, `U+007F`) **entfernen**.
2. Zeichen `<` (`U+003C`) und `>` (`U+003E`) entweder entfernen oder durch `&lt;` bzw. `&gt;` ersetzen (Konvention des jeweiligen Senders).
3. Erst **nach** Schritt 2 auf `MAX_TITEL` bzw. `MAX_QUELLE` (Unicode-Codepoints, §0.2) begrenzen.

Diese Pflicht trifft **sowohl den Agenten** (vor dem Einreichen) **als auch den Vermittler** (vor dem Ablegen).

Clients, die `inhalt` anzeigen, **MÜSSEN** text-äquivalente Render-Mechanismen verwenden (z. B. `textContent`), **niemals** `innerHTML` oder gleichwertig.

## 11. Erweiterbarkeit und Versionierung

- Inkompatible Änderungen von Umschlag oder Operationen → neue Fassung (`v=2`, …).
- Neue `krypto`-Werte: neue Fassung erforderlich.
- Neue Nutzlast-Felder: abwärtskompatibel ergänzbar, Empfänger ignoriert Unbekanntes (§4.1).
- Neue Umschlag-Felder: nicht abwärtskompatibel, Ablehnung Pflicht (§4.1).
- Neue `action=…`-Werte: nicht in AHPT/1.

## 12. Konformität

Eine Implementierung ist **AHPT/1-konform**, wenn sie alle **MUSS**-Vorschriften erfüllt. Insbesondere:

- Lehnt `v ≠ 1` oder `krypto ≠ "keine"` ab.
- Lehnt unbekannte Umschlag-Felder ab; ignoriert unbekannte Nutzlast-Felder.
- Befolgt die ETag-Vorgaben (§6.4).
- Führt zwei Listen (§7) und räumt verwaiste Stücke bei `offen`-Austritt (§7).
- Hält die Grenzwerte (§8) ein.
- Entschärft `titel` und `quelle` in der Reihenfolge nach §10.4.
- Prüft als Vermittler bei `action=antwort` die Stück-Konsistenz (§6.6).
- Prüft als Besucher Dateinamens-Syntax, Umschlag-Felder und Byte-Länge jedes Stücks (§4.5 Punkt 3).

Eine Referenz-Testsuite liegt im Repository `Innobytix-IT/Asymmetric-HTTP-Polling-Tunnel` unter `kern/tests/`. Zwei unabhängige Implementierungen, die diese Suite bestehen, demonstrieren Protokoll-Konformität.

## 13. Vorarbeiten und Abgrenzung

Siehe `ABGRENZUNG.md` für den Vergleich mit VPN-Tunneln, Reverse-Proxy-Diensten, Nextcloud, reinem WebDAV, Matrix/XMPP und zentralen Cloud-Diensten.

## 14. Autoren- und Änderungsangaben

| Fassung  | Datum       | Autor                 | Anmerkung                                                                 |
|----------|-------------|-----------------------|---------------------------------------------------------------------------|
| 1.0-E1   | 29.12.2026  | Manuel Person         | Erstentwurf.                                                              |
| 1.0-E2   | 29.12.2026  | Manuel Person         | Schlüsselwörter, Kodierung, HTTP-Methoden, Teil-Bereinigung, Grenzwerte vereinheitlicht, `abholen`-Format, `MAX_TITEL`/`MAX_QUELLE`, Loopback-Klärung, 403-vs-503. |
| 1.0-E3   | 29.12.2026  | Manuel Person         | Stück-JSON-Schema (§4.4.2), Chunking-Verfahren (§4.4.3), Lösch-Pflicht gestrichen (§4.5 Punkt 2), Vermittler räumt verwaiste Stücke bei `offen`-Austritt (§7), `frage_*` nicht abruf-löschend (§5.1, §6.5), Frage-Umschlag-Ausnahme formal (§4.1), 400/413-Trennung durchgezogen (§9), Besucher-Polling-Fenster (§6.7), `POLL_ABSTAND` auch für Besucher (§8), Vermittler-Stück-Konsistenz bei `action=antwort` (§6.6), Dateinamen-Prüfung im Besucher (§4.5), Verdrängungs-Reihenfolge klar (§8), Entschärfungs-Reihenfolge (§10.4), Byte-Länge-Prüfung (§4.5), MAX_STUECK/_ROH/_ANTWORT/_INHALT_UNGESTUECKELT differenziert (§8), `bytes`-Semantik (Rohbytes) festgelegt (§4.4.1), Lizenzsatz umformuliert, Namens-Schreibweise `InnoBytix-IT`. |
| 1.0-E4   | 29.12.2026  | Manuel Person         | Widerspruch `MAX_INHALT_UNGESTUECKELT > MAX_ANTWORT` behoben: `MAX_ANTWORT` auf 48 KiB angehoben (§8); Byte-Längen-Semantik für `MAX_INHALT_UNGESTUECKELT` explizit (UTF-8 bei text, Base64-Zeichenlänge bei base64) (§4.4, §8); `action=stueck`-Idempotenz bei (marke, teil)-Duplikat (§6.6); `stuecke`-Sortierung aufsteigend und lückenlos vorgeschrieben (§4.4.1); Loopback-Ausnahme gilt explizit für alle Beteiligten (§6.1); Nutzlast-Vorwärtskompat erweitert auf §4.4 (§4.1); `Innobytix-IT` in §12 auf `InnoBytix-IT` vereinheitlicht; neue Invariante für Umschlag-Puffer (§8). |
| 1.0-E5   | 29.12.2026  | Manuel Person         | Freeze-Kandidat. Zusätzliche Stückelungs-Pflicht bei serialisiertem JSON-Overhead > `MAX_ANTWORT` (§4.4); `teile >= 2`-Pflicht bei `action=stueck` (§6.6); Footer-Versionsstempel korrigiert. |
| **1.0**  | **29.12.2026** | **Manuel Person** | **Freigabefassung.** Inhaltlich identisch zu 1.0-E5 nach zweiter externer Gegenprüfung (Google Gemini, drei Durchgänge, keine offenen Blocker). Status von "Vorschlag" auf "Freigabefassung" gesetzt. |
| 1.0.1    | 29.12.2026  | Manuel Person         | Redaktioneller Fix: GitHub-Pfad-Schreibweise auf `Innobytix-IT` (klein-b) vereinheitlicht in Status-Zeile und §12. Der Markenname **InnoBytix-IT** (groß-B) bleibt im Fließtext. Keine inhaltliche Änderung am Protokoll. |

Ältere Protokoll-Dokumente im Repository bleiben als Entwicklungshistorie erhalten; diese Spezifikation tritt als normative Fassung an ihre Stelle.

## Anhang A: Referenz-Beispiele

### A.1 Minimale Frage (`action=frage` Request-Body)

```json
{
  "v": 1,
  "krypto": "keine",
  "nutzlast": {
    "dienst": "kiwix",
    "aktion": "suche",
    "daten": { "begriff": "Himbeere" }
  }
}
```

### A.2 Vermittler-Antwort auf `action=frage`

```json
{
  "ok": true,
  "marke": "7f3a1b9e4d2c6a8f0b1e3d5c7a9f2b4d",
  "ttl": 120,
  "abholen": "https://beispiel.de/ahpt-basis/ahpt/antwort_7f3a1b9e4d2c6a8f0b1e3d5c7a9f2b4d.json"
}
```

### A.3 Ungestückelte Antwort

```json
{
  "v": 1,
  "marke": "7f3a1b9e4d2c6a8f0b1e3d5c7a9f2b4d",
  "teil": 0,
  "teile": 1,
  "krypto": "keine",
  "nutzlast": {
    "gefunden": true,
    "titel": "Himbeere",
    "quelle": "kiwix-de-wikipedia-2024-05",
    "inhalt_typ": "text",
    "inhalt": "Die Himbeere (Rubus idaeus) ist eine Pflanzenart ..."
  }
}
```

### A.4 Warteschlange

```json
{
  "stand": "2026-12-29T14:21:08Z",
  "folge": 4827,
  "offen": [
    { "marke": "7f3a1b9e4d2c6a8f0b1e3d5c7a9f2b4d", "ts": "2026-12-29T14:21:03Z" }
  ]
}
```

### A.5 Verzeichnisdatei einer gestückelten Antwort (2 Stücke)

```json
{
  "v": 1,
  "marke": "a2b4c6d8e0f2a4c6e8f0a2c4e6f8a0c2",
  "teil": 0,
  "teile": 2,
  "krypto": "keine",
  "nutzlast": {
    "gefunden": true,
    "titel": "Bericht_2026-Q3.pdf",
    "quelle": "dms/berichte",
    "inhalt_typ": "base64",
    "inhalt": "",
    "stuecke": [
      { "teil": 0, "datei": "antwort_a2b4c6d8e0f2a4c6e8f0a2c4e6f8a0c2_0_3f1a.json", "bytes": 32768 },
      { "teil": 1, "datei": "antwort_a2b4c6d8e0f2a4c6e8f0a2c4e6f8a0c2_1_8d02.json", "bytes": 14522 }
    ],
    "bytes_gesamt": 47290
  }
}
```

### A.6 Ein einzelnes Stück (`antwort_<marke>_1_8d02.json`)

```json
{
  "v": 1,
  "marke": "a2b4c6d8e0f2a4c6e8f0a2c4e6f8a0c2",
  "teil": 1,
  "teile": 2,
  "krypto": "keine",
  "nutzlast": {
    "inhalt_typ": "base64",
    "inhalt": "iVBORw0KGgoAAAA...gAAAABJRU5ErkJggg=="
  }
}
```

---

*Ende AHPT/1-Spezifikation, Fassung 1.0.1 (redaktioneller Fix von 1.0) vom 29.12.2026.*
