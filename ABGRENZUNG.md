# AHPT — Abgrenzung zu bestehenden Lösungen

**Datum:** 29.12.2026.
**Dokumentfassung:** 1.3 (Freigabefassung, kosmetischer Schliff nach zweiter externer Gegenprüfung).
**Autor:** Manuel Person, InnoBytix-IT.
**Zweck:** Dieses Dokument beantwortet die Frage *"Warum AHPT, wenn es doch X gibt?"* für die zehn am häufigsten genannten Alternativen. Jeder Abschnitt nennt, was die Alternative leistet, was sie voraussetzt und wodurch sich AHPT unterscheidet.

## Einordnung in einem Satz

> **AHPT ist die einzige der hier verglichenen Lösungen, die am Heim-Gerät weder eine öffentliche IP-Adresse noch einen eingehenden Dienst-Port verlangt, keinen dauerhaft lauschenden Server-Prozess betreibt und als Rendezvous-Punkt mit einem beliebigen, inhaltsblinden Webspace auskommt — ohne dass ein spezialisierter Tunnel-, Cloud- oder Mesh-Anbieter dazwischensteht.**

Alle anderen Lösungen erfüllen mindestens eine dieser Bedingungen nicht.

### Was AHPT dennoch braucht, offen genannt

- **Einen Webspace.** AHPT benötigt einen beliebigen PHP-fähigen Webspace mit statischer Dateiablage. Das ist ein Fremd-Dienst mit öffentlicher IP, nur nicht am Heim-Gerät des Nutzers.
- **Minimale Webspace-Administration.** Der Nutzer lädt `relay.php` und eine `.htaccess` hoch, setzt ein Geheimnis in `relay_token.php`, wählt und zahlt ggf. den Hoster. Das ist kein Null-Aufwand, aber es ist **keine Server-Administration**: kein Linux-VPS, kein PHP-Update, kein Reverse-Proxy, kein TLS-Zertifikat, keine Datenbank, kein Dauerprozess.
- **Ein Heim-Gerät.** Der Agent läuft irgendwo zu Hause (Raspberry Pi, Mini-PC, Thin-Client). Stromkosten und Anschaffung liegen beim Nutzer.
- **Vertrauen in die Transportsicherheit des Hosters.** Der Vermittler ist inhaltsblind (`v=1` sendet Klartext, AHPT/2 wird Noise IK bringen), aber er sieht Marken, Zeiten und Paketgrößen. Ein bösartiger Hoster kann diese Metadaten auswerten, und bei Shared Hosting können Nachbarn auf demselben System ggf. die Geheimnis-Datei lesen.

Was AHPT **nicht** verlangt und was alle Alternativen zumindest teilweise verlangen:

- Keine öffentliche IPv4 **am Heim-Anschluss**.
- Keinen eingehenden Dienst-Port am Heim-Gerät.
- Keinen zu AHPT spezialisierten Fremd-Dienst (ngrok, Cloudflare, Tailscale-Control-Plane, Nextcloud-SaaS). Jeder gewöhnliche Webspace reicht.
- Keinen dauerhaft lauschenden Server-Prozess am Heim-Gerät.
- Keinen Konto-Lock-in beim Rendezvous-Anbieter. Webspace-Wechsel ist Minuten-Arbeit.

Diese Kombination ist das, was AHPT in der Vergleichsmatrix allein macht.

## 1. Direkte Erreichbarkeit mit öffentlicher IPv4

**Typische Umsetzung:** Router mit Port-Weiterleitung, DynDNS, Let's-Encrypt-Zertifikat, eigener Dienst auf Port 443.

**Voraussetzungen:**
- Öffentliche IPv4-Adresse am Internetanschluss (nicht bei DS-Lite, CG-NAT, 5G/LTE-Homespot, vielen Mobilfunk-Routern, den meisten Studentenwohnheimen, Gastnetzen).
- Konfigurationsrechte am Router.
- Fachkenntnis in Firewall- und TLS-Konfiguration.

**Hinweis zu IPv6:** Ein vorhandenes öffentliches IPv6-Präfix löst das Problem in der Praxis selten. Viele Mobilfunk-, Hotel-, Gast- und Firmennetze liefern den Besucher-Geräten weiterhin kein IPv6, Heim-Router blockieren eingehendes IPv6 standardmäßig, und Provider-Präfixe wechseln periodisch — jeder dieser drei Punkte reicht aus, um den Dienst unerreichbar zu machen.

**Gegen was es schützt:** nichts strukturell — der Dienst ist öffentlich erreichbar und damit permanenter Angriffsvektor.

**Unterschied zu AHPT:**
- AHPT braucht keine öffentliche IP am Heim-Anschluss.
- AHPT braucht keinen Router-Zugriff.
- AHPT hat keinen eingehenden Port am Heim-Gerät, also keine CVE-Angriffsfläche dort.
- AHPT hat dafür Polling-Latenz (ca. 1–2 s) und begrenzten Durchsatz (gemessen ~18 Mbit/s netto).

**Wofür besser als AHPT:** Alles, was synchrone, latenzkritische oder bandbreitenhungrige Dienste braucht (Video-Call, Live-Streaming, Remote-Desktop).

## 2. ngrok, Cloudflare Tunnel, FRP

**Typische Umsetzung:** Lokaler Agent baut persistente ausgehende Verbindung zu einem gehosteten Reverse-Proxy auf. Dessen öffentliche Adresse ist der Zugangspunkt.

**Voraussetzungen:**
- Konto beim Anbieter (ngrok: kostenfrei oder zahlungspflichtig; Cloudflare: kostenfrei, DNS-Einbindung; FRP: eigener Server mit öffentlicher IP nötig).
- Permanenter Agent-Prozess, oft mit Rechten auf lokalen Ports.
- Vertrauen in den Anbieter: er sieht und vermittelt allen Verkehr; TLS terminiert bei beiden Anbietern der Betreiber.

**Unterschied zu AHPT:**
- Kein **zu AHPT spezialisierter** Dienstanbieter nötig. AHPT nutzt stattdessen einen gewöhnlichen Webspace, der nichts von AHPT weiß und auswechselbar ist.
- Kein Vertrauensverhältnis zu einem Tunnel-Betreiber, der den Protokollinhalt kennt; der Vermittler ist inhaltsblind und sieht nur Dateien, deren Semantik er nicht kennt.
- Kein Konto-Lock-in; wechselt der Webspace, zieht der Agent einfach um.

**Wofür besser als AHPT:** Wenn der zu tunnelnde Dienst ein klassischer HTTP-Server mit Live-Verhalten ist (z. B. ein lokal laufender Webshop), den Besucher mit unveränderter Software erreichen sollen.

## 3. Nextcloud, ownCloud, Seafile (selbst-gehostet)

**Typische Umsetzung:** Vollwertiger persistenter Server-Prozess (PHP-FPM, Datenbank, Reverse-Proxy), öffentlich erreichbar unter eigener Domain.

**Voraussetzungen:**
- Server mit öffentlicher IP **oder** gehostetes Angebot (nextcloud.com, Managed Nextcloud bei Hostern).
- Linux-Administrationskenntnisse (Updates, Backups, PHP-Tuning, Redis, Cron).
- Zertifikatspflege (Let's Encrypt, Reverse-Proxy).

**Was Nextcloud liefert, was AHPT nicht liefert:**
- Riesiger Feature-Umfang (Office, Kalender, Kontakte, Video-Calls, 200+ Apps).
- Delta-Sync bei Dateiänderungen.
- Echtzeit-Collaboration.
- Enterprise-Ökosystem (SSO, LDAP, AD, SAML, Audit-Logs).
- Mobile Apps auf Produktionsreife.

**Unterschied zu AHPT:**
- AHPT verlangt keine öffentliche IP am Heim-Gerät und keine Zertifikats-Verwaltung.
- AHPT kann auf einem 10-Watt-Thin-Client ohne weitere Infrastruktur laufen.
- AHPT betreibt keinen permanenten Dienstprozess auf dem Heim-Gerät; der Agent holt ab, bedient, legt ab und schläft.
- AHPT hat keinen eigenen öffentlich erreichbaren Server, der durch CVEs angreifbar wäre.
- Beide Lösungen verlangen Wartungsarbeit, aber auf vollständig unterschiedlichen Niveaus: Nextcloud braucht einen Admin, AHPT einen Webspace-Nutzer.

**Fazit:** AHPT ist kein Nextcloud-Ersatz im Feature-Sinn. Es ist eine Antwort für die große Nutzergruppe, die Nextcloud strukturell nicht erreichen kann, weil der Anschluss keine öffentliche IP hat oder der Nutzer keinen Server administrieren möchte.

## 4. WireGuard, OpenVPN

**Typische Umsetzung:** Verschlüsselter Netzwerktunnel zwischen zwei Endpunkten. Danach spricht der entfernte Client den Heim-Dienst, als wäre er im lokalen Netz.

**Voraussetzungen:**
- Mindestens ein Endpunkt braucht eine öffentliche IP (sonst geht WireGuard nicht ohne Hilfs-Relay).
- Konfiguration auf beiden Seiten (Keypairs, AllowedIPs, Routing).
- VPN-Client auf jedem Besuchergerät.

**Unterschied zu AHPT:**
- AHPT verlangt keine öffentliche IP am Heim-Gerät und auch nicht am Besuchergerät.
- AHPT braucht keinen VPN-Client; Besucher sprechen den Vermittler mit gewöhnlichem HTTPS an.
- AHPT exponiert kein Netzwerk-Segment, nur definierte Dienst/Aktion-Paare.

**Wofür besser als AHPT:** Wenn der Besucher in alle lokalen Dienste hineinspricht, nicht nur in eine kuratierte Teilmenge; wenn Latenz kritisch ist; wenn Bandbreite wichtig ist.

## 5. Tailscale, ZeroTier, Yggdrasil

**Typische Umsetzung:** Mesh-VPN mit koordinierenden Servern (Tailscale/ZeroTier: zentrales Control-Plane; Yggdrasil: dezentraler Mesh-Overlay). NAT-Traversal über Hole-Punching.

**Voraussetzungen:**
- Konto bei Tailscale/ZeroTier (deren Infrastruktur sieht alle Metadaten, nicht aber Inhalte).
- Permanenter Agent auf jedem teilnehmenden Gerät.
- Bei symmetrischem NAT (manche Mobilfunk-Router) fällt das Hole-Punching aus; der Verkehr läuft über Relays des Anbieters.
- Yggdrasil: peer-Konfiguration manuell, keine klassischen Services ohne IPv6.

**Unterschied zu AHPT:**
- AHPT braucht keinen spezialisierten Mesh-Anbieter, nur einen Webspace. Beides sind Fremd-Dienste, aber ein Webspace ist Allzweck und beliebig austauschbar; ein Tailscale-Konto ist proprietär und wechselbar nur um den Preis des Neuaufbaus.
- AHPT braucht keinen Agent auf dem Besuchergerät; das Portal läuft im Browser.
- AHPT funktioniert auch hinter symmetrischem NAT, in Gastnetzen und bei DS-Lite ohne besondere Vorkehrungen.
- Mesh-VPNs geben dem Besucher Netzwerk-Zugriff; AHPT gibt ihm nur Zugriff auf konfigurierte Dienste.

**Wofür besser als AHPT:** Wenn mehrere Geräte des Nutzers transparent miteinander reden sollen, nicht nur ein Besucher einen Heim-Dienst erreicht. Tailscale ist das richtige Werkzeug für "mein Laptop soll meinen Heim-NAS über alle Protokolle hinweg wie lokal sehen".

## 6. Reines WebDAV (GMX, HiDrive, Nextcloud WebDAV)

**Typische Umsetzung:** WebDAV-Server als persistente Ablage. Clients schreiben und lesen direkt.

**Voraussetzungen:**
- Konto beim WebDAV-Anbieter.
- Anwendungsspezifisches Passwort (falls 2FA aktiv).

**Was WebDAV allein nicht leistet:**
- Keine Semantik für "Frage und Antwort" — es ist eine reine Dateiablage.
- Keine Benachrichtigung über neue Dateien — pollen oder gar nichts.
- Keine End-zu-End-Verschlüsselung — Inhalte liegen klar auf dem Anbieter-Speicher.
- Keine Trennung "wer schreibt was wohin" — jeder authentifizierte Client sieht alles.

**Unterschied zu AHPT:**
- AHPT definiert ein Konversationsmuster (Frage → Antwort), nicht nur eine Ablage.
- AHPT trennt öffentliche Warteschlange (nur Marken) von gezielter Zustellung je Vorgang (Antwort-Datei pro Marke; in `v=1` jedoch noch ohne Transport-Vertraulichkeit — Ende-zu-Ende-Vertraulichkeit folgt in AHPT/2).
- AHPT lässt Noise-IK-Verschlüsselung zu (ab AHPT/2).
- Dafür braucht AHPT PHP am Vermittler (reines WebDAV reicht nicht; `cloud3000/` verwendet WebDAV als zusätzlichen Transport, nicht als Ersatz).

**Wofür besser als AHPT:** Wenn es wirklich nur um Dateiaustausch zwischen Geräten eines Nutzers geht und keine Dienst-Semantik gebraucht wird.

## 7. IMAP als Transport

**Typische Umsetzung:** E-Mail-Konto als asynchrone Nachrichtenablage. Agent liest Postfach, antwortet per SMTP, Besucher schickt E-Mail und wartet.

**Voraussetzungen:**
- E-Mail-Konto bei einem Anbieter mit IMAP-Zugriff.
- Oft zusätzliche Konfiguration für automatisierten Zugriff (anwendungsspezifisches Passwort, OAuth).

**Unterschied zu AHPT:**
- IMAP ist für Menschen-Konversationen optimiert; Durchsatz und Retention sind nicht für Maschinen-Verkehr gedacht.
- Anti-Spam-Filter greifen oft fälschlich.
- Keine Semantik für Stückelung oder Fortschrittsverfolgung.
- AHPT ist ähnlich kostengünstig (Webspace ist oft im Mail-Vertrag enthalten), aber auf den Anwendungsfall zugeschnitten.

## 8. Matrix / XMPP (als asynchrone Nachrichtenträger)

**Typische Umsetzung:** Federierte Messaging-Protokolle. Clients melden sich an, Server speichern.

**Voraussetzungen:**
- Konto auf einem Homeserver (fremd oder selbst betrieben).
- Fachkenntnis: wenn selbst-betrieben, siehe Nextcloud-Anforderungen.
- Vertrauen in Homeserver oder Ende-zu-Ende-Verschlüsselung dort.

**Unterschied zu AHPT:**
- Matrix ist für mehrparteilichen Dialog gebaut; AHPT für Punkt-zu-Punkt-Dienstabruf.
- AHPT braucht keinen Homeserver; ein leerer Webspace mit PHP reicht.
- Matrix' Ende-zu-Ende-Verschlüsselung ist ausgereifter; AHPT/1 hat keine, AHPT/2 wird Noise IK haben.

**Wofür besser als AHPT:** Mehrbenutzer-Chat, Räume, Verlauf, Medien-Sharing mit sozialer Komponente.

## 9. Dropbox, Google Drive, iCloud, OneDrive

**Typische Umsetzung:** Zentralisierter Cloud-Dienst mit nativen Clients.

**Voraussetzungen:**
- Konto beim Anbieter.
- Akzeptanz der Nutzungsbedingungen.
- Bei größeren Datenmengen: Abo.

**Unterschied zu AHPT:**
- AHPT legt keine Daten dauerhaft bei einem Dritten ab (nur kurzlebiger Vorgangs-Zwischenspeicher, TTL 120 s je Phase, zusammen also maximal ca. 240 s).
- AHPT hat keine Abonnementgebühren für das Protokoll selbst; Webspace-Kosten hängen vom gewählten Hoster ab und sind oft null (Freehoster, Mail-Vertrags-Beilage).
- AHPT hat keinen Anbieter-Lock-in; fällt der Webspace dauerhaft aus, wechselt der Nutzer den Anbieter. (Spec §3.2 benennt den Vermittler dennoch ehrlich als Verfügbarkeits-Abhängigkeit: ein akut ausgefallener Hoster unterbricht laufende Vorgänge.)
- Dafür: keine millionenfach erprobte Mobile-App, keine Kalender-/Office-Integration.

**Wofür besser als AHPT:** Alles, wo die Mobile-App-Erfahrung und die Geräte-übergreifende Daten-Dauer-Synchronisation den Ausschlag geben.

## 10. HTTP-Long-Polling, Server-Sent Events, WebSockets

**Typische Umsetzung:** Protokoll-Primitive für asynchrone Server-zu-Client-Kommunikation.

**Voraussetzungen:**
- Server, der eingehende Verbindungen aufrechterhalten kann (persistenter Prozess, offener Port).

**Unterschied zu AHPT:**
- Diese Primitive brauchen einen eingehenden Dienst. AHPT braucht ausschließlich ausgehende.
- Sie sind Bausteine; AHPT ist ein fertiges Protokoll mit klaren Semantik-Vorgaben.
- Sie lassen sich auf einem gewöhnlichen Webspace mit nur statischen Dateien und kurzlaufenden PHP-Requests nicht einsetzen; AHPT ist bewusst Polling-basiert, weil der Vermittler zustandslos ist.

## 11. Was der Vermittler sieht — und was nicht

AHPT ist kein "deine Daten bleiben ausschließlich bei dir"-Protokoll. Die Nutzlast fließt durch den Vermittler (den Webspace, das WebDAV-Konto, den PHP-Relay). Der Unterschied zu einer Cloud-Fernzugriffs-Lösung liegt nicht darin, **dass** ein Dritter beteiligt ist, sondern darin, **was** er sehen kann.

**Was der Vermittler in jedem Fall sieht** (unvermeidbar, auch mit Noise IK):

- Dass überhaupt eine Verbindung läuft (PUT/GET-Zugriffe auf dem Rendezvous-Pfad).
- Dateinamen des Austauschs (`anfrage_<zufallshex>.json`, `antwort_<zufallshex>.json`).
- Dateigrößen und Zeitstempel.
- Die IP-Adressen beider Seiten (Agent und Client) bei jedem Zugriff.
- Aus Zeitstempel und Größe ableitbare Verkehrsmuster (Anwesenheit, Nutzungstakt, Lastspitzen).

**Was der Vermittler bei einer AHPT/1-Rohnutzlast sieht** (ohne zusätzliche Verschlüsselungsschicht):

- Den vollständigen Klartext-Inhalt jeder Anfrage und Antwort.
- Welche Dienste gerufen wurden, welche Zustände abgefragt wurden.
- Die Namen der Entitäten, Aliase und Parameter.

**Was der Vermittler bei einer AHPT/1-Nutzlast mit Noise-IK-Schicht nicht mehr sieht** (wie z.B. in der Home-Assistant-Integration oder `cloud3000`):

- Den Inhalt der Anfragen und Antworten.
- Welche Entitäten, Dienste, Aliase existieren.
- Welche Werte geschaltet oder abgerufen wurden.
- Pubkeys, Nonces und Session-Details (nur die Rahmen-Bytes sind sichtbar).

**Faire Einordnung im Vergleich:**

- **Nabu Casa, Cloudflare Tunnel, ngrok:** Betreiber terminiert TLS und sieht Inhalt **und** Metadaten.
- **AHPT/1 Rohnutzlast über WebDAV:** Hoster sieht Inhalt **und** Metadaten (deshalb nur für nicht-sensible Nutzlasten; der Hoster steht dennoch nicht auf AHPT spezialisiert).
- **AHPT/1 + Noise IK (Standard in HA-Integration und `cloud3000`):** Hoster sieht **nur** Metadaten. Inhalt bleibt beim Nutzer.
- **WireGuard, Tailscale:** vergleichbares Metadaten-Niveau wie AHPT+Noise IK; die Metadaten sehen UDP-Zwischenstationen statt WebDAV-Logs.

Wer bereit ist, einem E-Mail-Anbieter mit seinen E-Mails zu vertrauen, kann ihm auch mit AHPT-Metadaten vertrauen — es ist dieselbe Metadaten-Ebene. Wer das nicht möchte, wählt einen eigenen Webspace statt eines Gratis-Postfachs; die Metadaten liegen dann beim eigenen Hoster.

## Zusammenfassende Tabelle

| Lösung                 | Öffentliche IP **am Heim-Gerät** | Dauerhaft lauschender Dienst-Port **am Heim-Gerät** | Spezialisierter Fremd-Dienst   | Monatliche Mindestkosten |
|------------------------|:-------------------------------:|:---------------------------------------------------:|:-----------------------------:|:------------------------:|
| Direkte Erreichbarkeit | **ja**                          | **ja**                                              | nein                          | ca. 0 € + Router-Admin   |
| ngrok / Cloudflare     | nein                            | nein                                                | **ja** (Tunnel-Anbieter)      | 0–20 €                   |
| Nextcloud selbst-host  | **ja**                          | **ja**                                              | nein                          | ca. 5–20 €               |
| Nextcloud gehostet     | nein                            | nein                                                | **ja** (Nextcloud-Hoster)     | 5–20 €                   |
| WireGuard              | mindestens 1 Seite              | **ja** (UDP, eine Seite)                            | nein                          | 0 €                      |
| Tailscale / ZeroTier   | nein                            | nein                                                | **ja** (Control-Plane)        | 0 € (klein) bis 10 €+    |
| Dropbox / Drive        | nein                            | nein                                                | **ja** (Cloud-Anbieter)       | 0–10 €                   |
| **AHPT**               | **nein**                        | **nein**                                            | **nein** (nur Allzweck-Webspace) | **0–3 €** (Webspace + Strom) |

**Lesehinweis zur Spalte "lauschender Dienst-Port":** gemeint ist ein Port am Heim-Gerät, der eingehende Verbindungen aus dem öffentlichen Internet annimmt. Ein Agent, der ausschließlich ausgehende Verbindungen aufbaut (wie der AHPT-Agent und auch ngrok/Cloudflare-Tunnel), zählt hier **nicht** als lauschender Dienst, selbst wenn er im Sekundentakt pollt. Der Unterschied ist die Richtung der Verbindung, nicht die Dauer des Prozesses.

**Lesehinweis zur Zeile "AHPT":** ein Allzweck-Webspace ist kein zu AHPT spezialisierter Dienst; er weiß nichts vom Protokoll, wechselt binnen Minuten, und ist in vielen Fällen als Beigabe zum E-Mail-Vertrag kostenlos vorhanden. Er ist dennoch ein Fremd-Dienst, der eine öffentliche IP hat und vom Nutzer minimal administriert werden muss (Dateien hochladen, Geheimnis setzen).

## Die AHPT-Nische in einem Satz

Für Haushalte hinter CG-NAT, DS-Lite oder sonstigem gemeinsamen IPv4-Ausgang, die einen eigenen Dienst betreiben wollen, ohne dafür einen zu ihrem Tunnel- oder Cloud-Bedarf spezialisierten Fremd-Anbieter zu beauftragen, ohne einen eingehenden Port am Heim-Gerät zu öffnen und ohne eine Cloud zu abonnieren, ist AHPT heute die einzige lauffähige Antwort, die nur einen gewöhnlichen Webspace als Rendezvous-Punkt verlangt.

Diese Positionierung ist nicht "besser als X auf allen Achsen". Sie ist "die einzige, die unter dieser spezifischen Constraint-Kombination funktioniert". Das reicht, um eine echte Zielgruppe zu bedienen, ohne gegen Nextcloud oder Dropbox in deren Feld anzutreten.

## Ehrliche Nicht-Vorteile

Damit diese Abgrenzung nicht als Werbung gelesen wird, fünf Punkte, bei denen AHPT **nicht** vorne liegt:

- **Keine Mobile-App auf Produktionsreife.** Die Android-APK ist 0.x. iOS fehlt.
- **Kein Delta-Sync, kein Streaming, keine Echtzeit-Collaboration.** Für Fotos ja, für Video-Calls nein.
- **Noise-IK-Schicht ist optional, nicht in AHPT/1 selbst vorgeschrieben.** Rohe AHPT/1-Nutzlasten liegen klar auf dem Webspace; die Noise-IK-Schicht wird in Referenz-Implementierungen (`cloud3000`, Home-Assistant-Integration) **oben drauf** gelegt. Ein AHPT/1-Deployment ohne diese Schicht muss das offen benennen.
- **Nur eine Referenz-Implementierung.** Bis die zweite (Go) steht, lebt das Protokoll vom Python-Code.
- **Durchsatz ca. 18 Mbit/s netto.** Nextcloud direkt schlägt das um Faktor 5–10.

Diese Punkte sind der Grund, warum die Nische präzise umrissen sein muss und AHPT nicht als Universalersatz vermarktet wird.

---

*Ende Abgrenzung, Fassung 1.4 vom 30.12.2026 (§11 "Was der Vermittler sieht" ergänzt, Noise-IK-Position geschärft).*
