# Kompetenzen H

### H1
**Ich kenne die Open Container Initiative (OCI) | Ich kenne die Technologien hinter Container | Ich kann die Technologien hinter Container mit Beispielen erklären**

**Die Open Container Initiative (OCI)** ist eine offene Governance-Struktur mit dem ausdrücklichen Zweck, offene Industriestandards für das Container Image Format und Laufzeitumgebungen (Runtime) zu schaffen. Sie enthält derzeit zwei Spezifikationen: die Runtime Specification (runtime-spec) und die Image Specification (image-spec). Die Runtime Specification beschreibt, wie ein "Container (OCI) Image" erstellt und auf die Festplatte entpackt wird.
Und wie ein "Container (OCI) Image" heruntergeladen, entpackt und aus Container ausgeführt wird. Durch diese Spezifikationen sind alle Container gleich egal ob sie mit Docker, ContainerD oder CRI-O erstellt wurden.

**Container Architektur und Eigenschaften**

![Virtualisierung vs Container Architektur](https://www.ionos.de/digitalguide/fileadmin/DigitalGuide/Screenshots/DE-virtuelle-maschinen.png)

Container haben folgende Eigenschaften:

* Sie teilen sich Ressourcen mit dem Host-Betriebssystem
* Sie können im Bruchteil einer Sekunde gestartet und gestoppt werden
* Anwendungen, die in Containern laufen, verursachen wenig bis gar keinen Overhead
* Sie sind portierbar --> Fertig mit "Aber bei mir auf dem Rechner lief es doch!"
* Sie sind leichtgewichtig, d.h. es können dutzende parallel betrieben werden.
* Sie sind "Cloud-ready"!
* Container funktionieren nur wenn Sie die gleiche OS Kategorie haben wie das Hostsystem, das heisst das Linux Container nur auf Linux laufen, Windows nur auf Windows etc. Grunsätzlich muss man aber noch sagen das es praktisch nur Linux container gibt, da der Windows Overhead viel zu gross ist.

# Kompetenzen I

### I1
**Ich kenne Container Laufzeitumgebungen | Ich kann eine Container Laufzeitumgebungen aufsetzen | Ich kann Container Laufzeitumgebungen für verschiedene Anwendungsfälle aufsetzen**

Die drei grossen Container Laufzeitumgebungen sind Docker, ContainerD und CRI-O.

Docker kann unter Ubuntu wiefolgt installiert werden.

`curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh get-docker.sh`

Die zwei Befehle laden ein Script von docker.com herunter und führen es dann aus, das untenstehende Bild zeigt was das Script genau installiert und macht. (Dry_Run Befehl)

![Docker Installation](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/I1/docker-installation.png)

Ein anderer Anwendungsfall wo Docker verwendet werden kann ist zum Beispiel Kubernetes.

### I2
**Ich kenne Container Images | Ich kann eine Container Images erklären | Ich kann Container Images erstellen**

Ein Container-Image ist eine Kopie eines Containers — den Dateien und Komponenten, aus denen eine Anwendung besteht — die zur schnellen Skalierung multipliziert oder bei Bedarf in andere Systeme verschoben werden kann. Container-Images bilden eine Art Vorlage, mit der neue oder vorhandene Apps erstellt und/oder erweitert und skaliert werden können.

Mit dem untenstehenden Dockerfile und den Befehlen in den Screenshots haben wir ein Container Image einer Webseite erstellt. 

**Dockerfile:**

![Dockerfile](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/I2/Dockerfile.png)

**Build Image**

![Build Image](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/I2/Build_Image.png)

**Run Container**

![Docker Run](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/I2/Run_Image.png)

**Running Webpage**

![Running Webpage Image](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/I2/Running_Webpage.png)
### I3
**Ich kenne Container Registries | Ich kann eine Container Registries erklären | Ich kann unterschiedliche Container Registries verwenden**

Wenn Sie mit Container-Images arbeiten, müssen Sie sie während der Erstellung speichern und/oder darauf zugreifen können. Und genau hier kommt die Container-Registry ins Spiel. Sie fungiert im Wesentlichen als Speicherort für Container-Images und deren Freigabe durch das Hochladen (Pushing) und Herunterladen (Pulling). Wenn das Image zu einem anderen System verschoben wird, kann dort auch die darin enthaltene ursprüngliche Anwendung ausgeführt werden. 

Standardmässig benutzt Docker hub.docker.io als Registry, es ist aber auch möglich andere Registry zu verwenden indem genau angegeben wird von wo ein Image heruntergeladen werden soll. 
Zum Beispiel Github:

`$ docker pull ghcr.io/OWNER/IMAGE_NAME`




# Kompetenzen J

### J1
**Ich kenne Architekturstyles für die Entwicklung von Container Applikationen | Ich kann Microservices erklären | Ich kann Microservices erstellen**

Es gibt diverse Applikationsarchitekturstyles. Am besten für Container Applikationen eignet sich die Microservice Architektur.

Microservices oder Microservice-Architektur ist ein Ansatz für die Anwendungsentwicklung, bei dem eine große Anwendung aus einer Reihe kleiner modularer Komponenten – Services – zusammengesetzt wird. 

**Es gibt 2 Arten von Microservices**

![microservice_1](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/J1/Asynchron%20Microservices.png)

Asynchrone Systems besitzen einen zentralen Bus, auf dem Nachrichten ausgetauscht werden. Anders als bei der synchronen Kommunikation wird hier nicht auf jede Anfrage eine Antwort erwartet. Services schicken Nachrichten auf einen zentralen Nachrichtenkanal. Jeder Service, der an einer Nachricht interessiert ist, liest sie und verarbeitet sie weiter. Hierbei ist es nicht ungewöhnlich, dass eine Nachricht von mehreren Teilnehmern gelesen wird. (Publisher/Subscriber)

![microservice_2](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/J1/Synchron%20Microservices.png)

Die andere Art Microservices sind die synchrone Microservices. Synchrone Kommunikation bedeutet nicht, wie im herkömmlichen Sinn, dass es sich um einen blockierenden Aufruf handelt, sondern, dass eine Anfrage geschickt und auf eine Antwort gewartet wird. In der Regel handelt es sich bei der synchronen Kommunikation um eine eins-zu-eins Kommunikation.

# Kompetenzen K

### K1
**Ich kenne Kubernetes | Ich kann Kubernetes erklären | Ich kann die Merkmale von Kubernetes erklären**

Kubernetes ist eine ursprünglich von Google entwickelte Open-Source-Plattform. Sie wird heute von der Cloud Native Computing Foundation betreut und weiterentwickelt. Mit Kubernetes lassen sich Container orchestrieren. Die Plattform ermöglicht das automatisierte Einrichten, Bereitstellen, Betreiben, Skalieren und Warten der Container. Sie ist die Basis für viele Cloud-native Anwendungen, die aus Microservices bestehen.

Es gibt diverse Kubernetes Distributionen wie MicroK8, Openshift, K3S, Minikube und viele weitere.
Hier ein [Link](https://www.cncf.io/certification/software-conformance/) zur Seite der Cloud Native Computing Foundation welche eine Liste aller zertifizierten Kubernetes Distributionen auflistet.

![KubernetesArchitectur](https://github.com/denizhkht/CNT-Gruppenarbeiten/blob/main/Dokumentation_Screenshots/K1/KubernetesArchitectur.png)

### K2
**Ich kenne Kubernetes Installationsmöglichkeiten | Ich kann Kubernetes installieren | Ich kann einen Kubernetes Cluster installieren**

Man kann Kubernetes sowohl in der Cloud als auch lokal auf diversen Linux-Betriebssystemen installieren.

Wir haben die Installation **Microk8s** mit folgender [Anleitung](https://microk8s.io/docs/getting-started) durchgeführt.
Um High Availability zu garantieren haben wir mehrere Nodes hinzugefügt, siehe [Anleitung](https://microk8s.io/docs/clustering).

### K3
**Ich kenne Kubernetes Ressourcen | Ich kann Kubernetes Ressourcen erklären | Ich kann Kubernetes Ressourcen deren Einsatzzweck zuordnen**

Kubernetes stellt eine Vielzahl von Ressourcen (Objecten) zur Verfügung. Die wichtigsten sind:

Pod - Ein Pod repräsentiert eine Gruppe von Anwendungs-Containern und Volumes,
die in der gleichen Ausführungsumgebung (gleiche IP, Node) laufen.

Service: Ein Service steuert den Zugriff auf einen Pod (IP-Adresse, Port). Während Pods (bzw. Images) ersetzt werden können (z.B. durch Update auf neue Version) bleibt ein Service stabil.

Ingress: Ähnlich einem Reverse Proxy ermöglicht ein Ingress den Zugriff auf einen Service über einen URL.

ReplicaSet: ReplicaSets bestimmen wieviele Exemplare eines Pods laufen und stellen sicher, dass die angeforderte Menge auch verfügbar ist.

Deployment: Deployments erweitern ReplicaSets um deklarative Updates (z.B. von Version 1.0 auf 1.1) von Container Images.

# Kompetenzen L

### L1
**Ich kenne Continuous Integration / Delivery | Ich kann Continuous Integration / Delivery erklären | Ich kann Continuous Integration / Delivery einsetzen**

Continuous Integration (CI) wird ermöglicht durch ein schlaues Versionierungssystem und Ablage auf einer Registry.

Continuous Delivery (CD) kann durch die Deploymentfunktionalität von Kubernetes umgesetzt werden. Mit der Deploymentfunktionalität kann man dank ReplicaSets, Rollingupdates durchführen, wodurch man ohne Downtime neue Versionen einer Applikation bereitstellen kann.

Wen bereits ein Deployment vorhanden ist, kann das Image des Containers mit der Rollingupdatefunktionalität geupdatet werden. Hier zu folgender Befehl:
`kubectl set image deployment/my-deployment mycontainer=myimage:1.9.1`