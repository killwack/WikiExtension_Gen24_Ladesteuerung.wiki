<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. Dieser Bereich wird automatisch generiert und darf NICHT manuell veraendert werden. -->
## Inhaltsverzeichnis
- [
- [
- [
- [
- [
- [
    - [
    - [
    - [
- [
- [
  - [
  - [
  - [
  - [
  - [
    - [
  - [
- [
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->
# TEST TOC

# TEST TOC

# Inhaltsverzeichnis Linux Mint Installation
***

- [Einleitung ](#einleitung)
- [Welche Themen umfasst diese Anleitung:](#welche-themen-umfasst-diese-anleitung-)
- [NÃ¶tige Vorbereitungen](#n-tige-vorbereitungen)
    - [Empfohlene VM Einstellungen wÃ¤hrend der Installation:](#empfohlene-vm-einstellungen-w-hrend-der-installation-)
    - [Empfohlene VM Einstellungen im Betrieb](#empfohlene-vm-einstellungen-im-betrieb)
    - [Weitere spezifische Daten, welche zur Installation nÃ¶tig sind.:](#weitere-spezifische-daten-welche-zur-installation-n-tig-sind-)
- [Linux Mint - OS Basis-Installation in der VM](#linux-mint-os-basis-installation-in-der-vm)
- [Linux Mint - Optimierung fÃ¼r Gen24 Ladesteuerung](#linux-mint-optimierung-f-r-gen24-ladesteuerung)
  - [Einrichten einer statischen IP Adresse](#einrichten-einer-statischen-ip-adresse)
  - [SSH Zugriff aktivieren](#ssh-zugriff-aktivieren)
  - [Linux Mint OS Update](#linux-mint-os-update)
  - [Bei QEMU empfiehlt es sich auch die "KVM Treiber" in Linux zu installieren: (optional)](#bei-qemu-empfiehlt-es-sich-auch-die-kvm-treiber-in-linux-zu-installieren-optional-)
  - [Remote Desktop Installation fÃ¼r Windows RDP Zugriff (optional)](#remote-desktop-installation-f-r-windows-rdp-zugriff-optional-)
    - [Testen der RDP Erreichbarkeit:](#testen-der-rdp-erreichbarkeit-)
  - [Backup & RESTORE per TimeShift APPLIKATION](#backup-restore-per-timeshift-applikation)
- [SAMBA Share fÃ¼r einfachen GEN24 Zugriff einrichten](#Einfaches SAMBA Share fÃ¼r GEN24 Zugriff einrichten)

Dies ist die ausfÃ¼hrlichen Installationsanleitung von Gen24 wird die Linux Mint (Debian - Ubuntu) Installation von Gen24 beschrieben.

Das Linux Mint Betriebssystem wurde auf einer virtuellen Maschine (QEMU - Linux VM) installiert. Diese Anleitung hilft auch bei der direkten Installation auf einer entsprechenden Hardware, wo eine andere Debian / Ubuntu Distribution bereits lÃ¤uft, oder auch lauffÃ¤hig ist. 

Die OS Installation von weiteren LÃ¶sungen, wie die Installation auf einem Raspberry Pi oder in einer Docker Contrainer Umgebung werden hier nicht beschrieben, aber die Vorbereitung und Installation der hier beschriebenen GEN24 Installationsroutine lÃ¤uft auch unter den alternativen OS Umgebungen, gleichermaÃŸen ab.
# Einleitung

In meinem Beispiel wird Linux Mint in einer Virtualisierungsumgebung als Virtuelle Maschine (VM) installiert. Die Anleitung kann aber auch fÃ¼r andere, Ubuntu basierte Linux Varianten herangezogen werden.

Es soll u.a. auch Einsteigern die leichtere MÃ¶glichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" leicht zu meistern.

**Ich verwende folgende Umgebung dazu:**

**Virtualisierungsumgebung**:  QEMU (aus UNRAID Server). Alternativen sind u.a. auch Proxxmox. oder Vitrual-Box oder Ã¤hnliche VM Umgebungen 
**Betriebssystem:** Linux Mint in aktueller Version: Die Cinnamon Edition

Warum verwende ich Linux Mint:

* Schlanke Linux Distribution
* Einfach handbarer und gut ansprechender grafischer Desktop (Cinnamon Variante)
* Einfache Backup / Snapshot Sicherung Ã¼ber OS Tools (Timeshift)
* Remote Access per ssh 
* Remote Desktop Zugriff Ã¼ber VNC, bzw. ich verwende "Remote Desktop" von Windows dafÃ¼r
* NÃ¼tze auch die VM Umgebung zur einfachen Sicherung. Vorteil die gesamte VM einfach auf eine andere Host- Umgebungen zu transferieren, und zentrale Steuerung; Nutzung von verfÃ¼gbaren HW Ressourcen welche bereits 24/7 in Betrieb sind. (bei mir UNRAID, Alternativ jede NAS mit VM Umgebung (Proxmoxx; Synology uvm..)
* Ich habe eine eigene "Testinstanz" als VM Clone erzeugt, um neue "Major und Minor Releases" von Gen24 austesten zu kÃ¶nnen, ohne Risiko eines Fehlers in meiner Produkt-Umgebung. 
# Welche Themen umfasst diese Anleitung:

1) NÃ¶tige Vorbereitungen & Planung
2) Linux Mint - OS Basis-Installation in der VM
3) Einrichtung von ssh, Remotedesktop & user admin Umgebung
4) Installation von Gen24 & nÃ¶tige Vorbereitung
# NÃ¶tige Vorbereitungen
### Empfohlene VM Einstellungen wÃ¤hrend der Installation:

Hauptspeicher der VM: 4096 MB oder hÃ¶her
CPU Kern-Anzahl:  mind. 4 oder hÃ¶her 
HDD Space: 64GB
Virtuelle Grafkkarte: QFX (best)
Virtuelle Netzwerkkarte: virtio-net (oder jede andere 1GB alternative reicht auch aus (intel, realtek ...))
*) Die vmdisk GrÃ¶ÃŸe kÃ¶nnte auch nur 32GB  sein, nur gibt es dadurch sehr wenig "Speicherplatzreserven" fÃ¼r laufende Backups aus der "Timeshift" APP.  Nach der initialen Einrichtung sind bei Linux Mint 22.2 noch ca. 49 GB verfÃ¼gbar. (von initial 64GB). Bei initial nur "32GB" dann entsprechend weniger.

![Bild](images/Pasted_image_20251030101613.png)

VMDISK Format: qcow2 *) Bei meinem UNRAID verwende ich qcow2 (nicht raw) als Ausgangsbasis zur VMDISK Erstellung, Mit qcow2 wird realer HDD Space eingespart, mit leicht weniger I/O Performance was aber beim Gen24 sicher nicht ins Gewicht fÃ¤llt.

Hinweis: Die VMDISK Umgebung liegt bei mir auf einer schnellen NVME HDD.

Die obigen Werte kÃ¶nnen auch unterschritten werden, nur benÃ¶tigt die Installation dann einfach einiges lÃ¤nger an Zeit bis zum Abschluss ...
### Empfohlene VM Einstellungen im Betrieb

Nach der Installation kÃ¶nnen zumindest die VM Parameter "Memory und CPU"  stark verringert werden. FÃ¼r mich reicht beim GEN24LVM (so benannte ich meine VM) im Betrieb locker aus:
Hauptspeicher der VM: **2048 MB** 
CPU Kern-Anzahl:  **2** 
### Weitere spezifische Daten, welche zur Installation nÃ¶tig sind.:

* **IP Adresse vom Fronius Wechselrichter** (WS)
	* Customer Passwort vom Fronius WS
* **Installationsverzeichnis von GEN24** 
	* default ist /home/GEN24
* **ErwÃ¼nschter GEN24 User Name + Passwort:**
	* default ist "gen24"; passwort ebenfalls "gen24"
* Passwort fÃ¼r Ã„nderung der Gen24 "Config Dateien" *_priv.ini* Ã¼ber GEN24 WEBGUI
	* default ist **"0815"** *) Eine Ã„nderung auf einen anderen PIN wird dringend empfohlen!
* **ErwÃ¼nschte Netzwerkparamete**r fÃ¼r die VM:
	* "VM" HOST IP Adresse, Subnet Mask, Gateway und DNS Server EintrÃ¤ge
	* Hostname der VM
		* Der Hostname: bei mir im Beispiel ist u.a. "**smartpvGEN24**" bzw. **"gen24LVM"**
* **Name des Linux Admins in Linux Mint**
	* bei mir in diesem Beispiel **"pvadmin"**
# Linux Mint - OS Basis-Installation in der VM
Erstmals die aktuelle "Linux ISO" fÃ¼r Linux Mint zur VM OS Installation herunter laden:
1) Lade die zu diesem Zeitpunkt verfÃ¼gbare Linux Mint "Cinnamon Edition" herunter:

https://linuxmint.com/edition.php?id=319

Beispiel: "linuxmint-22.2-cinnamon-64bit.iso"

2) VM einrichten, und dann von er Linux Mint ISO Datei "linuxmint-22.2-cinnamon-64bit.iso" booten
3) Danach erscheint das Boot MenÃ¼, und hier den default Vorschlag starten
![Bild](images/Pasted_image_20251030101640.png)
4) Da von dem ISO Image gestartet wurde, nun die Linux Mint Installation darÃ¼ber starten, indem man auf das "Install Linux Mint" Icon klickt.
![Bild](images/Pasted_image_20251030101649.png)

5) Danach erscheint das Install MenÃ¼e, und dabei die gewÃ¼nschte Sprache auswÃ¤hlen
![Bild](images/Pasted_image_20251030101701.png)
6) GewÃ¼nschtes Keyboard Layout auswÃ¤hlen
![Bild](images/Pasted_image_20251030101713.png)
7) Multimedia Codes Treiber InstallationauswÃ¤hlen, oder die Installation der Treiber offen lassen
![Bild](images/Pasted_image_20251030101727.png)
8) Es kommt nun die Frage der Disk Installation. In Falle einer neuen Installation reicht das default Setup, wo der gesamt verfÃ¼gbare HDD space formatieren wird (die 64GB der VMDISK) 
![Bild](images/Pasted_image_20251030101737.png)

![Bild](images/Pasted_image_20251030101742.png)
12) Nun die Lokation auswÃ¤hlen. In meinem Fall ist dies Wien
![Bild](images/Pasted_image_20251030101751.png)
13) Nun die User Login Daten festlegen. 
![Bild](images/Pasted_image_20251030101759.png)

TIP: Mit anklicken von "Log in automatically" erfolgt der automatische Log In als pvadmin beim Booten des PCs / der VM. Hie wÃ¤hle ich jene Methode, wo die Passwort Eingabe zum Login gefordert wird. (=bessere Sicherheit vor unbefugtem Zugriff)
![Bild](images/Pasted_image_20251030101806.png)

Nun wird Linux Mint installiert, und rebootet danach:
![Bild](images/Pasted_image_20251030101817.png)

Nun erfolgt die Installation, wobei abhÃ¤ngig vom HW / VM Setup die Installationsdauer sehr unterschiedlich sein kann.

Nach dem Abschluss der Installation den PC Ã¼ber "Restart Now" neu starten:
![Bild](images/Pasted_image_20251030101832.png)

Hinweis: Sollte in der VM die ISO Datei in der Boot Reihenfolge vor dem VMDISK Boot Up priorisiert sein, ist diese Bootreihenfolge nun auf die VMDISK umzustellen.

Darauf wird auch beim Reboot hingewiesen:
![Bild](images/Pasted_image_20251030101840.png)

Nach dem Neustart ist Linux Mint bereit, fÃ¼r die nÃ¤chsten Schritte der "GEN24" Vorbereitung & Installation" Der Login erfolgt mit dem wÃ¤hrend der Installation definierten "pvadmin" Passworts 

![Bild](images/Pasted_image_20251030101846.png)

Nun erscheint der Welcome Screen, welchen wir erstmals wegklicken kÃ¶nnen

![Bild](images/Pasted_image_20251030101851.png)

# Linux Mint - Optimierung fÃ¼r Gen24 Ladesteuerung

##  Einrichten einer statischen IP Adresse
Es wird empfohlen, eine statische IP Adresse einzurichten. Dies einfach Ã¼ber den Netzwerk Tools von Linux Mint umsetzen. Alternativ kann DHCP weiter verwendet werden, wenn der DHCP Server eine statische IP Adresse fÃ¼r den Host "Gen24LVM" vergibt. Das kann bei vielen Heimroutern eingerichtet werden.

Der Grund eine statische IP zu benÃ¶tigen liegt darin, das wir die GEN24 WEBGUI immer Ã¼ber die **gleiche IP Adresse** von Linux Mint, Ã¼ber dessen **Port 2424** erreichen wollen:

Im meinem Beispiel: Einrichtung vom Host "Gen24LVM" Ã¼ber die statische IP  "10.10.10.6" mit Port 2424
Die Erreichbarkeit vom GEN24 WEBGUI wÃ¤re dann: http://10.10.10.6:2424 

Als DNS Server verwende ich 1.1.1.1 (Cloudflare) wie als Backup 8.8.8.8 (Google)

Hier nun die Anleitungsschritte zur Einrichtung der statischen IP (ohne statische DHCP Vergabe)

![Bild](images/Pasted_image_20251030101900.png)
Nun die Konfiguration des "wired" Ports auf die gewÃ¼nschte statische IP Adresse (hier 10.10.10.6) einstellen.

![Bild](images/Pasted_image_20251030101906.png)
![Bild](images/Pasted_image_20251030101912.png)
* IP Adresse, Gateway wie Subnet Mask einfÃ¼gen, 
* danach noch den DNS Server hÃ¤ndisch eintragen (hier 1.1.1.1) und mit "+" den alternativen DNS Server eintragen (hier 8.8.8.8)

![Bild](images/Pasted_image_20251030101919.png)

Nun mit APPLY bestÃ¤tigen und die Linux VM erneut neu starten mit
sudo reboot

Nach dem Neustart sollte die neue statische IP ersichtlich sein. Ãœber befehl 
ifconfig -a 
![Bild](images/Pasted_image_20251030101925.png)

Aus einem anderen Windows oder Linux Client kann nun die Erreichbarkeit mit Ping geprÃ¼ft werden:
ping 10.10.10.6

![Bild](images/Pasted_image_20251030101932.png)
## SSH Zugriff aktivieren

Damit wir die kommende Installation besser handhaben kÃ¶nnen, empfiehlt es sich einen SSH Zugang einzurichten, um danach Ã¼ber ein Terminal Programm (siehe putty) direkt die Installation fortsetzen zu kÃ¶nnen. Das erleichtert die nachfolgende Installation Ã¼ber "COPY & PASTE" der kommenden Befehle. So Ã¶ffnen wir nun das Terminal direkt in Linux Mint, um SSH einzurichten:

sudo apt-get install openssh-server -y

Autostart des Services einrichten:

sudo systemctl start ssh
sudo systemctl enable ssh

Nun Linux Mint erneut sudneu starten. Dies mit dem Befehl:
sudo reboot

Danach kann im bevorzugten Terminal Programm Ã¼ber ssh auf die Linux Mint installation zugegriffen werden. (bei mir ssh auf die IP Adresse "10.10.10.6"). Login per User: pvadmin + dem passwort:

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

Hinweis: Es kann sein, das im Zuge der Prozess Einrichtung Ã¼ber systemctl sehr oft zur "Authentication" Einrichtung das pvadmin passwort abgefragt wird. 
## Remote Desktop Installation fÃ¼r Windows RDP Zugriff (optional)

Wenn direkt Ã¼ber den Remote Desktop von u.a. "Windows 11 PRO" ein Fernzugriff erfolgen soll, kann der RDP Programm Zugriff dafÃ¼r auch eingerichtet werden. Dazu gibt es einige Anleitungen im Internet, wie die folgende:

1) XRDP Packete installieren:

sudo apt install xrdp xorgxrdp -y
 
2) Lokale Linux Firewall abÃ¤ndern, und RDP connections erlaufen:

sudo ufw allow 3389/tcp
   
 Autostart des Services einrichten:
  
sudo systemctl enable xrdp
sudo systemctl start xrdp

Nun mÃ¼ssen wir die remote Desktop Default Einstellungen fÃ¼r unseren pvadmin user einrichten.
Unter dem "Cinnamon Desktop" gelten die folgenden Einstellungen

Wir gehen in das home Verzeichnis von pvadmin (bei mir /home/pvadmin) Ã¼ber den Befehl
cd 
und prÃ¼fen dies Ã¼ber
pwd

![Bild](images/Pasted_image_20251030101958.png)

Danach legen wir eine .xsession datei an, und Ã¤ndern die Berechtigung dafÃ¼r Ã¼ber

echo "cinnamon-session" > ~/.xsession
chmod +x ~/.xsession

Nun starten wir das xrdp service neu:
sudo systemctl restart xrdp

PrÃ¼fen ob das Service aktiv ist Ã¼ber

sudo systemctl status xrdp (ABBRUCH der Session Abfrage mit "STRG+C")

WICHTIG: Bei der Verwendung von Remote Desktop darf nicht zeitgleich auch direkt Ã¼ber die VM von Linux Mint eingeloggt worden sein, sonst kann der Remote Desktop nicht aufgebaut werden.

Es funktioniert nur, wenn man im LogIN Screen bleibt:
### Testen der RDP Erreichbarkeit:

In Windows den RDP aufrufen: Darin die IP Adresse eintragen. 
![Bild](images/Pasted_image_20251030102008.png)

BestÃ¤tigen mit Ja, eventuell gleich eine erneute Anfrage unterbinden

![Bild](images/Pasted_image_20251030102017.png)

![Bild](images/Pasted_image_20251030102021.png)

Danach kann auf den LinuxMint VM per RDP zugegriffen werden.

## Backup & RESTORE per TimeShift APPLIKATION

In diesem Stadium empfiehlt sich nun ein Backup vom derzeitigen Stand der VM. In Linux Mint selbst kann dies Ã¼ber TimeShift erfolgen. Oder man legt einen "Snapshot" Ã¼ber die VM Umgebung der gesamten VM an.

Vorteil: Sollte die GEN24 Installation nicht klappen, kann einfach von vorne begonnen werden, nachdem man diesen Linux Mint Zustand wieder zum Zeitpunkt des Snapshots Ã¼ber TimeShift "Restore", oder innerhalb der "VM Umgebung" hergestellt hat.

Dazu rufen wir die "Timeshift" APP direkt in Linux Mint auf, und geben das pvadmin passwort ein

![Bild](images/Pasted_image_20251030102029.png)

Nun einfach einen Snapshot Ã¼ber den "CREATE" MenÃ¼button  starten..

![Bild](images/Pasted_image_20251030102033.png)

![Bild](images/Pasted_image_20251030102037.png)

Sobald dieser Abgeschlossen ist, kann noch ein Kommentar eingefÃ¼gt werden, um die Sicherung zu beschreiben.

![Bild](images/Pasted_image_20251030102045.png)
HINWEIS: Sollte etwas nun schief laufen, kann zu dem jetzigen Zustand retour gewechselt werden, indem man Timeshift aufruft und im MENÃœ den "RESTORE" Prozess startet. 

Auch kann Ã¼ber "SCHEDULER" eine tÃ¤gliche Sicherung eingerichtet werden. Besonders hilfreich fÃ¼r die GEN24 Datenbanken, welche Ã¼ber die Zeit wichtige Performance Daten der PV BenÃ¼tzung, beinhalten. (PV Historie; PV Auslastung usw..)

Dies Ã¼ber "Settings / SCHEDULER"

![Bild](images/Pasted_image_20251030102050.png)

# Einfaches SAMBA Share fÃ¼r GEN24 Zugriff einrichten

Sollten Dateien aus der GEN24 heruntergeladen, direkt Ã¼ber externe Tools (notepad ++) in Windows editiert oder extern gesichert werden, kann die Einrichtung eines SAMBA Shares durchaus von Vorteil sein. 

Damit kann dann Ã¼ber Windows direkt auf das GEN24 Hauptverzeichnis zugegriffen werden.

Quelle der Anleitung: https://forums.linuxmint.com/viewtopic.php?t=377372

1) sudo apt install samba *) Samba Pakete installieren
2) Nun SAMBA Passwort fÃ¼r PVAdmin setzen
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

