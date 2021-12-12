# CNT Projekt

Wir haben uns überlegt, was wir im Rahmen dieses CNT Cloud Projektes anhand der gegebenen Anforderungen machen könnten, was vielleicht sogar in einem echten Business Case verwendet werden könnte bzw. so nah kommt, damit wir etwas davon mitnehmen können.

Wir haben uns am Beispiel mit einem Webshop bedient und uns überlegt, wie dieser Skalierbar aufgebaut werden kann und haben zumindest einen Teil davon aufgebaut.

Somit haben wir uns entschieden mit den 3 Cloud Plattformen AWS, Azure und die TBZ eigene MaaS zu arbeiten und eine von uns bereits erstellte Website über einen Loadbalancer zur Verfügung zu stellen. Mit einem DNS wollten wir eine Namensauflösung erreichen, welches am Schluss jedoch nicht geklappt hat.


Hier nun die Dokumentation zu den gegebenen Kompetenzpunkten:

# Kompetenzen D

### D1
**Ich kenne Metal as a Service | Ich kann Metal as a Service erklären, mit Dokumentation | Ich kann Metal as a Service mit Beispielen erklären**

Metal as a Service (MAAS) ist eine Software, um einfach Hardware-Server einzurichten. Der Name soll ausdrücken, dass hiermit das Einrichten von physischen Servern so einfach ist wie das Einrichten von Servern in der Cloud.

Metal as a Service ist wie z.B. das Konzept IaaS Infrastructure as a Service wo mit vielen Computern eine "Cloud" gebaut wird womit dann einfach und dynamisch Server deployed werden können wie in einem hyperscale Konzept. 

### D2
**Ich kenne die Maas.io Umgebung | Ich kann eine Maas.io Umgebung aufsetzen | Ich kann weitergehende Konzepte von Maas.io einsetzen, wie Region Controller, VLANs, Monitoring etc.**

Wir haben in unserem TBZ Lab in der Lab umgebung eine eigene Maas.io installiert und in betrieb genommen. 

Von der Schule haben wir 4 Clients erhalten die wir selber verkabeln und ins Netzwerk einbinden mussten. Mit einem Unifi Edge Router haben wir unser eigenes Netzwerk 10.0.44.0/24 erstellt und mit einem bereits gelieferten USB Stick Ubuntu auf dem Client, welcher der Maas Rack Server werden soll, installiert. Dem Rack Server haben wir die IP 10.0.44.8 gegeben.

Als das Netzwerk konfiguriert und das Ubuntu installiert war haben wir das Maas.io mit den folgenden Befehlen installiert:

sudo add-apt-repository ppa:maas/3.0-next
sudo apt update
sudo apt upgrade -y
sudo apt install -y maas jq markdown nmap traceroute git curl wget openssh-server

Die 3 weiteren Clients wurden dann vom Maas über PXE Boot erkannt und konfiguriert. Diese haben wir dann als KVM Hosts deployed.

### D3
**Ich kenne VPN | Ich kann VPN einsetzen, bzw. konfigurieren | Ich kann VPN mittels Metadata konfigurieren**

VPN bedeutet Virtuelles Privates Netzwerk (aus dem Englischen „Virtual Private Network“). Eine VPN-Verbindung bietet die Möglichkeit, von aussen auf ein bestehendes Netzwerk zuzugreifen. Dabei kann es sich um ein Unternehmens- aber auch um ein privates Netzwerk handeln.

Die VPN Verbindung wird mit WireGuard gemacht.
WireGuard kann mit folgendem [Link](https://www.wireguard.com/install/) heruntergeladen werden.
Die Lehrperson hat uns die Konfigurationsdaten für WireGuard auf dem Zentralen VPN Server _**cloud.tbz.ch**_ zur Verfügung gestellt.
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

Um ein VPN bereits beim installieren einer Maschine zu konfigurieren hat das Maas die Möglichkeiten über "Curtin" und den Informationen, die er über die "Metadaten" erhält.

Dafür haben wir bereits vorgefertigte Wireguard Konfigurationen pro Gruppe erhalten. Diese sind in einem tar File zusammengefasst. Dieses File haben wir mit base64 konvertiert und den String im Maas unter dem Menüpunkt "AZ" als Description eingepflegt.

Nun um auf diese Informationen zugreifen zu können haben wir folgendes Cloud-Init Skript verwendet:

#cloud-config Ubuntu 18.04
debconf_selections:
 maas: |
  {{for line in str(curtin_preseed).splitlines()}}
  {{line}}
  {{endfor}}
#
late_commands:
  maas: [wget, '--no-proxy', {{node_disable_pxe_url|escape.json}}, '--post-data', {{node_disable_pxe_data|escape.json}}, '-O', '/dev/null']
  10_git: ["curtin", "in-target", "--", "sh", "-c", "apt-get -y install git curl wget jq markdown nmap traceroute"]
{{if 'cloud-init' in (node.tag_names())}}
  20_git: ["curtin", "in-target", "--", "sh", "-c", "git clone {{node.description}} /opt/lernmaas"]
  25_run: ["curtin", "in-target", "--", "sh", "-c", "cp /opt/lernmaas/cloud.cfg.d/* /etc/cloud/cloud.cfg.d/"]
{{else}}
  30_git: ["curtin", "in-target", "--", "sh", "-c", "git clone https://github.com/mc-b/lernmaas /opt/lernmaas"]
  35_run: ["curtin", "in-target", "--", "sh", "-c", "cp /opt/lernmaas/cloud.cfg.d/* /etc/cloud/cloud.cfg.d/"]
{{endif}}
  55_vwg: ["curtin", "in-target", "--", "sh", "-c", "/bin/echo {{node.zone.description}} >/opt/lernmaas/wireguard"]
  60_tag: ["curtin", "in-target", "--", "sh", "-c", "/bin/echo {{node.tag_names()}} >/opt/lernmaas/tags"]
  70_wig: ["curtin", "in-target", "--", "sh", "-c", "cd /opt/lernmaas && wget https://raw.githubusercontent.com/mc-b/lernmaas/master/services/wireguard.sh && bash -x ./wireguard.sh" ]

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