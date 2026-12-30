# Die Entstehung von AHPT: Protokoll-Genese und modulare Architektur

*Stand: September 2026 / Urheber: InnoBytix-IT (Manuel Person)*

---

## 1. Der Ausgangspunkt: Die Restriktion des Consumer-Internets

Seit Jahren stellen Netzbetreiber private Internetanschlüsse wegen des
flächendeckenden Mangels an IPv4-Adressen standardmäßig auf **DS-Lite
(Dual-Stack Lite) und CG-NAT (Carrier-Grade NAT)** um — eine seit langem
etablierte, nicht erst 2026 entstandene Realität. Im Sommer 2026 erreichte
diese Einschränkung für die Self-Hosting- und Open-Source-Community einen
Punkt, an dem sie nicht länger hingenommen wurde: Eigene Server,
Smart-Home-Zentralen oder lokale Datenarchive waren aus dem globalen
IPv4-Internet von außen nicht mehr direkt erreichbar.

Das etablierte Paradigma der Netzwerktechnik bot hierfür feste, aber
unbefriedigende Lösungswege:

* Den Aufbau permanenter, synchroner Tunnel (Reverse Proxies) über eine
  extern gemietete und zu wartende Gegenstelle mit öffentlicher IP
  (vServer/VPS).
* Die vollständige Übergabe des Datenverkehrs an kommerzielle,
  mitlesende Cloud-Anbieter, die als intermediäre Proxies agieren.

Das Ziel von InnoBytix-IT war die Konstruktion einer Alternative:
**wartungsfrei im Betrieb (serverlos auf Betreiberseite), unabhängig von
Infrastruktur-Konzernen und ohne Modifikation von Router-Firewalls
(Portfreigaben).** Wie im Folgenden nachgezeichnet, war das kein
vorgefasster Plan, sondern das Ergebnis eines Tages, an dem jeder dieser
drei Wege einzeln geprüft und aus konkretem, nachvollziehbarem Grund
verworfen wurde.

---

## 2. Die Herleitung: Wie die Idee tatsächlich entstand

Anders als eine nachträgliche Erzählung es nahelegen könnte, entstand der
zentrale Gedanke von AHPT nicht in einem einzelnen Moment, sondern über
einen vollen Tag verteilt — in einer fortlaufenden, oft mühsamen
Befragung der künstlichen Intelligenz **Claude** durch den Entwickler
Manuel Person. Der Weg dahin enthält mehrere echte Sackgassen, eine
eigene sicherheitsrelevante Entdeckung und ein Prinzip, das lange vor der
eigentlichen Datei-Idee bereits feststand.

### 2.1 Die Standardfrage (01.09.2026, nachts)

Der Auftakt war unspektakulär: „ich habe einen DS Lite." Die KI
antwortete mit dem erwartbaren Repertoire — eine vorhandene IPv6-Adresse
nutzen, beim Anbieter eine öffentliche IPv4 erfragen, oder einen
kommerziellen Tunnel-Dienst wie *Cloudflare Tunnel* einsetzen, verbunden
mit dem ehrlichen Hinweis, dass dessen Betreiber dabei den Klartext
öffentlicher Kanäle mitläse. Das Gespräch mündete zunächst in einem
konkreten, konventionellen Plan: IPv6 aktivieren, per MyFRITZ! einen
Namen vergeben, Port 443 in der Firewall freigeben.

### 2.2 Der Plan zerbricht — und liefert das erste Prinzip (01.09.2026, morgens)

Wenige Stunden später widersprach Person seinem eigenen nächtlichen Plan:
„das alle meine Geräte dann via IPv6 im internet stehen ist nicht gerade
gut und beruhigend." Die Prüfung bestätigte dieses Unbehagen nicht nur,
sie deckte ein reales, bis dahin unbemerktes Sicherheitsproblem auf: Die
**selbstständige Portfreigabe** war am Router aktiv — jedes Gerät im
Heimnetz hätte sich eigenständig eine Öffnung in der Firewall bestellen
können.

Aus diesem Rückschlag entstand die erste tragende Unterscheidung der
späteren Architektur: **ein Knoten, der nur nach außen wählt, braucht
keine einzige eingehende Verbindung** — im Unterschied zu einem
Vermittler, der von außen erreichbar sein muss. Für Letzteren wurde noch
am selben Vormittag ein ausgehender Tunnel zu einem gemieteten
Kleinstserver als sauberster Weg vorgeschlagen, gerade weil er das
Heimnetz vollständig unangetastet lässt. Zusätzlich bestätigte sich
technisch, dass DS-Lite jede eingehende Verbindung ohnehin grundsätzlich
verhindert, unabhängig vom gewählten Port. Das Prinzip *„ausgehend
genügt, eingehend ist nicht nötig"* stand damit bereits Stunden vor dem
eigentlichen AHPT-Gespräch fest.

### 2.3 Ein anderes Problem, dieselbe Handschrift (01.09.2026, abends)

Der eigentliche Anstoß zu AHPT kam abends aus einer ganz anderen
Richtung: nicht „wie werde ich erreichbar", sondern eine nüchterne
Bestandsaufnahme des Bestehenden — „welchen Sinn erfüllt der [bereits
laufende OWLP-]Knoten?" Die ehrliche Antwort: kaum einen, und er belastet
zusätzlich die knappe PHP-Gleichzeitigkeitsgrenze des Webhosters. Daraus
entwickelte Person die Idee, Heimserver und gehosteten Webauftritt für
einen Besucher zu **einem** Server verschmelzen zu lassen, damit ein
privates Archiv für Fremde erreichbar wird.

Die Antwort der KI verband in einem Zug eine Absage und eine Lösung: Der
klassische Rücktunnel scheitert an der Bauart von PHP auf Shared Hosting,
das keinen dauerhaften Prozess kennt — **aber die funktionierende
Bauform existierte bereits** im eigenen Mesh-Netzwerk OWLP, das genau
nach diesem Prinzip arbeitet: Postfach statt Verbindung, Polling statt
Push. Zwei in der Folge vorgeschlagene Umwege — eine zweite Domain mit
Weiterleitung, ein eigener JavaScript-/WebSocket-Server — wurden nicht
behauptet, sondern **gemessen** verworfen: Zwölf gleichzeitige Anfragen
an ein PHP-Skript scheiterten mehrheitlich, zwölf gleichzeitige Anfragen
an eine statische Datei liefen ausnahmslos durch. Lesen ist auf Shared
Hosting umsonst; nur die Ausführung ist begrenzt.

### 2.4 Der Moment (01.09.2026, kurz vor Mitternacht)

Person stellte anschließend gezielt die Frage, ob der Prozess auf dem
Webspace deshalb scheitere, weil er sterbe, wenn er nicht angefragt
werde — eine Frage, die bewusst auf die Antwort zusteuerte, die er selbst
schon im Kopf hatte, während er die KI erst einmal antworten ließ. Die KI
korrigierte die Prämisse noch genauer (zwischen zwei Anfragen existiert
gar kein Prozess, kein schlafender) und lieferte innerhalb derselben
Antwort die entscheidende Beobachtung: Der Zustand überlebt in Dateien,
auch wenn kein Prozess überlebt — exakt das Prinzip, nach dem die
Signalisierung des eigenen Mesh-Netzwerks schon immer arbeitete.

Wenige Minuten später formulierte Person daraus die konkrete
Bauanleitung:

> *„die idee ist, dass der prozess bei jeder anfrage in eine txt schreibt
> die auf dem webspace liegt und auch aus dieser lesen kann. dann bauen
> wir einen anfrage cronjob auf dem Homeserver, der alle paar Sekunden
> eine Anfrage schickt."*

Die KI bestätigte darauf keine neue Erkenntnis, sondern eine bereits
vorhandene: **„Du hast ihn schon gebaut."** Dass Person unabhängig zu
demselben Prinzip fand, das die eigene OWLP-Architektur längst trug, war
kein Zufall, sondern die zwingende Konsequenz derselben physikalischen
Grundtatsache, die schon dem Funk- und Morselicht-Hintergrund von OWLP
zugrunde lag: Ein Zustand kann in einer Datei überdauern, auch wenn kein
Prozess ihn hält — und jede Information, ob Text, Bild oder
verschlüsselter Handshake, lässt sich letztlich auf genau diese Weise
transportieren, weil sie sich auf binäre Datenströme reduziert.

### 2.5 Von der Idee zur Architektur (02.09.2026, nach Mitternacht)

Eine letzte Messung gegen den echten Webserver bestätigte das Prinzip in
Zahlen: **264 von 270 Abrufen liefen als HTTP 304 durch, ohne ein
einziges Mal PHP auszulösen.** Aus einer Idee war eine geprüfte
Kostenasymmetrie geworden — der eigentliche Kern von AHPT: seltenes,
teures Schreiben gegen häufiges, kostenloses Lesen.

---

## 3. Die Einflüsse: Vom Krisenfunk zum HTTP-Protokoll

Die Architektur von AHPT fiel nicht vom Himmel, sondern zog ihre
kompromisslose Resilienz aus einem parallel laufenden Projekt von
InnoBytix-IT: **OWLP (Das Eulennetzwerk)**. OWLP wurde als
transportagnostisches, dezentrales Kommunikationsnetz für den zivilen
Katastrophenfall entwickelt. Im Zuge der OWLP-Entwicklung wurde aktiv mit
realer Hardware experimentiert — darunter LoRa-Funkstrecken über
Heltec-Boards mit Meshtastic-Firmware —, während die Spezifikationen
bereits optische Freiraumübertragungen (FSO-Laser und Morselicht-Signale)
als Schmalband-Transportwege definierten.

Diese Schule der *Low-Bandwidth, High-Latency-Kommunikation* prägte AHPT
tiefgreifend:

* **Asynchrones Denken:** Netzwerkverkehr wurde nicht als permanenter
  Live-Stream verstanden, sondern analog zum Paket-Radio oder taktischen
  Funk als isoliertes, in sich geschlossenes Datenpaket, das über ein
  Relais gesendet und quittiert wird.
* **Bauliche Inhaltsblindheit:** Der Vermittler (`relay.php`) auf dem
  Webspace wurde nach dem Vorbild dezentraler Mesh-Knoten absolut
  inhaltsblind konstruiert. Er benötigt keine Root-Rechte, versteht keine
  Dienste und führt keine Befehle aus. Er verwaltet lediglich die
  Dateiwarteschlange.

---

## 4. Die Architektur: Sicherheit durch reglementierte Dummheit

Das tragende Axiom der AHPT-Spezifikation lautet: *„Was geschehen kann,
wird ausschließlich zu Hause festgelegt. Von außen kommt nur die Auswahl
daraus.“*

Um die fatale Gefahr eines offenen Proxies im Heimnetzwerk baulich
auszuschließen, wurde dem Protokoll eine strikte funktionale Reduzierung
auferlegt. Das JSON-Paket transportiert niemals IP-Adressen, Pfade oder
ausführbare Befehle. Der lokale Agent (`relay_agent.py`) akzeptiert von
außen ausschließlich eine standardisierte Kennung für `dienst` und
`aktion`. Diese wird lokal gegen eine unveränderliche Whitelist in der
heimischen `config.toml` abgeglichen. Ein Überreden des Agenten von außen
ist architektonisch unmöglich.

### Die Härtung gegen Webspace-Anomalien

Im Zuge der Entwicklung stieß InnoBytix-IT auf subtile Eigenheiten von
Apache-Webservern, die im Produktiveinsatz zu stillen Fehlschlägen führten
und systematisch abgefangen werden mussten:

* **Das *mod_speling*-Problem:** Bei der Stückelung großer Nutzdaten
  unterschieden sich aufeinanderfolgende Fragmente oft nur um ein Zeichen
  (`_1.json`, `_2.json`). War ein Fragment noch im Upload, leitete das
  Apache-Modul `mod_speling` Anfragen fälschlicherweise per HTTP 301 auf
  ein existierendes Fragment um. **Die Lösung:** Jedes Fragment erhielt
  einen kryptografisch abgeleiteten Hex-Namenszusatz, und der Besucher
  prüft bei jedem Stück zusätzlich `marke`, `teil` und `teile` im
  Umschlag sowie die dekodierte Byte-Länge gegen die Verzeichnisdatei
  (siehe AHPT-1-Spec.md §4.5).
* **Die ETag-Blockade:** Da Apache ETags standardmäßig aus Dateigröße und
  Modifikationszeit in ganzen Sekunden generiert, erzeugten gleich große
  Anfragen innerhalb derselben Sekunde identische ETags. Der Agent
  verblieb in einer `304 Not Modified`-Schleife. **Die Lösung:** Ein
  dreifacher Schutzmechanismus aus einer fortlaufenden `folge`-Nummer,
  erzwungenen atomaren Inode-Wechseln über `rename()` und einem
  unbedingten Abruf (im frühen Entwurf alle 5 Sekunden; in
  AHPT-1-Spec.md §8 auf `UNBEDINGT_NACH = 30 s` normiert), der jede
  zwischengespeicherte Antwort ignoriert.

---

## 5. Das Release und die modulare Zukunft

Anfang September 2026 wurde AHPT unter dem Account von **InnoBytix-IT**
offiziell auf GitHub veröffentlicht.

### Der modulare Schichtenaufbau

* **`kern/` (Die Basis):** Realisiert das reine, generische Protokoll über
  die Standardbibliothek von Python (bzw. `tomllib` ab Version 3.11).
  Dieser Kern folgt der strikten **0-Abhängigkeiten-Zusage** und ist ohne
  Drittanbieter-Bibliotheken sofort lauffähig.
* **`cloud/` (Die Vertraulichkeits-Erweiterung):** Für den Transport
  sensibler Daten sieht diese Ausbaustufe eine Ende-zu-Ende-Verschlüsselung
  auf Basis des **Noise-IK-Protokolls** vor. Hier wird die
  0-Abhängigkeiten-Zusage des Kerns bewusst zugunsten maximaler
  Vertraulichkeit aufgegeben, unter Verwendung einer etablierten
  Krypto-Bibliothek (`cryptography`), um auf dem Webspace ausschließlich
  unlesbares Rauschen zu hinterlegen.

### Die rechtliche Absicherung: AGPL-3.0

Um das Protokoll dauerhaft als dezentrales Gemeingut zu schützen, steht
die **Referenz-Implementierung** (Server, Client, Vermittler, Portal,
Android-App) unter der **GNU Affero General Public License v3
(AGPL-3.0-or-later)**. Diese Lizenz schließt die Cloud-Lücke: Wer den
Vermittlungsdienst (`relay.php`) modifiziert oder als kommerziellen
Netzwerkdienst anbietet, ist rechtlich verpflichtet, den modifizierten
Quellcode offenzulegen.

Die beiden **Spezifikations-Dokumente**
[`AHPT-1-Spec.md`](AHPT-1-Spec.md) und [`ABGRENZUNG.md`](ABGRENZUNG.md)
stehen davon abweichend unter **CC BY 4.0**, damit unabhängige
Implementierungen des Protokolls eine eigene Lizenz ihrer Wahl verwenden
können, ohne dass das Protokoll selbst in eine fremde Lizenz gezogen
würde.

Für die Weiterentwicklung ist eine native, hochperformante Go-Variante
vorgesehen, sowie eine installationsfreie `.exe` für Windows-Heimserver —
beides bislang eigene Vorhaben, noch ohne veröffentlichten Quelltext.
Damit steht ein getestetes, dokumentiertes Protokoll bereit, das genau
das leistet, wofür es gebaut wurde: einen Heimserver hinter DS-Lite und
CGNAT erreichbar machen, ohne Portfreigabe, DynDNS oder gemieteten Server.

---

## 6. Verwandte und frühere Arbeiten

*Ergänzt am 30.12.2026.*

Ehrlichkeit über den Stand der Technik gehört zu einem seriösen Protokoll.
Die Grundidee *„Agent baut ausgehende Verbindung auf, Rendezvous liegt
bei einem Dritten"* ist alt und existiert in zahlreichen Ausprägungen seit
mindestens Mitte der 1990er Jahre. Die folgenden Vorarbeiten sind dem
Autor bekannt und werden hier namentlich genannt, damit niemand den
irrtümlichen Eindruck gewinnt, AHPT sei die Erfindung des Grundprinzips.

**Outbound-only als Firewall-Umgehung:**

* **SSH Reverse Tunnel (`ssh -R`)** — seit SSH-1 Mitte der 1990er Jahre.
  Der Client baut eine ausgehende Verbindung zu einem SSH-Server auf;
  dieser kann durch den geöffneten Kanal eingehende Verbindungen
  zurückreichen. Unterscheidet sich von AHPT darin, dass die
  Gegenstelle einen SSH-Server mit öffentlicher IP betreibt.
* **GoToMyPC (2001), LogMeIn (2003)** — kommerzielle
  Remote-Desktop-Lösungen, die genau deshalb entstanden, weil
  Firmen-Firewalls eingehende Verbindungen blockierten.
  Verwendeten HTTP-Polling über spezialisierte Anbieter-Infrastruktur.
* **Hamachi (2004), Tailscale, ZeroTier** — Mesh-VPNs mit
  Hole-Punching und Anbieter-gehostetem Control-Plane plus
  Relay-Fallback.
* **ngrok (2013), Cloudflare Argo/Tunnel (2018)** — aktuelle
  Ausprägungen desselben Musters, mit spezialisiertem
  Tunnel-Anbieter als notwendigem Infrastrukturdienst.
* **GNU httptunnel (1999)** — kapselt beliebigen TCP-Verkehr in
  HTTP-Requests/Responses, um Firewalls zu umgehen; einer der frühesten
  publizierten Vertreter des "Daten in HTTP verstecken"-Musters.
* **Reverse HTTP (`draft-lentczner-rhttp-00`, 2009)** — formaler
  Entwurf, HTTP-Rollen über dieselbe Verbindung umzukehren, damit
  Clients von außen erreichbar werden.

**HTTP-Polling als Transport für asynchrone Nachrichten:**

* **Comet / Reverse AJAX (~2000)** — Browser hält eine HTTP-Anfrage
  offen oder pollt wiederholt, damit der Server pushen kann.
* **BOSH — *Bidirectional-streams Over Synchronous HTTP*** (XMPP
  Extension Protocol XEP-0124, 2002–2005) — vollständige
  XMPP-Sitzungen über HTTP-Long-Polling. Konzeptionell AHPT sehr nahe;
  wird seit über zwei Jahrzehnten in Jabber-Clients eingesetzt.
* **Bayeux Protocol (Dojo Foundation, 2007)** — formalisiertes
  Comet-Protokoll.

**Rendezvous über geteilten Speicher:**

* **IMAP/SMTP-Tunneling** — Nutzung von E-Mail-Postfächern als
  Nachrichtenablage für asynchrone Kommunikation, in Nischenprojekten
  seit den späten 1990er Jahren bekannt.
* **Dead-Drop-Filesystems** — das Konzept geteilter
  Ablageorte zwischen zwei Parteien, die nicht direkt kommunizieren,
  ist uralt (ursprünglich nachrichtendienstliche Praxis) und wurde in
  der IT in vielen informellen Varianten umgesetzt.

**Was AHPT innerhalb dieser Familie beiträgt:**

AHPT ist keine Erfindung des Grundmusters, sondern eine spezifische
Ausprägung, die sich von den oben genannten Vorarbeiten in **zwei
Eigenschaften** unterscheidet, die soweit dem Autor bekannt vor September
2026 in dieser Kombination nicht formal spezifiziert waren:

1. **Allzweck-Webspace als Vermittler.** Das eigentliche
   Unterscheidungsmerkmal gegenüber ngrok, Cloudflare Tunnel, BOSH und
   GoToMyPC ist **nicht**, dass bei AHPT beide Seiten ausgehende
   Verbindungen aufbauen — das tun sie bei jenen Protokollen ebenfalls,
   nur der jeweilige Rendezvous-Server lauscht öffentlich. Der
   Unterschied liegt darin, **was** dieser Rendezvous-Server ist. BOSH
   braucht einen BOSH-fähigen XMPP-Server, ngrok braucht
   ngrok-Server-Software, Cloudflare Tunnel braucht das
   Cloudflare-Netzwerk. AHPT verlangt ausschließlich das, was jeder
   gewöhnliche Webspace mit PHP und statischer Dateiauslieferung ohnehin
   bietet — kein zu AHPT spezialisierter Daemon, keine proprietäre
   Infrastruktur, keine Anmeldung bei einem spezialisierten Anbieter.
2. **Formal spezifiziert.** Mit [`AHPT-1-Spec.md`](AHPT-1-Spec.md)
   (Freigabefassung 1.0.1 vom 29.12.2026) liegt eine implementierungs-
   neutrale, in RFC-2119-Diktion geschriebene Protokollspezifikation vor,
   gegen die unabhängige Umsetzungen entstehen können. Für die oben
   genannten verwandten Konzepte existieren teilweise XEPs (BOSH),
   Internet-Drafts (Reverse HTTP), Blogposts und Referenzcode, aber nach
   Kenntnis des Autors keine normative Spec speziell für diese
   Ausprägung — "inhaltsblinder Allzweck-Webspace als Rendezvous".

**Was AHPT ausdrücklich nicht beansprucht:**

* Nicht das Grundprinzip „Outbound-only mit Rendezvous-Punkt". Das ist
  seit Jahrzehnten Stand der Technik.
* Nicht die Erfindung des HTTP-Pollings. Comet und BOSH sind Prior Art.
* Nicht die Erfindung asynchroner Dateiablagen als Transport. Dead
  Drops sind Jahrhunderte älter als Computer.
* Nicht patentierbare Neuheit im Patent-rechtlichen Sinn. Die
  Komponenten sind alle bekannt; AHPT kombiniert sie zu einer
  spezifischen, dokumentierten Form.

Was AHPT beansprucht, ist **Autorenschaft des Dokuments AHPT-1-Spec.md**,
**Autorenschaft der konkreten Design-Entscheidungen innerhalb dieser Spec
(Chunking mit `disk`-Hash, ETag-Workaround mit `folge` und
`UNBEDINGT_NACH`, Zwei-Listen-Lifecycle, Grenzwert-Invarianten)**,
**Autorenschaft der Referenz-Implementierung**, sowie den **Namen
„AHPT" / „Asymmetric HTTP Polling Tunnel"**.

Diese Einordnung wird hier bewusst geleistet, damit die Spezifikation
nicht in dem Ruf steht, Vorarbeiten zu übergehen. Wer eine weitere
Vorarbeit kennt, die hier fehlt, wird um Hinweis gebeten (Issue im
Repository oder direkter Kontakt).

## Die Werkstatt hinter AHPT

AHPT entstand am 02. September 2026 als Antwort auf ein klares
Alltagsproblem: Fernzugriff auf Dienste zuhause, wenn der eigene
Anschluss hinter CG-NAT liegt und kein kommerzieller Tunnel-Anbieter
in die Hand genommen werden soll. Die Entwurfsdatei des ersten Tages,
`Zukunftsmusik.txt`, enthielt bereits die komplette Roadmap, die in
dieser Spec und der ersten Referenz-Implementierung umgesetzt ist:
Ende-zu-Ende-Verschlüsselung, blockweises Chunking, Handler-Plugins
mit Pfad-Whitelist, die Latenzanalyse 1,5-3 Sekunden Round-Trip und
sogar den Namensvorschlag „AsymTunnel", aus dem AHPT wurde.

AHPT ist nicht das erste Protokoll derselben Werkstatt. Am 28. Juni
2026 erschien [OWLP](https://github.com/Innobytix-IT/owlp) als
„Open WebLLM Protocol" — ein Discovery- und Mesh-Networking-Standard
für Browser-native LLM-Nodes, mit einer PHP-Signaling-Datei als
„dummem Broker" auf gewöhnlichem Shared Hosting und einer
Null-Abhängigkeits-Installation (eine Datei hochladen, fertig). AHPT
ist ein eigenständiges Projekt für einen anderen Problembereich, erbt
aber von OWLP genau dieses Muster: Broker auf beliebigem Webspace,
keine spezielle Infrastruktur, der Vermittler sieht die Nutzlast
nach dem Handshake nicht. Was bei OWLP durch WebRTC-DataChannels
sichergestellt ist, leistet bei AHPT Noise IK. Dass einige
Entwurfs-Entscheidungen hier so schnell gefunden werden konnten,
erklärt sich daraus, dass die Werkstatt sie an anderer Stelle
bereits erprobt hatte.
