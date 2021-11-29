# CNT Projekt

Wir haben uns überlegt, was wir im Rahmen dieses CNT Cloud Projektes anhand der gegebenen Anforderungen machen könnten, was vielleicht sogar in einem echten Business Case verwendet werden könnte bzw. so nah kommt, damit wir etwas davon mitnehmen können.

Wir haben uns am Beispiel mit einem Webshop bedient und uns überlegt, wie dieser Skalierbar aufgebaut werden kann und haben zumindest einen Teil davon aufgebaut.

Somit haben wir uns entschieden mit den 3 Cloud Plattformen AWS, Azure und die TBZ eigene MaaS zu arbeiten und eine von uns bereits erstellte Website über einen Loadbalancer zur Verfügung zu stellen. Mit einem DNS wollten wir eine Namensauflösung erreichen, welches am Schluss jedoch nicht geklappt hat.


Hier nun die Dokumentation zu den gegebenen Kompetenzpunkten:

# Kompetenzen D

### D1
**Ich kenne Metal as a Service | Ich kann Metal as a Service erklären, mit Dokumentation | Ich kann Metal as a Service mit Beispielen erklären**

Metal as a Service (MAAS) ist eine Software, um einfach Hardware-Server einzurichten. Der Name soll ausdrücken, dass hiermit das Einrichten von physischen Servern so einfach ist wie das Einrichten von Servern in der Cloud.

### D2
**Ich kenne die Maas.io Umgebung | Ich kann eine Maas.io Umgebung aufsetzen | Ich kann weitergehende Konzepte von Maas.io einsetzen, wie Region Controller, VLANs, Monitoring etc.**

### D3
**Ich kenne VPN | Ich kann VPN einsetzen, bzw. konfigurieren | Ich kann VPN mittels Metadata konfigurieren**

VPN bedeutet Virtuelles Privates Netzwerk (aus dem Englischen „Virtual Private Network“). Eine VPN-Verbindung bietet die Möglichkeit, von aussen auf ein bestehendes Netzwerk zuzugreifen. Dabei kann es sich um ein Unternehmens- aber auch um ein privates Netzwerk handeln.

Die VPN Verbindung wird mit WireGuard gemacht.
WireGuard kann mit folgendem [Link](https://www.wireguard.com/install/) heruntergeladen werden.
Die Lehrperson hat uns die Konfigurationsdaten für WireGuard auf dem Zentralen VPN Server _**cloud.tbz.ch**_ zur zur Verfügung gestellt.
Mit den untenstehenden Befehlen wurde WireGuard auf dem MaaS installiert und konfiguriert.

* `sudo apt install -y wireguard nfs-common openssh-server` <br>
Installation von WireGuard
* `mkdir config` <br>
Erstellung des Verzeichnis "config"
* `sudo mount -t nfs 10.0.40.8:/data/config config` <br>
Das Verzeichnis data/config von der IP Adresse 10.0.40.8 wird auf das Verzeichnis config gemountet
* `tar xvzf config/wireguard/wg4.38.tgz 08.conf` <br>
Entpackt die gezippte Datei
* `sudo mv 08.conf /etc/wireguard/wg0.conf` <br>
Verschiebe die Datei 08.conf nach /etc/wireguard/wg0.conf
* `sudo systemctl enable wg-quick@wg0.service` <br>
Aktiviert den Dienst
* `sudo systemctl start wg-quick@wg0.service` <br>
Startet den Dienst

### D4
**Ich kann eine abgesicherte Cloud Umgebung aufsetzen | Ich kann eine abgesicherte Hybrid Cloud Umgebung aufsetzen | Ich kann eine abgesicherte Multicloud Umgebung aufsetzen**

***
# Kompetenzen E

### E1
**Ich kenne Service Discovery | Ich kann Service Discovery erklären | Ich kann die Service Discovery Umsetzungen einsetzen und dokumentieren**

***
# Kompetenzen F

### F1
**Ich kenne Konzepte für die Persistenz von Daten | Ich kann Persistenz in Maas.io integrieren | Ich kann Persistenz und Sicherung der Daten implementieren und dokumentieren**