# AHPT — Asymmetric HTTP Polling Tunnel

**Einen Server ohne eingehende Erreichbarkeit ins Netz stellen — mit einem
gewöhnlichen Webspace als Treffpunkt. Ohne DynDNS, ohne Portfreigabe, ohne
VPS, ohne Zertifikatsverfahren.**

Ein Heimserver hinter DS-Lite, CGNAT oder einer strengen Firewall hat keine
eigene öffentliche IPv4-Adresse und keinen Weg, eingehende Verbindungen
anzunehmen. AHPT braucht das auch nicht: Beide Seiten — der Client und der
Heimserver — bauen jede Verbindung selbst auf, nach außen, zu einem fest
bekannten Webspace. Keine Seite wartet je auf eine eingehende Verbindung,
also greift keine der üblichen Sperren.

Der Webspace selbst ist ein Briefkasten, kein Beteiligter: Er nimmt
Anfragen entgegen, legt sie ab, und wer sie abholt, holt sie ab. Das
Verfahren nutzt eine Eigenschaft, die auf nahezu jedem günstigen
Webhosting gilt — Lesen (statische Dateien) ist praktisch unbegrenzt,
Ausführen (PHP-Aufrufe) ist scharf gedeckelt. Die Herleitung dazu steht in
[`kern/ARCHITEKTUR.md`](kern/ARCHITEKTUR.md).

Idee, Namensgebung und Referenzumsetzung: Manuel Person, InnoBytix-IT.
Wie es dazu kam: [`GESCHICHTE.md`](GESCHICHTE.md).

## Protokoll: AHPT/1 und das cloud-Profil

AHPT ist eine **Protokollfamilie**, kein einzelnes Protokoll. Wichtig ist
die Unterscheidung, weil die Profile verschiedene Eigenschaften und
Bedrohungsmodelle haben:

* **AHPT/1** — das generische, öffentliche Kernprotokoll: PHP-Vermittler,
  Klartext, lesend, unauthentifizierter Besucher, gedeckelte Nachrichtengröße.
  Normativ beschrieben in **[`AHPT-1-Spec.md`](AHPT-1-Spec.md)**, umgesetzt in
  [`kern/`](kern/).
* **cloud-Profil** (auch *AHPT/2*) — dieselbe Grundidee (asymmetrisches
  Polling über einen Briefkasten), aber mit **Noise-IK-Ende-zu-Ende-
  Verschlüsselung**, authentifiziertem Client (Pubkey-Whitelist), Lesen **und**
  Schreiben und beliebig großen Dateien. Umgesetzt in [`cloud/`](cloud/) und
  [`cloud3000/`](cloud3000/) (letzteres transport-agnostisch, u. a. über
  WebDAV ohne eigenen Code auf dem Vermittler).

Die AHPT-1-Spec (Fassung 1.0.1 vom 29.12.2026) wurde in mehreren Durchgängen
am selben Tag erarbeitet und mit einem KI-Modell (Google Gemini, drei
Durchgänge) gegengelesen. Ein **unabhängiges menschliches Security-Audit gab
es nicht.** Der Vergleich mit anderen Lösungen (Nextcloud, ngrok, WireGuard,
Tailscale, WebDAV u. a.) steht in **[`ABGRENZUNG.md`](ABGRENZUNG.md)**.

Die älteren `PROTOKOLL.md`-Dateien in den Ordnern bleiben als
Entwicklungshistorie erhalten.

---

## Aufbau dieses Repositoriums

AHPT ist als **ein Protokoll, viele Nutzungsarten** gedacht. Der
Vermittler bleibt in jeder Nutzungsart inhaltsblind, der Agent bleibt
nicht überredbar — was sich unterscheidet, ist nur, welcher Dienst am
Ende des Kanals steht.

| Ordner | Nutzungsart | Stand |
|---|---|---|
| [`kern/`](kern/) | Das generische Protokoll selbst: Vermittler, Agent, Handler-Vertrag. Öffentlich, lesend, ohne eigene Konfiguration eines Nutzers. | fertig |
| [`cloud/`](cloud/) | Persönliche Cloud: ein einzelner Nutzer, Ende-zu-Ende-Verschlüsselung (Noise IK), Lesen **und** Schreiben, beliebig große Dateien. | fertig |
| [`cloud3000/`](cloud3000/) | Dieselbe persönliche Cloud, aber nicht mehr an einen einzigen Vermittler gebunden: mehrere Transportwege nebeneinander, darunter der WebDAV-Speicher vieler E-Mail-Anbieter — dort ohne eigenen Code auf dem Vermittler. Fällt ein Weg aus, weicht die nächste Nachricht aus. | nutzbar, WebDAV jung |
| `messenger/` | Nachrichten zwischen eigenen Geräten über denselben Kanal. | folgt |
| `mail/` | E-Mail-artiger Austausch ohne eigenen Mailserver. | folgt |
| `streaming/` | Audio/Video vom Heimserver, blockweise statt als eine große Antwort. | folgt |
| `web/` | Eine gewöhnliche Webseite vom Heimserver ausliefern, über denselben Webspace-Umweg. | folgt |

Jeder Unterordner ist für sich lauffähig und dokumentiert sein eigenes
Bedrohungsmodell — `cloud/` etwa dreht das Modell von `kern/` bewusst um
(siehe [`cloud/README.md`](cloud/README.md)). Gemeinsamer Code wird nicht
zwischen den Ordnern importiert; jeder Ordner ist eine eigenständige
Kopie, die sich unabhängig weiterentwickeln darf.

## Nutzungen in eigenen Repos

Manche Anwendungen von AHPT leben nicht in diesem Repo, sondern in
eigenen, weil sie dort ihrer Zielplattform entsprechen müssen (HACS,
App-Store, eigene Release-Zyklen). Sie veröffentlichen keine eigene
Protokoll-Variante, sondern nutzen ein bestehendes Profil.

| Repo | Nutzungsart | Stand |
|---|---|---|
| [`ha-ahpt`](https://github.com/Innobytix-IT/ha-ahpt) | HACS-Integration + Android-App: Fernzugriff auf Home Assistant ohne Nabu-Casa-Abo, ohne Port-Weiterleitung, ohne VPN. Nutzt das **cloud-Profil** (Noise IK über WebDAV), nicht AHPT/1. | frühe Testphase, Lesen + Schalten + Noise + App |
| [`Ilija-OS`](https://github.com/Innobytix-IT/Ilija-OS) | Betriebssystem-Projekt, das AHPT als `vendor/`-Komponente einbindet. | laufendes Projekt |

## Womit anfangen

- **Das Protokoll in seiner verbindlichen Fassung:**
  [`AHPT-1-Spec.md`](AHPT-1-Spec.md). Darauf aufbauend die
  [`ABGRENZUNG.md`](ABGRENZUNG.md) für den Vergleich mit anderen Lösungen.
- **Nachbauen oder die Design-Geschichte nachvollziehen:**
  [`kern/README.md`](kern/README.md), dann `kern/ARCHITEKTUR.md` und
  `kern/PROTOKOLL.md` (letzteres ist Historie; verbindlich ist die Spec oben).
- **Eigene Dateien unterwegs erreichbar machen, verschlüsselt:**
  [`cloud/README.md`](cloud/README.md).
- **Ohne PHP-Webspace auskommen — oder den Ausfall eines Vermittlers
  überstehen:** [`cloud3000/README.md`](cloud3000/README.md), mit Messungen
  gegen einen echten WebDAV-Speicher.
- **Home Assistant von außen erreichbar machen, ohne Nabu-Casa-Abo:**
  [`ha-ahpt`](https://github.com/Innobytix-IT/ha-ahpt)
  (eigenes Repo, HACS-Integration + Android-App, frühe Testphase).
- **Vor dem ersten produktiven Einsatz, in jedem Ordner:** die jeweilige
  `SICHERHEIT.md` — was hält, was wackelt, was ausdrücklich nicht
  geschützt ist.

## Lizenz

[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0-or-later).
Sie gilt für **jeden Teil dieses Projekts** und für **jede der drei
Seiten** gleichermaßen:

- den **Server** (Agent/Heimserver),
- den **Client** (Kommandozeile, Portal und die Android-App) und
- den **Code des Übertragungswegs** — den Vermittler (`relay.php`)
  samt dem gesamten Transportcode (Rahmung, Polling,
  Noise-Verschlüsselung).

Keine dieser Seiten steht unter einer freizügigeren Lizenz; App und
Client sind ausdrücklich eingeschlossen, der Transportcode ebenso.
Wer eine geänderte Fassung über ein Netzwerk anbietet, muss den
Quelltext auch dieser geänderten Fassung offenlegen — das gilt gerade für
einen Vermittlungsdienst wie diesen ausdrücklich.

Die AGPL bindet nur **diesen Code**, nicht das Protokoll selbst: Das
AHPT-Protokoll darf frei nachimplementiert werden (siehe die CC-BY-Ausnahme
für die Spezifikation unten), auch unter einer anderen Lizenz.

**Ausnahme für die Protokoll-Dokumente:** Die Spezifikation
[`AHPT-1-Spec.md`](AHPT-1-Spec.md) und das Vergleichsdokument
[`ABGRENZUNG.md`](ABGRENZUNG.md) stehen unter **CC BY 4.0**. Das ermöglicht
unabhängigen Implementierungen eine eigene Lizenzwahl, ohne dass das
Protokoll selbst dadurch in eine fremde Lizenz gezogen würde. Der
gesamte Code (Server, Client, Vermittler, Portal, Android-App) bleibt
unverändert AGPL-3.0-or-later.
