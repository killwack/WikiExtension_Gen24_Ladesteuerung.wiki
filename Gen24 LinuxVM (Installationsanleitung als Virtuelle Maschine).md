# Inhaltsverzeichnis
***

- [Einleitung ](#einleitung)
- [Welche Themen umfasst diese Anleitung:](#welche-themen-umfasst-diese-anleitung-)
- [Nötige Vorbereitungen](#n-tige-vorbereitungen)
    - [Empfohlene VM Einstellungen während der Installation:](#empfohlene-vm-einstellungen-w-hrend-der-installation-)
    - [Empfohlene VM Einstellungen im Betrieb](#empfohlene-vm-einstellungen-im-betrieb)
    - [Weitere spezifische Daten, welche zur Installation nötig sind.:](#weitere-spezifische-daten-welche-zur-installation-n-tig-sind-)
- [Linux Mint - OS Basis-Installation in der VM](#linux-mint-os-basis-installation-in-der-vm)
- [Linux Mint - Optimierung für Gen24 Ladesteuerung](#linux-mint-optimierung-f-r-gen24-ladesteuerung)
  - [Einrichten einer statischen IP Adresse](#einrichten-einer-statischen-ip-adresse)
  - [SSH Zugriff aktivieren](#ssh-zugriff-aktivieren)
  - [Linux Mint OS Update](#linux-mint-os-update)
  - [Bei QEMU empfiehlt es sich auch die "KVM Treiber" in Linux zu installieren: (optional)](#bei-qemu-empfiehlt-es-sich-auch-die-kvm-treiber-in-linux-zu-installieren-optional-)
  - [Remote Desktop Installation für Windows RDP Zugriff (optional)](#remote-desktop-installation-f-r-windows-rdp-zugriff-optional-)
    - [Testen der RDP Erreichbarkeit:](#testen-der-rdp-erreichbarkeit-)
  - [Backup & RESTORE per TimeShift APPLIKATION](#backup-restore-per-timeshift-applikation)
- [Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script":](#installation-der-gen24-ladesteuerung-per-gen24-installation-script-)
  - [Nötige Individualisierung (Gen24 User; Passwort ...)](#n-tige-individualisierung-gen24-user-passwort-)
    - [# Optional: Anpassung der GEN24 Installationsvariablen:](#-optional-anpassung-der-gen24-installationsvariablen-)
- [Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:](#erster-zugriff-auf-die-gen24-ladesteuerung-webgui-)
  - [Nun prüfen wir die angelegten Cronjobs im user gen24](#nun-pr-fen-wir-die-angelegten-cronjobs-im-user-gen24)
- [Anpassung der Web GUI & Gen24 Konfiguration](#anpassung-der-web-gui-gen24-konfiguration)
  - [Kurzbeschreibung des Konfig-Konzeptes](#kurzbeschreibung-des-konfig-konzeptes)
  - [Kurzbeschreibung der wichtigsten "INI" Dateien:](#kurzbeschreibung-der-wichtigsten-ini-dateien-)
  - [Konfiguration der WEBGUI über config.php](#konfiguration-der-webgui-ber-config-php)
- [Install Script & GITHUB Update Tipps:](#install-script-github-update-tipps-)
  - [MAIN RELEASE (Update über Install Script)](#main-release-update-ber-install-script-)
- [Minor oder Beta RELEASE Update (per git befehl)](#minor-oder-beta-release-update-per-git-befehl-)
- [BEISPIEL: Update von 0.38.7 auf 0.38.8](#beispiel-update-von-0-38-7-auf-0-38-8)
- [DRAFT!: SAMBA Share für einfachen GEN24 Zugriff einrichten](#draft-samba-share-f-r-einfachen-gen24-zugriff-einrichten)

Dies ist die ausführlichen Installationsanleitung von Gen24 wird die Linux Mint (Debian - Ubuntu) Installation von Gen24 beschrieben.

Das Linux Mint Betriebssystem wurde auf einer virtuellen Maschine (QEMU - Linux VM) installiert. Diese Anleitung hilft auch bei der direkten Installation auf einer entsprechenden Hardware, wo eine andere Debian / Ubuntu Distribution bereits läuft, oder auch lauffähig ist. 

Die OS Installation von weiteren Lösungen, wie die Installation auf einem Raspberry Pi oder in einer Docker Contrainer Umgebung werden hier nicht beschrieben, aber die Vorbereitung und Installation der hier beschriebenen GEN24 Installationsroutine läuft auch unter den alternativen OS Umgebungen, gleichermaßen ab.
# Einleitung

In meinem Beispiel wird Linux Mint in einer Virtualisierungsumgebung als Virtuelle Maschine (VM) installiert. Die Anleitung kann aber auch für andere, Ubuntu basierte Linux Varianten herangezogen werden.

Es soll u.a. auch Einsteigern die leichtere Möglichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" leicht zu meistern.

**Ich verwende folgende Umgebung dazu:**

**Virtualisierungsumgebung**:  QEMU (aus UNRAID Server). Alternativen sind u.a. auch Proxxmox. oder Vitrual-Box oder ähnliche VM Umgebungen 
**Betriebssystem:** Linux Mint in aktueller Version: Die Cinnamon Edition

Warum verwende ich Linux Mint:

* Schlanke Linux Distribution
* Einfach handbarer und gut ansprechender grafischer Desktop (Cinnamon Variante)
* Einfache Backup / Snapshot Sicherung über OS Tools (Timeshift)
* Remote Access per ssh 
* Remote Desktop Zugriff über VNC, bzw. ich verwende "Remote Desktop" von Windows dafür
* Nütze auch die VM Umgebung zur einfachen Sicherung. Vorteil die gesamte VM einfach auf eine andere Host- Umgebungen zu transferieren, und zentrale Steuerung; Nutzung von verfügbaren HW Ressourcen welche bereits 24/7 in Betrieb sind. (bei mir UNRAID, Alternativ jede NAS mit VM Umgebung (Proxmoxx; Synology uvm..)
* Ich habe eine eigene "Testinstanz" als VM Clone erzeugt, um neue "Major und Minor Releases" von Gen24 austesten zu können, ohne Risiko eines Fehlers in meiner Produkt-Umgebung. 
# Welche Themen umfasst diese Anleitung:

1) Nötige Vorbereitungen & Planung
2) Linux Mint - OS Basis-Installation in der VM
3) Einrichtung von ssh, Remotedesktop & user admin Umgebung
4) Installation von Gen24 & nötige Vorbereitung
# Nötige Vorbereitungen
### Empfohlene VM Einstellungen während der Installation:

Hauptspeicher der VM: 4096 MB oder höher
CPU Kern-Anzahl:  mind. 4 oder höher 
HDD Space: 64GB
Virtuelle Grafkkarte: QFX (best)
Virtuelle Netzwerkkarte: virtio-net (oder jede andere 1GB alternative reicht auch aus (intel, realtek ...))
*) Die vmdisk Größe könnte auch nur 32GB  sein, nur gibt es dadurch sehr wenig "Speicherplatzreserven" für laufende Backups aus der "Timeshift" APP.  Nach der initialen Einrichtung sind bei Linux Mint 22.2 noch ca. 49 GB verfügbar. (von initial 64GB). Bei initial nur "32GB" dann entsprechend weniger.

![Bild](images/Pasted_image_20251030101613.png)

VMDISK Format: qcow2 *) Bei meinem UNRAID verwende ich qcow2 (nicht raw) als Ausgangsbasis zur VMDISK Erstellung, Mit qcow2 wird realer HDD Space eingespart, mit leicht weniger I/O Performance was aber beim Gen24 sicher nicht ins Gewicht fällt.

Hinweis: Die VMDISK Umgebung liegt bei mir auf einer schnellen NVME HDD.

Die obigen Werte können auch unterschritten werden, nur benötigt die Installation dann einfach einiges länger an Zeit bis zum Abschluss ...
### Empfohlene VM Einstellungen im Betrieb

Nach der Installation können zumindest die VM Parameter "Memory und CPU"  stark verringert werden. Für mich reicht beim GEN24LVM (so benannte ich meine VM) im Betrieb locker aus:
Hauptspeicher der VM: **2048 MB** 
CPU Kern-Anzahl:  **2** 
### Weitere spezifische Daten, welche zur Installation nötig sind.:

* **IP Adresse vom Fronius Wechselrichter** (WS)
	* Customer Passwort vom Fronius WS
* **Installationsverzeichnis von GEN24** 
	* default ist /home/GEN24
* **Erwünschter GEN24 User Name + Passwort:**
	* default ist "gen24"; passwort ebenfalls "gen24"
* Passwort für Änderung der Gen24 "Config Dateien" *_priv.ini* über GEN24 WEBGUI
	* default ist **"0815"** *) Eine Änderung auf einen anderen PIN wird dringend empfohlen!
* **Erwünschte Netzwerkparamete**r für die VM:
	* "VM" HOST IP Adresse, Subnet Mask, Gateway und DNS Server Einträge
	* Hostname der VM
		* Der Hostname: bei mir im Beispiel ist u.a. "**smartpvGEN24**" bzw. **"gen24LVM"**
* **Name des Linux Admins in Linux Mint**
	* bei mir in diesem Beispiel **"pvadmin"**
# Linux Mint - OS Basis-Installation in der VM
Erstmals die aktuelle "Linux ISO" für Linux Mint zur VM OS Installation herunter laden:
1) Lade die zu diesem Zeitpunkt verfügbare Linux Mint "Cinnamon Edition" herunter:

https://linuxmint.com/edition.php?id=319

Beispiel: "linuxmint-22.2-cinnamon-64bit.iso"

2) VM einrichten, und dann von er Linux Mint ISO Datei "linuxmint-22.2-cinnamon-64bit.iso" booten
3) Danach erscheint das Boot Menü, und hier den default Vorschlag starten
![Bild](images/Pasted_image_20251030101640.png)
4) Da von dem ISO Image gestartet wurde, nun die Linux Mint Installation darüber starten, indem man auf das "Install Linux Mint" Icon klickt.
![Bild](images/Pasted_image_20251030101649.png)

5) Danach erscheint das Install Menüe, und dabei die gewünschte Sprache auswählen
![Bild](images/Pasted_image_20251030101701.png)
6) Gewünschtes Keyboard Layout auswählen
![Bild](images/Pasted_image_20251030101713.png)
7) Multimedia Codes Treiber Installationauswählen, oder die Installation der Treiber offen lassen
![Bild](images/Pasted_image_20251030101727.png)
8) Es kommt nun die Frage der Disk Installation. In Falle einer neuen Installation reicht das default Setup, wo der gesamt verfügbare HDD space formatieren wird (die 64GB der VMDISK) 
![Bild](images/Pasted_image_20251030101737.png)

![Bild](images/Pasted_image_20251030101742.png)
12) Nun die Lokation auswählen. In meinem Fall ist dies Wien
![Bild](images/Pasted_image_20251030101751.png)
13) Nun die User Login Daten festlegen. 
![Bild](images/Pasted_image_20251030101759.png)

TIP: Mit anklicken von "Log in automatically" erfolgt der automatische Log In als pvadmin beim Booten des PCs / der VM. Hie wähle ich jene Methode, wo die Passwort Eingabe zum Login gefordert wird. (=bessere Sicherheit vor unbefugtem Zugriff)
![Bild](images/Pasted_image_20251030101806.png)

Nun wird Linux Mint installiert, und rebootet danach:
![Bild](images/Pasted_image_20251030101817.png)

Nun erfolgt die Installation, wobei abhängig vom HW / VM Setup die Installationsdauer sehr unterschiedlich sein kann.

Nach dem Abschluss der Installation den PC über "Restart Now" neu starten:
![Bild](images/Pasted_image_20251030101832.png)

Hinweis: Sollte in der VM die ISO Datei in der Boot Reihenfolge vor dem VMDISK Boot Up priorisiert sein, ist diese Bootreihenfolge nun auf die VMDISK umzustellen.

Darauf wird auch beim Reboot hingewiesen:
![Bild](images/Pasted_image_20251030101840.png)

Nach dem Neustart ist Linux Mint bereit, für die nächsten Schritte der "GEN24" Vorbereitung & Installation" Der Login erfolgt mit dem während der Installation definierten "pvadmin" Passworts 

![Bild](images/Pasted_image_20251030101846.png)

Nun erscheint der Welcome Screen, welchen wir erstmals wegklicken können

![Bild](images/Pasted_image_20251030101851.png)

# Linux Mint - Optimierung für Gen24 Ladesteuerung

##  Einrichten einer statischen IP Adresse
Es wird empfohlen, eine statische IP Adresse einzurichten. Dies einfach über den Netzwerk Tools von Linux Mint umsetzen. Alternativ kann DHCP weiter verwendet werden, wenn der DHCP Server eine statische IP Adresse für den Host "Gen24LVM" vergibt. Das kann bei vielen Heimroutern eingerichtet werden.

Der Grund eine statische IP zu benötigen liegt darin, das wir die GEN24 WEBGUI immer über die **gleiche IP Adresse** von Linux Mint, über dessen **Port 2424** erreichen wollen:

Im meinem Beispiel: Einrichtung vom Host "Gen24LVM" über die statische IP  "10.10.10.6" mit Port 2424
Die Erreichbarkeit vom GEN24 WEBGUI wäre dann: http://10.10.10.6:2424 

Als DNS Server verwende ich 1.1.1.1 (Cloudflare) wie als Backup 8.8.8.8 (Google)

Hier nun die Anleitungsschritte zur Einrichtung der statischen IP (ohne statische DHCP Vergabe)

![Bild](images/Pasted_image_20251030101900.png)
Nun die Konfiguration des "wired" Ports auf die gewünschte statische IP Adresse (hier 10.10.10.6) einstellen.

![Bild](images/Pasted_image_20251030101906.png)
![Bild](images/Pasted_image_20251030101912.png)
* IP Adresse, Gateway wie Subnet Mask einfügen, 
* danach noch den DNS Server händisch eintragen (hier 1.1.1.1) und mit "+" den alternativen DNS Server eintragen (hier 8.8.8.8)

![Bild](images/Pasted_image_20251030101919.png)

Nun mit APPLY bestätigen und die Linux VM erneut neu starten mit
sudo reboot

Nach dem Neustart sollte die neue statische IP ersichtlich sein. Über befehl 
ifconfig -a 
![Bild](images/Pasted_image_20251030101925.png)

Aus einem anderen Windows oder Linux Client kann nun die Erreichbarkeit mit Ping geprüft werden:
ping 10.10.10.6

![Bild](images/Pasted_image_20251030101932.png)
## SSH Zugriff aktivieren

Damit wir die kommende Installation besser handhaben können, empfiehlt es sich einen SSH Zugang einzurichten, um danach über ein Terminal Programm (siehe putty) direkt die Installation fortsetzen zu können. Das erleichtert die nachfolgende Installation über "COPY & PASTE" der kommenden Befehle. So öffnen wir nun das Terminal direkt in Linux Mint, um SSH einzurichten:

sudo apt-get install openssh-server -y

Autostart des Services einrichten:

sudo systemctl start ssh
sudo systemctl enable ssh

Nun Linux Mint erneut sudneu starten. Dies mit dem Befehl:
sudo reboot

Danach kann im bevorzugten Terminal Programm über ssh auf die Linux Mint installation zugegriffen werden. (bei mir ssh auf die IP Adresse "10.10.10.6"). Login per User: pvadmin + dem passwort:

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

Hinweis: Es kann sein, das im Zuge der Prozess Einrichtung über systemctl sehr oft zur "Authentication" Einrichtung das pvadmin passwort abgefragt wird. 
## Remote Desktop Installation für Windows RDP Zugriff (optional)

Wenn direkt über den Remote Desktop von u.a. "Windows 11 PRO" ein Fernzugriff erfolgen soll, kann der RDP Programm Zugriff dafür auch eingerichtet werden. Dazu gibt es einige Anleitungen im Internet, wie die folgende:

1) XRDP Packete installieren:

sudo apt install xrdp xorgxrdp -y
 
2) Lokale Linux Firewall abändern, und RDP connections erlaufen:

sudo ufw allow 3389/tcp
   
 Autostart des Services einrichten:
  
sudo systemctl enable xrdp
sudo systemctl start xrdp

Nun müssen wir die remote Desktop Default Einstellungen für unseren pvadmin user einrichten.
Unter dem "Cinnamon Desktop" gelten die folgenden Einstellungen

Wir gehen in das home Verzeichnis von pvadmin (bei mir /home/pvadmin) über den Befehl
cd 
und prüfen dies über
pwd

![Bild](images/Pasted_image_20251030101958.png)

Danach legen wir eine .xsession datei an, und ändern die Berechtigung dafür über

echo "cinnamon-session" > ~/.xsession
chmod +x ~/.xsession

Nun starten wir das xrdp service neu:
sudo systemctl restart xrdp

Prüfen ob das Service aktiv ist über

sudo systemctl status xrdp (ABBRUCH der Session Abfrage mit "STRG+C")

WICHTIG: Bei der Verwendung von Remote Desktop darf nicht zeitgleich auch direkt über die VM von Linux Mint eingeloggt worden sein, sonst kann der Remote Desktop nicht aufgebaut werden.

Es funktioniert nur, wenn man im LogIN Screen bleibt:
### Testen der RDP Erreichbarkeit:

In Windows den RDP aufrufen: Darin die IP Adresse eintragen. 
![Bild](images/Pasted_image_20251030102008.png)

Bestätigen mit Ja, eventuell gleich eine erneute Anfrage unterbinden

![Bild](images/Pasted_image_20251030102017.png)

![Bild](images/Pasted_image_20251030102021.png)

Danach kann auf den LinuxMint VM per RDP zugegriffen werden.

## Backup & RESTORE per TimeShift APPLIKATION

In diesem Stadium empfiehlt sich nun ein Backup vom derzeitigen Stand der VM. In Linux Mint selbst kann dies über TimeShift erfolgen. Oder man legt einen "Snapshot" über die VM Umgebung der gesamten VM an.

Vorteil: Sollte die GEN24 Installation nicht klappen, kann einfach von vorne begonnen werden, nachdem man diesen Linux Mint Zustand wieder zum Zeitpunkt des Snapshots über TimeShift "Restore", oder innerhalb der "VM Umgebung" hergestellt hat.

Dazu rufen wir die "Timeshift" APP direkt in Linux Mint auf, und geben das pvadmin passwort ein

![Bild](images/Pasted_image_20251030102029.png)

Nun einfach einen Snapshot über den "CREATE" Menübutton  starten..

![Bild](images/Pasted_image_20251030102033.png)

![Bild](images/Pasted_image_20251030102037.png)

Sobald dieser Abgeschlossen ist, kann noch ein Kommentar eingefügt werden, um die Sicherung zu beschreiben.

![Bild](images/Pasted_image_20251030102045.png)
HINWEIS: Sollte etwas nun schief laufen, kann zu dem jetzigen Zustand retour gewechselt werden, indem man Timeshift aufruft und im MENÜ den "RESTORE" Prozess startet. 

Auch kann über "SCHEDULER" eine tägliche Sicherung eingerichtet werden. Besonders hilfreich für die GEN24 Datenbanken, welche über die Zeit wichtige Performance Daten der PV Benützung, beinhalten. (PV Historie; PV Auslastung usw..)

Dies über "Settings / SCHEDULER"

![Bild](images/Pasted_image_20251030102050.png)

# Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script":

In Github von Gen24 können wir das Installation-Script von Wiggal herunter laden. 

Dazu Firefox in Linux Mint aufrufen, und auf die Github Seite von Gen24 gehen:

https://github.com/wiggal/GEN24_Ladesteuerung

Danach laden wir uns das aktuellste install_gen24.sh script (Main Repository empfohlen) herunter, indem wir auf das install_gen24.sh file im Github Repository klicken, und es mit "download raw file" in Linux Mint herunter laden.

![Bild](images/Pasted_image_20251030102100.png)

![Bild](images/Pasted_image_20251030102105.png)

Danach sollte es im home user Verzeichnis vom Admin User "pvadmin" unter "Downloads" verfügbar sein.

## Nötige Individualisierung (Gen24 User; Passwort ...)

Wenn man den im Skript vordefinierten "gen24" USER, dessen Passwort ändern möchte, ist dies vor dem Script start noch über den nano editor anzupassen.

![Bild](images/Pasted_image_20251030102112.png)

Was macht das Installation Script "install_gen24.sh"

* prüft die Linux Distro, und lädt die für Gen24 nötigen Pakete der Linux Distribution herunter
* prüft die Umgebung, zur Installation nötige Berechtigungen uvm.
* legt den GEN24 User samt dem GEN24 Homeverzeichnis an
* ladet und installiert den Gen24 Code aus github (derzeit immer das **Main Repository**)
* konfiguriert und aktiviert die crontab Einstellungen im GEN24 User, welche die einzelnen Gen24 scripte zeitlich über contab gesteuert, zyklisch aufrufen.
#### Optional: Anpassung der GEN24 Installationsvariablen:

USERNAME="gen24"  %% eigener User Name & Berechtigung für Gen24 %%
PASSWORD="gen24" %% User Passwort für "gen24" %% *) Das default passwort sollte unbedingt geändert werden* 
HOMEDIR="/home/gen24"  %% Gen24 User Homeverzeichnis %%
SHELL="/bin/bash" %% Shell Type sollte nicht geändert werden %%
REPO_URL="https://github.com/wiggal/GEN24_Ladesteuerung.git"  %% Repository sollte nicht geändert werden %%
REPO_DIR="/home/GEN24" %%Installationsverzeichnis vom GEN24 Code (Default Pfad)%%

HINWEIS: **Ich habe das DEFAULT passwort** für den User gen24 geändert, und alle sonstigen Einstellungen von Wiggal  bei den obigen Default Werten belassen.

Nun die gewünschten Parameter im Installation script anpassen und in Nano abspeichern **(STRG+X und danach die Änderungen mit Ja beantworten**)

Danach die Berechtigung des install scripts abändern, um dass script startbar zu machen:

chmod 755 ./install_gen24.sh 

Danach das script mit ./install_gen24.sh starten und die Angaben im script folgen

![Bild](images/Pasted_image_20251030102123.png)

Nun werden die entsprechenden Python / PHP Pakete aus Debian / Ubuntu (bei Linux Mint) oder alternativen Linux Derivaten heruntergeladen. 

Nachdem die Pakete installiert wurden wird das gewünschte Home Verzeichnis abgefragt: 
Hier empfiehlt es sich den Standard Vorschlag zu belassen: (Für /home/GEN24 **mit "n" beantworten**)
![Bild](images/Pasted_image_20251030102129.png)

Nun wird die IP Adresse wie das "customer" passwort des Fonius WS abgefragt. 
* Im meinem Beispiel wäre die Fronius IP Adresse: 10.10.10.230.
* Nun ebenfalls das "Customer" Passwort (nicht das Techniker! Passwort) eingeben

Nachdem die Angaben vervollständigt wurden, kommt die letzte Abfrage zur Installation der Gen24 python scripte welche danach über die Einträge im contab time scheduler aufgerufen werden, und unter dem nun generierten Linux user "gen24" laufen.
![Bild](images/Pasted_image_20251030102135.png)

Der erfolgreiche Abschluss der Installation wird danach angezeigt.

![Bild](images/Pasted_image_20251030102139.png)

# Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:

Gehen wir direkt auf die IP Adresse des oben eingerichteten GEN24 Clients (bei mir http://10.10.10.6) sollte der Apache2 Server bereits erreichbar sein, und die Default Page anzeigen:

![Bild](images/Pasted_image_20251030102144.png)

 Erweitern wir die Adresse um den Port 2424, erscheint erstmals die GEN24 WEBGUI:

![Bild](images/Pasted_image_20251030102148.png)

Im Menü Reiter "config" können wir auch gleich prüfen, welche Version installiert wurde. 
(aus dem "Main Repository")
## Nun prüfen wir die angelegten Cronjobs im user gen24

Wechsel auf user gen24 mit 
su - gen24

Anteige der vorinstallierten  jobs mit
crontab -l

![Bild](images/Pasted_image_20251030102201.png)

Hinweis: Falls Änderungen erwünscht sind, erfolgen diese über den Editor nano oder vi, und werden mit dem contab Befehl "-e" aufgerufen.
crontab -e  

# Anpassung der Web GUI & Gen24 Konfiguration

Einer der vielen Vorteile des GEN24 WebGUIs ist, das GEN24 Konfiguration direkt im WEBGUI erfolgen kann. Dieses schreibt die Konfigurationsparameter in die jeweilige Datei *.ini* wo aus Sicherheitsgründen zur Editierung ein  Passwort benötigt wird.

## Kurzbeschreibung des Konfig-Konzeptes

Die jeweiligen *NAME.ini Dateien* beinhalten immer die Default Werte. Dessen Aufbau ändern sich sehr häufig im Laufe der GEN24 Weiterentwicklung.

Damit die lokale, individuelle Konfiguration leicht nachgezogen werden kann, und nicht im Zuge eines Updates überschrieben wird , wird die Konfiguration in jenen Dateien mit der Endung *NAME_priv.ini Datei* geschrieben.

Alle Konfigurationsdateien liegen immer im Unterverzeichnis CONFIG von Gen24

![Bild](images/Pasted_image_20251030102214.png)
## Kurzbeschreibung der wichtigsten "INI" Dateien:

**weather:** Konfiguration der Wetterdaten Abfrage & Quellen
**charge:** Konfiguration des Lade & Entladeverhaltens
**default:** Konfiguration der wichtigsten Umgebungsparameter zur WS Ansteuerung
**dynprice:** Konfiguration der dynamischen Strompreise & Anfrage Quellen
**winter:** spezielle, zeitabhängige Konfiguration (z.b: nur gültig in Wintermonaten)

Hinweis: Auf die einzelnen Konfigurationsparameter wird hier nicht genauer eingegangen. Weitere Details sind im GEN24 Github (WIKI, Dokumentation) zu finden.
## Konfiguration der WEBGUI über config.php

Nun sollten wir noch Anpassungen der WEBGUI vornehmen, welche die Anzeigeparameter & das Passwort zur Änderung aller "INI" Konfig Dateien über das WEBGUI, festlegen.

Die wichtigsten Parameter im config.php, welches im Unterverzeichnis "html" liegt sind:

$PV_Leistung_KWp = 11.4;  %% Bitte hier die korrekte PV Leistung eintragen. In meinem Fall 7.12 %% $Faktor_PVLeistung_Prognose = 1.00;
$Diagrammgrenze = 25000;
$passwd_configedit = "0815"; *) Das "Default Passwort" sollte auf einen anderen PIN geändert werden

![Bild](images/Pasted_image_20251030102225.png)

-------------------------

TIPPS & TRICKS:

# Install Script & GITHUB Update Tipps:

## MAIN RELEASE (Update über Install Script)

Sobald eine Änderung im Main Repostory stattfindet (MAIN RELEASE), kann dies über den erneuten Aufruf des "install scripts" erfolgen. 

# Minor oder Beta RELEASE Update (per git befehl)

Sollte ein Update auf eine "Minor / Beta" Version nötig sein, welche noch nicht im MAIN Repository liegt, kann das Update manuell erfolgen. 

**Hinweis:** Jedes Update von Minor bzw. Beta Releases kann **unbekannte Risiken und Fehler** hervorrufen. So wird empfohlen, IMMER vorher einem Update **ein aktuelles Backup** aller GEN24 Dateien zu ziehen
(besonders wichtig sind alle SQL Datenbank Dateien, da diese eure gesamte Historie & aktuellsten Prognose Werte beinhalten)

Über User Gen24, in das Verzeichnis /home/GEN24 gehen
cd /home/GEN24

Die wichtigsten git Befehle sind dabei:

git status *) Anzeige der aktuellen REPO über Befehl*
git fetch *) zeigt alle verfügbaren REPOs an*
git checkout v0.38.8 *) wechselt in diesem Beispiel auf die REPO Version v.0.38.8*
git checkout main *) wechselt auf die "MAIN" Repo von Gen24*
git pull *)  Zieht den "geänderten Code" aus der zuvor "aus-gecheckten" REPO

Tipp: Dateien die zukünftig nicht mehr überschieben werden sollen (z.B. weatherData.sqlite) könnten in die Datei .gitignore aufgenommen werden.
# BEISPIEL: Update von 0.38.7 auf 0.38.8

1) Wechsel in das Gen24 Verzeichnis.
2) Prüfen der aktuellen Version mit git status  (v.0.38.7)

![Bild](images/Pasted_image_20251030102240.png)

3) "Aus-checken" in die gewünschte Version 0.38.8

![Bild](images/Pasted_image_20251030102244.png)

4) Update des Codes mit 
git pull

Danach werden die Code Änderungen aus der Nachfolgerversion "0.38.8" gezogen, und überschrieben.
# DRAFT!: SAMBA Share für einfachen GEN24 Zugriff einrichten

Sollten Dateien aus der GEN24 heruntergeladen, direkt über externe Tools (notepad ++) in Windows editiert oder extern gesichert werden, kann die Einrichtung eines SAMBA Shares durchaus von Vorteil sein. 

Damit kann dann über Windows direkt auf das GEN24 Hauptverzeichnis zugegriffen werden.

Quelle der Anleitung: https://forums.linuxmint.com/viewtopic.php?t=377372

1) sudo apt install samba *) Samba Pakete installieren
2) Nun SAMBA Passwort für PVAdmin setzen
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
> 
***


