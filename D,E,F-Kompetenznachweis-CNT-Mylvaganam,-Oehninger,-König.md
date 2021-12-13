# CNT Projekt

Wir haben uns überlegt, was wir im Rahmen dieses CNT Cloud Projektes anhand der gegebenen Anforderungen machen könnten, was vielleicht sogar in einem echten Business Case verwendet werden könnte bzw. so nah kommt, damit wir etwas davon mitnehmen können.

Wir haben uns am Beispiel mit einem Webshop bedient und uns überlegt, wie dieser Skalierbar aufgebaut werden kann und haben zumindest einen Teil davon aufgebaut.

Somit haben wir uns entschieden mit den 3 Cloud Plattformen AWS, Azure und unsere eigene konfigurierte Maas im TBZ Lab Netzwerk zu verwenden und eine von uns bereits erstellte Website über einen Reverse Proxy zur Verfügung zu stellen. 

Wir haben einen persistenten NFS Share konfiguriert von welchem wir die Webseiten beziehen. Um davon ein Backup zu machen haben wir Crontab konfiguriert mit einem push Befehl in unser eigenes Repository auf Github.com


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

`sudo add-apt-repository ppa:maas/3.0-next`<br>
`sudo apt update`<br>
`sudo apt upgrade -y`<br>
`sudo apt install -y maas jq markdown nmap traceroute git curl wget openssh-server`<br>

Die 3 weiteren Clients wurden dann vom Maas über PXE Boot erkannt und konfiguriert. Diese haben wir dann als KVM Hosts deployed.

Auf dem Maas können auch VLANs konfiguriert werden um die Netze logisch zu trennen. Im Maas wird dies im Webinterface unter Subnets gemacht:<br>
Erstellen eines VLAN
![Maas VLan](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/D2/VLan.png)
Hinzufügen der Tags zur den Maschinen:
![VLan2](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/D2/VLan2.png)
![VLan3](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/D2/VLan3.png)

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

[MaasPreseed](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/configfile/MaasPreseed.yml)

Hier eine kurze Erklärung der Befehlszeilen im MaasPreseed.yml Cloud-Init Skript:

10 - Installiert benötigte Packete <br>
20 + 25 - werden ausgeführt wenn der Tag cloud-init gesetzt ist. Dann wir statt lernmaas das Repository aus dem Feld description geclont.<br>
30 - 35 - lernmaas Repository clonen und Cloud-init Scripts für Installation abstellen<br>
55 - 70 - Tags und WireGuard (aus Feld AZ) als Dateien speichern und WireGuard Installation durchführen.<br>

### D4
**Ich kann eine abgesicherte Cloud Umgebung aufsetzen | Ich kann eine abgesicherte Hybrid Cloud Umgebung aufsetzen | Ich kann eine abgesicherte Multicloud Umgebung aufsetzen**

Wir habe für diese Kompetenz auf AWS & Azure jeweils einen Websever mit folgenden Cloud-init files erstellt.<br>
[Webserver1 Cloud-Init](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/configfile/Webserver1.yml)<br>
[Webserver2 Cloud-Init](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/configfile/Webserver2.yml)

Installation von apache2 & nfs-common, nfs-common wird benötigt das man ein NFS Share mounten kann. <br>
![Cloud-Init_Webserver1_packages.png](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/D4/Cloud-Init_Webserver1_packages.png)<br>
Erstellen der Wireguard Konfiguration<br>
![Cloud-Init_Webserver1_write_files.png](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/D4/Cloud-Init_Webserver1_write_files.png)<br>
Installation von Wireguard und mounten des NFS Share für Persistenz. Da der Share unter /var/www/html gemounted ist nimmt der Webserver die Webseitendaten von NFS Share. 
![Cloud-Init_Webserver1_runcmd.png](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/D4/Cloud-Init_Webserver1_runcmd.png)


Die VMs auf Azure und AWS sind von extern nicht erreichbar (Sicherheitsgruppen) sondern nur über das Wireguard VPN.
***
# Kompetenzen E

### E1
**Ich kenne Service Discovery | Ich kann Service Discovery erklären | Ich kann die Service Discovery Umsetzungen einsetzen und dokumentieren**

Beim Service Discovery ist die Idee Services im Netzwerk anzusprechen oder zu erkennen anhand von Verbindungsinformationen. In unserem Beispiel arbeiten wir mit einem Reverse Proxy, wo wir anhand der Service Namen, Webseite1 und Webseite2, die wir als DNS Records konfiguriert haben, zugreiffen. Somit sind die Mikroservices immer über den DNS Namen abrufbar und eindeutig. 

Wir haben die DNS Einträge wie folgt auf dem MaaS eingerichtet.
![](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/E1/DNS_MaaS.png)

Auf dem MaaS haben wir auch mit dem folgendem Cloud-Init Script einen Reverse Proxy eingerichtet welcher über das Wireguard VPN und die oben erstellten DNS A records den Zugriff auf unsere Webseiten in der Cloud ermöglicht.<br>
[Unser Reverse Proxy](10.4.38.10)<br>
[Reverse Proxy Cloud-Init](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/configfile/reverseproxy_maas.yml)<br>
![Reverse Proxy Cloud-Init](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/E1/Cloud-Init_reverseproxy.png)

***
# Kompetenzen F

### F1
**Ich kenne Konzepte für die Persistenz von Daten | Ich kann Persistenz in Maas.io integrieren | Ich kann Persistenz und Sicherung der Daten implementieren und dokumentieren**

Um unsere Website Persistent abzuspeichern und von da aus zu sichern, haben wir auf unserem Maas Rack Server eine persistente Ablage erstellt. Dies mit den folgenden Befehlen:

`sudo apt-get update`<br>
`sudo apt install -y nfs-kernel-server`<br>

`sudo mkdir -p /data /data/storage/Webserver1`<br>
`sudo mkdir -p /data /data/storage/Webserver2`<br>
`sudo chown -R ubuntu:ubuntu /data`<br>
`sudo chmod 777 /data/storage`<br>

`cat <<%EOF% | sudo tee /etc/exports`<br>
`# /etc/exports: the access control list for filesystems which may be exported`<br>
`#               to NFS clients.    See exports(5)`<br>
`# Storage RW`<br>
`/data/storage 10.4.38.8/24(rw,sync,no_subtree_check,all_squash,anonuid_1000,anongid=1000)`<br>

Nachdem dieser konfiguriert ist, können andere Systeme im gleichen Subentz 10.4.38.8/24 den NFS Share mounten. Um dies sauber abzulegen kriegt jeder Webserver einen eigenen Unterordner auf dem Share mit seinem Hostnamen.`

`sudo mount -t nfs 10.4.38.8:/data/storage/Webserver1 /var/www/html/`<br>
`sudo mount -t nfs 10.4.38.8:/data/storage/Webserver2 /var/www/html/`<br>

Um eine Sicherung von unseren Daten (den Webseiten) zu machen, haben wir uns gedacht dies direkt im eigenen Github Repository abzusichern.
Die Webseiten (HTML Dateien usw.) werden auf unserem persistenten NFS Share abgelegt. Um diese in das Github Repository abzulegen haben wir erstmal Git auf dem Maas Rack Server installiert:<br>

`sudo install git-all`<br>
`sudo git init`<br>
`git clone https://github.com/denizhkht/CNT-Gruppenarbeiten.git`<br>
Um meinen User für Github zu konfigurieren habe ich noch folgende Befehle eingegeben mit meinen Github User Informationen:<br>
`git config --global user.email lukas.koenig@edu.tbz.ch`<br>
`git config --global user.name Jinduujuun`<br>

Nun haben wir einen Clone des Repositories und können damit arbeiten.

Für das Git muss ein persönlicher Access Token erstellt werden. Dies kann auf Github.com gemacht werden:
[Git create Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

Um dies auf das Repository zu pushen nutzen wir den Befehl:<br>
`git push https://<ACESSTOKEN>@github.com/denizhkht/CNT-Gruppenarbeiten`<br>

Um dies zu automatisieren verwenden wir das Tool crontab. Crontab ist ein Task Scheduler mit diesem Befehle automatisiert ausgeführt werden können.
Mit dem Befehl crontab -e kann dies eingerichtet werden:
![Crontab](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/F1/Crontab3.png)
Folgende Befehlszeilen haben wir hinzugefügt:<br>
`26 0 * * * sudo rm -r /home/ubuntu/CNT-Gruppenarbeiten/Webserver1.zip`<br>
`26 0 * * * sudo rm -r /home/ubuntu/CNT-Gruppenarbeiten/Webserver2.zip`<br>
`29 0 * * * sudo zip -r /home/ubuntu/CNT-Gruppenarbeiten/Webserver1.zip /data/storage/Webserver1/`<br>
`29 0 * * * sudo zip -r /home/ubuntu/CNT-Gruppenarbeiten/Webserver2.zip /data/storage/Webserver2/`<br>
`31 0 * * * git add /home/ubuntu/CNT-Gruppenarbeiten/Webserver1.zip`<br>
`31 0 * * * git add /home/ubuntu/CNT-Gruppenarbeiten/Webserver2.zip`<br>
`32 0 * * * git commit -m "tägliche Datensicherung"`<br>
`34 0 * * * git push https://<ACCESSTOKEN>@github.com/denizhkht/CNT-Gruppenarbeiten`<br>
Somit wird jeden Tag um 00:30 eine Zip Datei der Webseite von Webserver1 und Webserver2 erstellt und auf dem Git-Repository lokal abgelegt. Um 00:35 wird dann einen push Befehl ausgeführt.




