<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. -->
## Inhaltsverzeichnis
- [Einleitung](#einleitung)
- [Beispiel Umgebung](#beispiel-umgebung)
- [Welche Themen umfasst diese Anleitung:](#welche-themen-umfasst-diese-anleitung)
- [Nötige Vorbereitungen](#ntige-vorbereitungen)
    - [Empfohlene VM Einstellungen während der Installation:](#empfohlene-vm-einstellungen-whrend-der-installation)
    - [Empfohlene VM Einstellungen im Betrieb](#empfohlene-vm-einstellungen-im-betrieb)
    - [Weitere spezifische Daten, welche zur Installation nötig sind.:](#weitere-spezifische-daten-welche-zur-installation-ntig-sind)
- [Linux Mint - OS Basis-Installation in der VM](#linux-mint---os-basis-installation-in-der-vm)
- [Linux Mint - Optimierung für Gen24 Ladesteuerung](#linux-mint---optimierung-fr-gen24-ladesteuerung)
  - [Einrichten einer statischen IP Adresse](#einrichten-einer-statischen-ip-adresse)
  - [SSH Zugriff aktivieren](#ssh-zugriff-aktivieren)
  - [Linux Mint OS Update](#linux-mint-os-update)
  - [Bei QEMU empfiehlt es sich auch die "KVM Treiber" in Linux zu installieren: (optional)](#bei-qemu-empfiehlt-es-sich-auch-die-kvm-treiber-in-linux-zu-installieren-optional)
  - [Remote Desktop Installation für Windows RDP Zugriff (optional)](#remote-desktop-installation-fr-windows-rdp-zugriff-optional)
    - [Testen der RDP Erreichbarkeit:](#testen-der-rdp-erreichbarkeit)
  - [Backup & RESTORE per TimeShift Applikation](#backup-restore-per-timeshift-applikation)
- [Einfaches SAMBA Share für GEN24 Zugriff einrichten](#einfaches-samba-share-fr-gen24-zugriff-einrichten)
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->


# Einleitung

Dies ist die ausführliche Installationsanleitung für Gen24, in der die Linux-Mint-Installation beschrieben wird.

Das Linux Mint Betriebssystem wurde auf einer virtuellen Maschine (QEMU - Linux VM) installiert. Diese Anleitung hilft auch bei der direkten Installation auf einer entsprechenden Hardware, wo eine andere Debian / Ubuntu Distribution bereits läuft, oder auch lauffähig ist. 

Die OS Installation von weiteren Lösungen, wie die Installation auf einem Raspberry Pi oder in einer Docker Container Umgebung werden hier nicht beschrieben, aber die Vorbereitung und Installation der hier beschriebenen GEN24 Installationsroutine läuft auch unter den alternativen OS Umgebungen, gleichermaßen ab.

**Hauptschritte:** 

1. **Start**
2. **Vorbereitung & Planung**
    - VM-Einstellungen festlegen (RAM, CPU, HDD, Netzwerk)
    - Spezifische Daten sammeln (IP, User, Passwort, Hostname)
3. **Linux Mint OS Basisinstallation**
    - ISO herunterladen
    - VM einrichten und booten
    - Installation durchführen (Sprache, Layout, Partitionierung, User anlegen)
4. **Optimierung für Gen24**
    - Statische IP konfigurieren
    - SSH aktivieren
    - OS-Update durchführen
    - Optional: KVM-Treiber installieren
    - Optional: Remote Desktop einrichten
5. **Backup & Restore einrichten**
    - Timeshift Snapshot erstellen
6. **Optional: Samba Share konfigurieren**
# Beispiel Umgebung

In meinem Beispiel wird Linux Mint in einer Virtualisierungsumgebung als Virtuelle Maschine (VM) installiert. Die Anleitung kann aber auch für andere, Ubuntu basierte Linux Varianten herangezogen werden.

Es soll u.a. auch Einsteigern die leichtere Möglichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" leicht zu meistern.

**Ich verwende folgende Umgebung dazu:**

**Virtualisierungsumgebung**:  QEMU (aus UNRAID Server). Alternativen sind u.a. auch Proxxmox. oder Virtual-Box oder ähnliche VM Umgebungen 
**Betriebssystem:** Linux Mint in aktueller Version: Die Cinnamon Edition

Warum verwende ich Linux Mint:

* Schlanke Linux Distribution
* Einfach handbarer und gut ansprechender grafischer Desktop (Cinnamon Variante)
* Einfache Backup / Snapshot Sicherung über OS Tools (Timeshift)
* Remote Access per ssh 
* Remote Desktop Zugriff über VNC, bzw. ich verwende "Remote Desktop" von Windows dafür
* Ich nütze auch die VM Umgebung zur einfachen Sicherung. Vorteil die gesamte VM einfach auf eine andere Host-Umgebungen zu transferieren, und zentrale Steuerung; Nutzung von verfügbaren HW Ressourcen welche bereits 24/7 in Betrieb sind. (bei mir UNRAID, Alternativ jede NAS mit VM Umgebung (Proxmox; Synology uvm..)
* Ich habe eine eigene "Testinstanz" als VM Clone erzeugt, um neue "Major- und Minor-Releases" von Gen24 austesten zu können, ohne Risiko eines Fehlers in meiner Produkt-Umgebung. 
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
Virtuelle Grafikkarte: QFX (best)
Virtuelle Netzwerkkarte: virtio-net (oder jede andere 1GB Alternative reicht auch aus (intel, realtek ...))

Die VMDisk-Größe könnte auch nur 32GB  sein, nur gibt es dadurch sehr wenig "Speicherplatzreserven" für laufende Backups aus der "Timeshift" APP.  Nach der initialen Einrichtung sind bei Linux Mint 22.2 noch ca. 49 GB verfügbar. (von initial 64GB). Bei initial nur "32GB" dann entsprechend weniger.

![Bild](images/Pasted_image_20251030101613.png)

VMDISK Format: qcow2 

*HINWEIS:* Bei meinem UNRAID verwende ich qcow2 (nicht raw) als Ausgangsbasis zur VMDISK Erstellung, Mit qcow2 wird realer HDD Space eingespart, mit leicht weniger I/O Performance was aber beim Gen24 sicher nicht ins Gewicht fällt.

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
	* default ist **"0815"** 
	*HINWEIS:* Eine Änderung auf einen anderen PIN wird dringend empfohlen!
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
7) Multimedia Codes Treiber Installation auswählen, oder die Installation der Treiber offen lassen
![Bild](images/Pasted_image_20251030101727.png)
8) Es kommt nun die Frage der Disk Installation. In Falle einer neuen Installation reicht das default Setup, wo der gesamt verfügbare HDD space formatiert wird (die 64GB der VMDISK) 
![Bild](images/Pasted_image_20251030101737.png)

![Bild](images/Pasted_image_20251030101742.png)
12) Nun die Lokation auswählen. In meinem Fall ist dies Wien
![Bild](images/Pasted_image_20251030101751.png)
13) Nun die User Login Daten festlegen. 
![Bild](images/Pasted_image_20251030101759.png)

TIP: Mit anklicken von "Log in automatically" erfolgt der automatische Log In als pvadmin beim Booten des PCs / der VM. Hier wähle ich jene Methode, wo die Passwort Eingabe zum Login immer erforderlich ist. (= Eine bessere Sicherheit vor unbefugtem Zugriff)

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
```bash 
ifconfig -a
``` 
![Bild](images/Pasted_image_20251030101925.png)

Aus einem anderen Windows oder Linux Client kann nun die Erreichbarkeit mit Ping geprüft werden:
```bash 
ping 10.10.10.6
``` 

![Bild](images/Pasted_image_20251030101932.png)
## SSH Zugriff aktivieren

Damit wir die kommende Installation besser handhaben können, empfiehlt es sich einen SSH Zugang einzurichten, um danach über ein Terminal Programm (siehe putty) direkt die Installation fortsetzen zu können. Das erleichtert die nachfolgende Installation über "COPY & PASTE" der kommenden Befehle. So öffnen wir nun das Terminal direkt in Linux Mint, um SSH einzurichten:

```bash 
sudo apt-get install openssh-server -y
```

Autostart des Services einrichten:

```bash 
sudo systemctl start ssh
```
```bash
sudo systemctl enable ssh
```

Nun Linux Mint erneut neu starten. Dies mit dem Befehl:
```bash 
sudo reboot
```

Danach kann im bevorzugten Terminal Programm über ssh auf die Linux Mint installation zugegriffen werden. (bei mir ssh auf die IP Adresse "10.10.10.6"). Login per User: pvadmin + dem passwort:

![Bild](images/Pasted_image_20251030101940.png)
## Linux Mint OS Update

Nun das OS auf den letzten Stand bringen. Dies mit den Befehlen im Terminal oder per "Update Manager" welcher bei neuen Updates rechts unten im Desktop erscheint

![Bild](images/Pasted_image_20251030101947.png)

```bash 
sudo apt update
```
```bash 
sudo apt upgrade
```

Neustart mit reboot, nachdem das Upgrade durchlaufen wurde.
```bash 
sudo reboot
```

## Bei QEMU empfiehlt es sich auch die "KVM Treiber" in Linux zu installieren: (optional)

```bash 
apt update && apt -y install qemu-guest-agent
```

Autostart des Services einrichten:
```bash 
systemctl enable --now qemu-guest-agent
```

Hinweis: Es kann sein, das im Zuge der Prozess Einrichtung über systemctl sehr oft zur "Authentication" Einrichtung das pvadmin passwort abgefragt wird. 
## Remote Desktop Installation für Windows RDP Zugriff (optional)

Wenn direkt über den Remote Desktop von u.a. "Windows 11 PRO" ein Fernzugriff erfolgen soll, kann der RDP Programm Zugriff dafür auch eingerichtet werden. Dazu gibt es einige Anleitungen im Internet, wie die folgende:

1) XRDP Packete installieren:

```bash 
sudo apt install xrdp xorgxrdp -y
```
 
2) Lokale Linux Firewall abändern, und RDP connections erlauben:

```bash 
sudo ufw allow 3389/tcp
```
   
 Autostart des Services einrichten:
  
```bash 
sudo systemctl enable xrdp
```
```bash 
sudo systemctl start xrdp
```

Nun müssen wir die remote Desktop Default Einstellungen für unseren pvadmin user einrichten.
Unter dem "Cinnamon Desktop" gelten die folgenden Einstellungen

Wir gehen in das home Verzeichnis von pvadmin (bei mir /home/pvadmin) über den Befehl
```bash 
cd
```
und prüfen dies über
```bash 
pwd
```

![Bild](images/Pasted_image_20251030101958.png)

Danach legen wir eine .xsession datei an, und ändern die Berechtigung dafür über

```bash 
echo "cinnamon-session" > ~/.xsession
```
```bash 
chmod +x ~/.xsession
```

Nun starten wir das xrdp service neu:
```bash 
sudo systemctl restart xrdp
```

Prüfen ob das Service aktiv ist über

```bash 
sudo systemctl status xrdp
```

*Hinweis:* Ein Abbruch der damit geöffneten Session Abfrage ist mit "STRG+C" zu erreichen

*WICHTIG:* Bei der Verwendung von Remote Desktop darf nicht zeitgleich auch direkt über die VM von Linux Mint eingeloggt worden sein, sonst kann der Remote Desktop nicht aufgebaut werden. Es funktioniert nur, wenn man sich auf dem Client / der VM im "Log-IN" Welcome Screen befindet.
### Testen der RDP Erreichbarkeit:

In Windows den RDP aufrufen: Darin die IP Adresse eintragen. 
![Bild](images/Pasted_image_20251030102008.png)

Bestätigen mit Ja, eventuell gleich eine erneute Anfrage unterbinden

![Bild](images/Pasted_image_20251030102017.png)

![Bild](images/Pasted_image_20251030102021.png)

Danach kann auf den LinuxMint VM per RDP zugegriffen werden.
## Backup & RESTORE per TimeShift Applikation

In diesem Stadium empfiehlt sich nun ein Backup vom derzeitigen Stand der VM. In Linux Mint selbst kann dies über TimeShift erfolgen. Oder man legt einen "Snapshot" über die VM Umgebung der gesamten VM an.

Vorteil: Sollte die GEN24 Installation nicht klappen, kann einfach von vorne begonnen werden, nachdem man diesen Linux Mint Zustand wieder zum Zeitpunkt des Snapshots über TimeShift "Restore", oder innerhalb der "VM Umgebung" hergestellt hat.

Dazu rufen wir die "Timeshift" APP direkt in Linux Mint auf, und geben das pvadmin passwort ein

![Bild](images/Pasted_image_20251030102029.png)

Nun einfach einen Snapshot über den "CREATE" Menübutton  starten..

![Bild](images/Pasted_image_20251030102033.png)

![Bild](images/Pasted_image_20251030102037.png)

Sobald dieser Abgeschlossen ist, kann noch ein Kommentar eingefügt werden, um die Sicherung zu beschreiben.

![Bild](images/Pasted_image_20251030102045.png)
*Hinweis:* Sollte etwas nun schief laufen, kann zu dem jetzigen Zustand retour gewechselt werden, indem man Timeshift aufruft und im MENÜ den Restore-Prozess startet. 

Auch kann über "SCHEDULER" eine tägliche Sicherung eingerichtet werden. Besonders hilfreich für die GEN24 Datenbanken, welche über die Zeit wichtige Performance Daten der PV Benützung, beinhalten. (PV Historie; PV Auslastung usw..)

Dies über "Settings / SCHEDULER"

![Bild](images/Pasted_image_20251030102050.png)

*HINWEIS:* Um auch das GEN24 Homeverzeichnis zu sichern, bedarf es einer weiteren Einstellung welche erst nach Abschluss der GEN24 Installation (Siehe [[Gen24 Installation per Install Script (Schritt 2)]] ) eingerichtet werden kann.
# Einfaches SAMBA Share für GEN24 Zugriff einrichten

Sollten Dateien aus der GEN24 heruntergeladen, direkt über externe Tools (z.B: "notepad++") in Windows editiert oder extern gesichert werden, kann die Einrichtung eines SAMBA Shares durchaus von Vorteil sein. 

Damit kann dann über Windows direkt auf das GEN24 Hauptverzeichnis zugegriffen werden.

Quelle der Anleitung: https://forums.linuxmint.com/viewtopic.php?t=377372

 Falls nicht schon vorab installiert, bedarf es der Samba Pakete. Hier der Befehl zur Installation:
 
```bash 
sudo apt install samba
```

Nun SAMBA Passwort für PVAdmin setzen:
```bash 
sudo smbpasswd -a pvadmin
```
```bash 
sudo smbpasswd -e pvadmin
```

Danach mit nano die Samba Config Datei wie folgt erweitern:

```bash 
nano /etc/samba/smb.conf
```

*HINWEIS:* Bitte entsprechend deiner Konfiguration in der smd.conf Datei anpassen!

```ini
[sharename]
    comment = GEN24 Ladesteuerung
    path = /home/pvadmin/GEN24
    valid users = pvadmin
    read only = no
    browseable = yes
    public = no
    writable = yes
```


Einrichtung & Neustart des SMB Prozesses über:

```bash 
sudo systemctl restart smbd
```

Danach kann der Status vom SMB abgefragt werden:

```bash 
systemctl status smbd
```

