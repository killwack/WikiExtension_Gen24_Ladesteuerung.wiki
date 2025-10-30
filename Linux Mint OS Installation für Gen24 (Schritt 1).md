<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. Dieser Bereich wird automatisch generiert und darf NICHT manuell veraendert werden. -->
## Inhaltsverzeichnis
- [TEST TOC](#test-toc)
- [TEST TOC](#test-toc)
- [Inhaltsverzeichnis Linux Mint Installation](#inhaltsverzeichnis-linux-mint-installation)
- [Einleitung](#einleitung)
- [Welche Themen umfasst diese Anleitung:](#welche-themen-umfasst-diese-anleitung)
- [NÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Vorbereitungen](#ntige-vorbereitungen)
    - [Empfohlene VM Einstellungen wÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hrend der Installation:](#empfohlene-vm-einstellungen-whrend-der-installation)
    - [Empfohlene VM Einstellungen im Betrieb](#empfohlene-vm-einstellungen-im-betrieb)
    - [Weitere spezifische Daten, welche zur Installation nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tig sind.:](#weitere-spezifische-daten-welche-zur-installation-ntig-sind)
- [Linux Mint - OS Basis-Installation in der VM](#linux-mint---os-basis-installation-in-der-vm)
- [Linux Mint - Optimierung fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Gen24 Ladesteuerung](#linux-mint---optimierung-fr-gen24-ladesteuerung)
  - [Einrichten einer statischen IP Adresse](#einrichten-einer-statischen-ip-adresse)
  - [SSH Zugriff aktivieren](#ssh-zugriff-aktivieren)
  - [Linux Mint OS Update](#linux-mint-os-update)
  - [Bei QEMU empfiehlt es sich auch die "KVM Treiber" in Linux zu installieren: (optional)](#bei-qemu-empfiehlt-es-sich-auch-die-kvm-treiber-in-linux-zu-installieren-optional)
  - [Remote Desktop Installation fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Windows RDP Zugriff (optional)](#remote-desktop-installation-fr-windows-rdp-zugriff-optional)
    - [Testen der RDP Erreichbarkeit:](#testen-der-rdp-erreichbarkeit)
  - [Backup & RESTORE per TimeShift APPLIKATION](#backup-restore-per-timeshift-applikation)
- [Einfaches SAMBA Share fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r GEN24 Zugriff einrichten](#einfaches-samba-share-fr-gen24-zugriff-einrichten)
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->



# TEST TOC

# TEST TOC

# Inhaltsverzeichnis Linux Mint Installation
***

- [Einleitung ](#einleitung)
- [Welche Themen umfasst diese Anleitung:](#welche-themen-umfasst-diese-anleitung-)
- [NÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Vorbereitungen](#n-tige-vorbereitungen)
    - [Empfohlene VM Einstellungen wÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hrend der Installation:](#empfohlene-vm-einstellungen-w-hrend-der-installation-)
    - [Empfohlene VM Einstellungen im Betrieb](#empfohlene-vm-einstellungen-im-betrieb)
    - [Weitere spezifische Daten, welche zur Installation nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tig sind.:](#weitere-spezifische-daten-welche-zur-installation-n-tig-sind-)
- [Linux Mint - OS Basis-Installation in der VM](#linux-mint-os-basis-installation-in-der-vm)
- [Linux Mint - Optimierung fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Gen24 Ladesteuerung](#linux-mint-optimierung-f-r-gen24-ladesteuerung)
  - [Einrichten einer statischen IP Adresse](#einrichten-einer-statischen-ip-adresse)
  - [SSH Zugriff aktivieren](#ssh-zugriff-aktivieren)
  - [Linux Mint OS Update](#linux-mint-os-update)
  - [Bei QEMU empfiehlt es sich auch die "KVM Treiber" in Linux zu installieren: (optional)](#bei-qemu-empfiehlt-es-sich-auch-die-kvm-treiber-in-linux-zu-installieren-optional-)
  - [Remote Desktop Installation fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Windows RDP Zugriff (optional)](#remote-desktop-installation-f-r-windows-rdp-zugriff-optional-)
    - [Testen der RDP Erreichbarkeit:](#testen-der-rdp-erreichbarkeit-)
  - [Backup & RESTORE per TimeShift APPLIKATION](#backup-restore-per-timeshift-applikation)
- [SAMBA Share fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r einfachen GEN24 Zugriff einrichten](#Einfaches SAMBA Share fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r GEN24 Zugriff einrichten)

Dies ist die ausfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼hrlichen Installationsanleitung von Gen24 wird die Linux Mint (Debian - Ubuntu) Installation von Gen24 beschrieben.

Das Linux Mint Betriebssystem wurde auf einer virtuellen Maschine (QEMU - Linux VM) installiert. Diese Anleitung hilft auch bei der direkten Installation auf einer entsprechenden Hardware, wo eine andere Debian / Ubuntu Distribution bereits lÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤uft, oder auch lauffÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hig ist. 

Die OS Installation von weiteren LÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶sungen, wie die Installation auf einem Raspberry Pi oder in einer Docker Contrainer Umgebung werden hier nicht beschrieben, aber die Vorbereitung und Installation der hier beschriebenen GEN24 Installationsroutine lÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤uft auch unter den alternativen OS Umgebungen, gleichermaÃƒÆ’Ã†â€™Ãƒâ€¦Ã‚Â¸en ab.
# Einleitung

In meinem Beispiel wird Linux Mint in einer Virtualisierungsumgebung als Virtuelle Maschine (VM) installiert. Die Anleitung kann aber auch fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r andere, Ubuntu basierte Linux Varianten herangezogen werden.

Es soll u.a. auch Einsteigern die leichtere MÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶glichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" leicht zu meistern.

**Ich verwende folgende Umgebung dazu:**

**Virtualisierungsumgebung**:  QEMU (aus UNRAID Server). Alternativen sind u.a. auch Proxxmox. oder Vitrual-Box oder ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hnliche VM Umgebungen 
**Betriebssystem:** Linux Mint in aktueller Version: Die Cinnamon Edition

Warum verwende ich Linux Mint:

* Schlanke Linux Distribution
* Einfach handbarer und gut ansprechender grafischer Desktop (Cinnamon Variante)
* Einfache Backup / Snapshot Sicherung ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber OS Tools (Timeshift)
* Remote Access per ssh 
* Remote Desktop Zugriff ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber VNC, bzw. ich verwende "Remote Desktop" von Windows dafÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r
* NÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼tze auch die VM Umgebung zur einfachen Sicherung. Vorteil die gesamte VM einfach auf eine andere Host- Umgebungen zu transferieren, und zentrale Steuerung; Nutzung von verfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gbaren HW Ressourcen welche bereits 24/7 in Betrieb sind. (bei mir UNRAID, Alternativ jede NAS mit VM Umgebung (Proxmoxx; Synology uvm..)
* Ich habe eine eigene "Testinstanz" als VM Clone erzeugt, um neue "Major und Minor Releases" von Gen24 austesten zu kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen, ohne Risiko eines Fehlers in meiner Produkt-Umgebung. 
# Welche Themen umfasst diese Anleitung:

1) NÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Vorbereitungen & Planung
2) Linux Mint - OS Basis-Installation in der VM
3) Einrichtung von ssh, Remotedesktop & user admin Umgebung
4) Installation von Gen24 & nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Vorbereitung
# NÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Vorbereitungen
### Empfohlene VM Einstellungen wÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hrend der Installation:

Hauptspeicher der VM: 4096 MB oder hÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶her
CPU Kern-Anzahl:  mind. 4 oder hÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶her 
HDD Space: 64GB
Virtuelle Grafkkarte: QFX (best)
Virtuelle Netzwerkkarte: virtio-net (oder jede andere 1GB alternative reicht auch aus (intel, realtek ...))
*) Die vmdisk GrÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶ÃƒÆ’Ã†â€™Ãƒâ€¦Ã‚Â¸e kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnte auch nur 32GB  sein, nur gibt es dadurch sehr wenig "Speicherplatzreserven" fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r laufende Backups aus der "Timeshift" APP.  Nach der initialen Einrichtung sind bei Linux Mint 22.2 noch ca. 49 GB verfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gbar. (von initial 64GB). Bei initial nur "32GB" dann entsprechend weniger.

![Bild](images/Pasted_image_20251030101613.png)

VMDISK Format: qcow2 *) Bei meinem UNRAID verwende ich qcow2 (nicht raw) als Ausgangsbasis zur VMDISK Erstellung, Mit qcow2 wird realer HDD Space eingespart, mit leicht weniger I/O Performance was aber beim Gen24 sicher nicht ins Gewicht fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤llt.

Hinweis: Die VMDISK Umgebung liegt bei mir auf einer schnellen NVME HDD.

Die obigen Werte kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen auch unterschritten werden, nur benÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tigt die Installation dann einfach einiges lÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤nger an Zeit bis zum Abschluss ...
### Empfohlene VM Einstellungen im Betrieb

Nach der Installation kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen zumindest die VM Parameter "Memory und CPU"  stark verringert werden. FÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r mich reicht beim GEN24LVM (so benannte ich meine VM) im Betrieb locker aus:
Hauptspeicher der VM: **2048 MB** 
CPU Kern-Anzahl:  **2** 
### Weitere spezifische Daten, welche zur Installation nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tig sind.:

* **IP Adresse vom Fronius Wechselrichter** (WS)
	* Customer Passwort vom Fronius WS
* **Installationsverzeichnis von GEN24** 
	* default ist /home/GEN24
* **ErwÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschter GEN24 User Name + Passwort:**
	* default ist "gen24"; passwort ebenfalls "gen24"
* Passwort fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderung der Gen24 "Config Dateien" *_priv.ini* ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber GEN24 WEBGUI
	* default ist **"0815"** *) Eine ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderung auf einen anderen PIN wird dringend empfohlen!
* **ErwÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschte Netzwerkparamete**r fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r die VM:
	* "VM" HOST IP Adresse, Subnet Mask, Gateway und DNS Server EintrÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ge
	* Hostname der VM
		* Der Hostname: bei mir im Beispiel ist u.a. "**smartpvGEN24**" bzw. **"gen24LVM"**
* **Name des Linux Admins in Linux Mint**
	* bei mir in diesem Beispiel **"pvadmin"**
# Linux Mint - OS Basis-Installation in der VM
Erstmals die aktuelle "Linux ISO" fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Linux Mint zur VM OS Installation herunter laden:
1) Lade die zu diesem Zeitpunkt verfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gbare Linux Mint "Cinnamon Edition" herunter:

https://linuxmint.com/edition.php?id=319

Beispiel: "linuxmint-22.2-cinnamon-64bit.iso"

2) VM einrichten, und dann von er Linux Mint ISO Datei "linuxmint-22.2-cinnamon-64bit.iso" booten
3) Danach erscheint das Boot MenÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼, und hier den default Vorschlag starten
![Bild](images/Pasted_image_20251030101640.png)
4) Da von dem ISO Image gestartet wurde, nun die Linux Mint Installation darÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber starten, indem man auf das "Install Linux Mint" Icon klickt.
![Bild](images/Pasted_image_20251030101649.png)

5) Danach erscheint das Install MenÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼e, und dabei die gewÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschte Sprache auswÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hlen
![Bild](images/Pasted_image_20251030101701.png)
6) GewÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschtes Keyboard Layout auswÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hlen
![Bild](images/Pasted_image_20251030101713.png)
7) Multimedia Codes Treiber InstallationauswÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hlen, oder die Installation der Treiber offen lassen
![Bild](images/Pasted_image_20251030101727.png)
8) Es kommt nun die Frage der Disk Installation. In Falle einer neuen Installation reicht das default Setup, wo der gesamt verfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gbare HDD space formatieren wird (die 64GB der VMDISK) 
![Bild](images/Pasted_image_20251030101737.png)

![Bild](images/Pasted_image_20251030101742.png)
12) Nun die Lokation auswÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hlen. In meinem Fall ist dies Wien
![Bild](images/Pasted_image_20251030101751.png)
13) Nun die User Login Daten festlegen. 
![Bild](images/Pasted_image_20251030101759.png)

TIP: Mit anklicken von "Log in automatically" erfolgt der automatische Log In als pvadmin beim Booten des PCs / der VM. Hie wÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hle ich jene Methode, wo die Passwort Eingabe zum Login gefordert wird. (=bessere Sicherheit vor unbefugtem Zugriff)
![Bild](images/Pasted_image_20251030101806.png)

Nun wird Linux Mint installiert, und rebootet danach:
![Bild](images/Pasted_image_20251030101817.png)

Nun erfolgt die Installation, wobei abhÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ngig vom HW / VM Setup die Installationsdauer sehr unterschiedlich sein kann.

Nach dem Abschluss der Installation den PC ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber "Restart Now" neu starten:
![Bild](images/Pasted_image_20251030101832.png)

Hinweis: Sollte in der VM die ISO Datei in der Boot Reihenfolge vor dem VMDISK Boot Up priorisiert sein, ist diese Bootreihenfolge nun auf die VMDISK umzustellen.

Darauf wird auch beim Reboot hingewiesen:
![Bild](images/Pasted_image_20251030101840.png)

Nach dem Neustart ist Linux Mint bereit, fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r die nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤chsten Schritte der "GEN24" Vorbereitung & Installation" Der Login erfolgt mit dem wÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤hrend der Installation definierten "pvadmin" Passworts 

![Bild](images/Pasted_image_20251030101846.png)

Nun erscheint der Welcome Screen, welchen wir erstmals wegklicken kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen

![Bild](images/Pasted_image_20251030101851.png)

# Linux Mint - Optimierung fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Gen24 Ladesteuerung

##  Einrichten einer statischen IP Adresse
Es wird empfohlen, eine statische IP Adresse einzurichten. Dies einfach ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber den Netzwerk Tools von Linux Mint umsetzen. Alternativ kann DHCP weiter verwendet werden, wenn der DHCP Server eine statische IP Adresse fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r den Host "Gen24LVM" vergibt. Das kann bei vielen Heimroutern eingerichtet werden.

Der Grund eine statische IP zu benÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tigen liegt darin, das wir die GEN24 WEBGUI immer ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber die **gleiche IP Adresse** von Linux Mint, ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber dessen **Port 2424** erreichen wollen:

Im meinem Beispiel: Einrichtung vom Host "Gen24LVM" ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber die statische IP  "10.10.10.6" mit Port 2424
Die Erreichbarkeit vom GEN24 WEBGUI wÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤re dann: http://10.10.10.6:2424 

Als DNS Server verwende ich 1.1.1.1 (Cloudflare) wie als Backup 8.8.8.8 (Google)

Hier nun die Anleitungsschritte zur Einrichtung der statischen IP (ohne statische DHCP Vergabe)

![Bild](images/Pasted_image_20251030101900.png)
Nun die Konfiguration des "wired" Ports auf die gewÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschte statische IP Adresse (hier 10.10.10.6) einstellen.

![Bild](images/Pasted_image_20251030101906.png)
![Bild](images/Pasted_image_20251030101912.png)
* IP Adresse, Gateway wie Subnet Mask einfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gen, 
* danach noch den DNS Server hÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndisch eintragen (hier 1.1.1.1) und mit "+" den alternativen DNS Server eintragen (hier 8.8.8.8)

![Bild](images/Pasted_image_20251030101919.png)

Nun mit APPLY bestÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤tigen und die Linux VM erneut neu starten mit
sudo reboot

Nach dem Neustart sollte die neue statische IP ersichtlich sein. ÃƒÆ’Ã†â€™Ãƒâ€¦Ã¢â‚¬Å“ber befehl 
ifconfig -a 
![Bild](images/Pasted_image_20251030101925.png)

Aus einem anderen Windows oder Linux Client kann nun die Erreichbarkeit mit Ping geprÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ft werden:
ping 10.10.10.6

![Bild](images/Pasted_image_20251030101932.png)
## SSH Zugriff aktivieren

Damit wir die kommende Installation besser handhaben kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen, empfiehlt es sich einen SSH Zugang einzurichten, um danach ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber ein Terminal Programm (siehe putty) direkt die Installation fortsetzen zu kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen. Das erleichtert die nachfolgende Installation ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber "COPY & PASTE" der kommenden Befehle. So ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶ffnen wir nun das Terminal direkt in Linux Mint, um SSH einzurichten:

sudo apt-get install openssh-server -y

Autostart des Services einrichten:

sudo systemctl start ssh
sudo systemctl enable ssh

Nun Linux Mint erneut sudneu starten. Dies mit dem Befehl:
sudo reboot

Danach kann im bevorzugten Terminal Programm ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber ssh auf die Linux Mint installation zugegriffen werden. (bei mir ssh auf die IP Adresse "10.10.10.6"). Login per User: pvadmin + dem passwort:

![Bild](images/Pasted_image_20251030101940.png)
## Linux Mint OS Update

Nun das OS auf den letzten Stand bringen. Dies mit den Befehlen im Terminal oder per "Update Manager" welcher bei neuen Updates rechts unten im Desktop erscheint

![Bild](images/Pasted_image_20251030101947.png)

sudo apt update
sudo apt upgrade

Neustart mit reboot, nachdem das Upgrade durchlaufen wurde.
sudo reboot

## Bei QEMU empfiehlt es sich auch die "KVM Treiber" in Linux zu installieren: (optional)

apt update && apt -y install qemu-guest-agent

Autostart des Services einrichten:
systemctl enable --now qemu-guest-agent

Hinweis: Es kann sein, das im Zuge der Prozess Einrichtung ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber systemctl sehr oft zur "Authentication" Einrichtung das pvadmin passwort abgefragt wird. 
## Remote Desktop Installation fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Windows RDP Zugriff (optional)

Wenn direkt ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber den Remote Desktop von u.a. "Windows 11 PRO" ein Fernzugriff erfolgen soll, kann der RDP Programm Zugriff dafÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r auch eingerichtet werden. Dazu gibt es einige Anleitungen im Internet, wie die folgende:

1) XRDP Packete installieren:

sudo apt install xrdp xorgxrdp -y
 
2) Lokale Linux Firewall abÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndern, und RDP connections erlaufen:

sudo ufw allow 3389/tcp
   
 Autostart des Services einrichten:
  
sudo systemctl enable xrdp
sudo systemctl start xrdp

Nun mÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ssen wir die remote Desktop Default Einstellungen fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r unseren pvadmin user einrichten.
Unter dem "Cinnamon Desktop" gelten die folgenden Einstellungen

Wir gehen in das home Verzeichnis von pvadmin (bei mir /home/pvadmin) ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber den Befehl
cd 
und prÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼fen dies ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber
pwd

![Bild](images/Pasted_image_20251030101958.png)

Danach legen wir eine .xsession datei an, und ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndern die Berechtigung dafÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber

echo "cinnamon-session" > ~/.xsession
chmod +x ~/.xsession

Nun starten wir das xrdp service neu:
sudo systemctl restart xrdp

PrÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼fen ob das Service aktiv ist ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber

sudo systemctl status xrdp (ABBRUCH der Session Abfrage mit "STRG+C")

WICHTIG: Bei der Verwendung von Remote Desktop darf nicht zeitgleich auch direkt ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber die VM von Linux Mint eingeloggt worden sein, sonst kann der Remote Desktop nicht aufgebaut werden.

Es funktioniert nur, wenn man im LogIN Screen bleibt:
### Testen der RDP Erreichbarkeit:

In Windows den RDP aufrufen: Darin die IP Adresse eintragen. 
![Bild](images/Pasted_image_20251030102008.png)

BestÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤tigen mit Ja, eventuell gleich eine erneute Anfrage unterbinden

![Bild](images/Pasted_image_20251030102017.png)

![Bild](images/Pasted_image_20251030102021.png)

Danach kann auf den LinuxMint VM per RDP zugegriffen werden.

## Backup & RESTORE per TimeShift APPLIKATION

In diesem Stadium empfiehlt sich nun ein Backup vom derzeitigen Stand der VM. In Linux Mint selbst kann dies ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber TimeShift erfolgen. Oder man legt einen "Snapshot" ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber die VM Umgebung der gesamten VM an.

Vorteil: Sollte die GEN24 Installation nicht klappen, kann einfach von vorne begonnen werden, nachdem man diesen Linux Mint Zustand wieder zum Zeitpunkt des Snapshots ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber TimeShift "Restore", oder innerhalb der "VM Umgebung" hergestellt hat.

Dazu rufen wir die "Timeshift" APP direkt in Linux Mint auf, und geben das pvadmin passwort ein

![Bild](images/Pasted_image_20251030102029.png)

Nun einfach einen Snapshot ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber den "CREATE" MenÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼button  starten..

![Bild](images/Pasted_image_20251030102033.png)

![Bild](images/Pasted_image_20251030102037.png)

Sobald dieser Abgeschlossen ist, kann noch ein Kommentar eingefÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gt werden, um die Sicherung zu beschreiben.

![Bild](images/Pasted_image_20251030102045.png)
HINWEIS: Sollte etwas nun schief laufen, kann zu dem jetzigen Zustand retour gewechselt werden, indem man Timeshift aufruft und im MENÃƒÆ’Ã†â€™Ãƒâ€¦Ã¢â‚¬Å“ den "RESTORE" Prozess startet. 

Auch kann ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber "SCHEDULER" eine tÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤gliche Sicherung eingerichtet werden. Besonders hilfreich fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r die GEN24 Datenbanken, welche ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber die Zeit wichtige Performance Daten der PV BenÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼tzung, beinhalten. (PV Historie; PV Auslastung usw..)

Dies ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber "Settings / SCHEDULER"

![Bild](images/Pasted_image_20251030102050.png)

# Einfaches SAMBA Share fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r GEN24 Zugriff einrichten

Sollten Dateien aus der GEN24 heruntergeladen, direkt ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber externe Tools (notepad ++) in Windows editiert oder extern gesichert werden, kann die Einrichtung eines SAMBA Shares durchaus von Vorteil sein. 

Damit kann dann ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber Windows direkt auf das GEN24 Hauptverzeichnis zugegriffen werden.

Quelle der Anleitung: https://forums.linuxmint.com/viewtopic.php?t=377372

1) sudo apt install samba *) Samba Pakete installieren
2) Nun SAMBA Passwort fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r PVAdmin setzen
sudo smbpasswd -a pvadmin
sudo smbpasswd -e pvadmin

Danach mit nano die Samba Config Datei wie folgt erweitern:

3) nano /etc/samba/smb.conf *) Bitte entsprechend deiner Konfiguration anpassen!

[sharename]
        comment = GEN24 Ladesteuerung
        path = /home/pvadmin/GEN24
        valid users = pvadmin
        read only = no
        browseable = yes
        public = no
        writable = yes

Einrichtung & Neustart des SMB Daemons

4) sudo systemctl restart smbd 

Status Abfrage SAMBA
5)  systemctl status smbd

