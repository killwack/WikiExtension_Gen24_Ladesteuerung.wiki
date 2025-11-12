<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. -->
## Inhaltsverzeichnis
- [Einleitung](#einleitung)
- [Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script"](#installation-der-gen24-ladesteuerung-per-gen24-installation-script)
    - [Über Curl Befehl:](#ber-curl-befehl)
    - [Oder manuell als Download:](#oder-manuell-als-download)
  - [Nötige Individualisierung (Gen24 User; Passwort ...)](#ntige-individualisierung-gen24-user-passwort)
      - [Optional: Anpassung der GEN24 Installationsvariablen:](#optional-anpassung-der-gen24-installationsvariablen)
- [Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:](#erster-zugriff-auf-die-gen24-ladesteuerung-webgui)
  - [Nun prüfen wir die angelegten Cronjobs im user gen24](#nun-prfen-wir-die-angelegten-cronjobs-im-user-gen24)
- [Anpassung der Web GUI & Gen24 Konfiguration](#anpassung-der-web-gui-gen24-konfiguration)
  - [Kurzbeschreibung des Konfig-Konzeptes](#kurzbeschreibung-des-konfig-konzeptes)
  - [Kurzbeschreibung der wichtigsten "INI" Dateien:](#kurzbeschreibung-der-wichtigsten-ini-dateien)
  - [Konfiguration der WEBGUI über config.php](#konfiguration-der-webgui-ber-configphp)
  - [Erweiterte Sicherung der GEN24 Installation über TimeShift (in Linux Mint)](#erweiterte-sicherung-der-gen24-installation-ber-timeshift-in-linux-mint)
- [Weitere TIPPS & TRICKS:](#weitere-tipps-tricks)
  - [Änderung von gen24 Crontab Einträgen](#nderung-von-gen24-crontab-eintrgen)
  - [Manueller Aufruf von gen24 scripts.](#manueller-aufruf-von-gen24-scripts)
  - [Install Script & GITHUB Update Tipps:](#install-script-github-update-tipps)
    - [MAIN RELEASE (Update über Install_Script)](#main-release-update-ber-installscript)
    - [Minor oder Beta RELEASE Update (Manuell, per git Befehle)](#minor-oder-beta-release-update-manuell-per-git-befehle)
    - [BEISPIEL: Update von 0.38.7 auf 0.38.8](#beispiel-update-von-0387-auf-0388)
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->


# Einleitung

Dieser Abschnitt befasst sich mit der Installation der Gen24 Umgebung in Linux über das von Wiggal erstellte install_gen24.sh Script.

Es soll u.a. auch Einsteigern die leichtere Möglichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" einfacher zu meistern.

Wie eine Linux Umgebung vorbereitet wird, und was dazu nötig ist kann in einem separaten Wiki Eintrag unter Schritt 1: [[Linux Mint OS Installation für Gen24 (Schritt 1)]] nachgelesen werden.

Übersicht:

- **Download des Installationsskripts**
    - Per `curl` oder manuell via GitHub
- **Individualisierung**
    - User/Passwort anpassen
    - Optional: Installationsvariablen ändern
- **Skript ausführbar machen**
    
- **Skript starten**
    - Pakete installieren
    - Home-Verzeichnis festlegen
    - IP-Adresse & Fronius-Passwort eingeben
- **Installation abschließen**
    - Python/PHP Pakete installiert
    - Cronjobs eingerichtet
- **Erster Zugriff auf WebGUI**
    - Apache erreichbar
    - WebGUI unter Port 2424 prüfen
- **Cronjobs prüfen**
    
- **WebGUI & Konfiguration anpassen**
    - INI-Dateien & config.php bearbeiten
- **Optional: Updates durchführen**
    - Main Release via Skript
    - Minor/Beta via Git
# Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script"

In Github von Gen24 können wir das Installation-Script von Wiggal herunterladen. 
### Über Curl Befehl:

Als User pvadmin aus dem Home Verzeichnis folgenden curl-Befehl absetzen:

```bash
curl https://raw.githubusercontent.com/wiggal/GEN24_Ladesteuerung/refs/heads/main/install_gen24.sh >install_gen24.sh
```

### Oder manuell als Download:

Dazu Firefox in Linux Mint aufrufen, und auf die Github Seite von Gen24 gehen:

https://github.com/wiggal/GEN24_Ladesteuerung

Danach laden wir uns das aktuellste install_gen24.sh script (Main Repository empfohlen) herunter, indem wir auf das install_gen24.sh file im Github Repository klicken, und es mit "download raw file" in Linux Mint herunter laden.

![Bild](images/Pasted_image_20251030102100.png)

![Bild](images/Pasted_image_20251030102105.png)

Danach sollte es im home user Verzeichnis vom Admin User "pvadmin" unter "Downloads" verfügbar sein.
## Nötige Individualisierung (Gen24 User; Passwort ...)

Wenn man den im Skript vordefinierten "gen24" USER, dessen Passwort ändern möchte, ist dies vor dem Scriptstart noch über den nano editor anzupassen.

![Bild](images/Pasted_image_20251030102112.png)

Was macht das Installation Script "install_gen24.sh"

* prüft die Linux Distro, und lädt die für Gen24 nötigen Pakete der Linux Distribution herunter
* prüft die Umgebung, zur Installation nötige Berechtigungen uvm.
* legt den GEN24 User samt dem GEN24 Homeverzeichnis an
* lädt und installiert den Gen24 Code aus github (derzeit immer das **Main Repository**)
* konfiguriert und aktiviert die crontab Einstellungen im GEN24 User, welche die einzelnen Gen24 Scripta zeitlich über crontab gesteuert, zyklisch aufrufen.
#### Optional: Anpassung der GEN24 Installationsvariablen:

* **USERNAME="gen24"**  eigener User Name & Berechtigung für Gen24
* **PASSWORD="gen24"** User Passwort für "gen24", wobei das Default passwort unbedingt geändert werden sollte
* **HOMEDIR="/home/gen24"**  Gen24 User Homeverzeichnis
* **SHELL="/bin/bash"** Shell Type sollte nicht geändert werden
* **REPO_URL**="https://github.com/wiggal/GEN24_Ladesteuerung.git"  Repository sollte nicht geändert werden
* **REPO_DIR="/home/GEN24"** Installationsverzeichnis vom GEN24 Code (Default Pfad)

*HINWEIS:* Ich habe das DEFAULT Passwort für den User gen24 geändert, und alle sonstigen Einstellungen von Wiggal bei den obigen Default Werten belassen.

Nun die gewünschten Parameter im Installationsskript anpassen und in Nano abspeichern **(STRG+X und danach die Änderungen mit Ja beantworten**)

Danach die Berechtigung des install scripts abändern, um dass script startbar zu machen:

```bash
chmod 755 ./install_gen24.sh
```

Danach das script mit ./install_gen24.sh starten und die Angaben im script folgen

![Bild](images/Pasted_image_20251030102123.png)

Nun werden die entsprechenden Python / PHP Pakete aus Debian / Ubuntu (bei Linux Mint) oder alternativen Linux Derivaten heruntergeladen. 

Nachdem die Pakete installiert wurden wird das gewünschte Home Verzeichnis abgefragt: 
Hier empfiehlt es sich den Standard Vorschlag zu belassen: (Für /home/GEN24 **mit "n" beantworten**)
![Bild](images/Pasted_image_20251030102129.png)

Nun wird die IP Adresse wie das "Customer" Profil Passwort des Fonius WS abgefragt. 
* In meinem Beispiel wäre die Fronius IP Adresse: 10.10.10.230.
* Nun ebenfalls das "Customer" Passwort (nicht das Techniker! Passwort) eingeben

Nachdem die Angaben vervollständigt wurden, kommt die letzte Abfrage zur Installation der Gen24 python scripte welche danach über die Einträge im contab-Zeitplaner aufgerufen werden, und unter dem nun generierten Linux user "gen24" laufen.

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

* Wechsel auf user gen24 mit
```bash 
su - gen24
```
* Anzeige der vorinstallierten  jobs mit 
```bash
crontab -l
```

![Pasted image 20251112094126.png](images/Pasted%20image%2020251112094126.png)
# Anpassung der Web GUI & Gen24 Konfiguration

Einer der vielen Vorteile des GEN24 WebGUIs ist, das GEN24 Konfiguration direkt im WEBGUI erfolgen kann. Dieses schreibt die Konfigurationsparameter in die jeweilige Datei *.ini* wo aus Sicherheitsgründen zur Editierung ein  Passwort benötigt wird.
## Kurzbeschreibung des Konfig-Konzeptes

Die jeweiligen *NAME.ini Dateien* beinhalten immer die Default Werte. Dessen Aufbau ändern sich sehr häufig im Laufe der GEN24 Weiterentwicklung.

Damit die lokale, individuelle Konfiguration leicht nachgezogen werden kann, und nicht im Zuge eines Updates überschrieben wird , wird die Konfiguration in jenen Dateien mit der Endung *NAME_priv.ini Datei* geschrieben.

Alle Konfigurationsdateien liegen immer im Unterverzeichnis CONFIG von Gen24

![Bild](images/Pasted_image_20251030102214.png)
## Kurzbeschreibung der wichtigsten "INI" Dateien:

* ***weather:** Konfiguration der Wetterdaten Abfrage & Quellen 
* ***charge:** Konfiguration des Lade & Entladeverhaltens 
* ***default:** Konfiguration der wichtigsten Umgebungsparameter zur WS Ansteuerung 
* ***dynprice:** Konfiguration der dynamischen Strompreise & Anfrage Quellen 
* ***winter:** spezielle, zeitabhängige Konfiguration (z.b: nur gültig in Wintermonaten) 

Hinweis: Auf die einzelnen Konfigurationsparameter wird hier nicht genauer eingegangen. Weitere Details sind im GEN24 Github (WIKI, Dokumentation) zu finden.
## Konfiguration der WEBGUI über config.php

Nun sollten wir noch Anpassungen der WEBGUI vornehmen, welche die Anzeigeparameter & das Passwort zur Änderung aller "INI" Konfig Dateien über das WEBGUI, festlegen.

Die wichtigsten Parameter im config.php, welches im Unterverzeichnis "html" liegt sind:

* $PV_Leistung_KWp = 11.4; Bitte hier die korrekte PV Leistung eintragen. In meinem Fall 7.12  
* $Faktor_PVLeistung_Prognose = 1.00;
* $Diagrammgrenze = 25000;
* $passwd_configedit = "0815" Das "Default Passwort" sollte auf einen anderen PIN geändert werden

![Bild](images/Pasted_image_20251030102225.png)

Danach können alle weiteren GEN24 Einstellungen über die WEB-GUI vorgenommen werden.
In diesem Beispiel ist die WEBGUI über IP: und Port 2424  http://10.10.10.6:2424 erreichbar.

-------------------------
## Erweiterte Sicherung der GEN24 Installation über TimeShift (in Linux Mint)

Sobald die Installation und Konfiguration der Gen24 Ladesteuerung abgeschlossen ist, sollte das TimeShift Backup so erweitert werden, das auch das /home/GEN24 Verzeichnis im Backup eingeschlossen wird.

Wie im Bild erkenntlich, kann dies im Settings Menü unter Filters (Filter) eingefügt werden, indem man wie hier beschrieben einstellt:

![Pasted image 20251111184613.png](images/Pasted%20image%2020251111184613.png)

Add Folder anklicken, und auf OK drücken.

![Pasted image 20251111185201.png](images/Pasted%20image%2020251111185201.png)
Über "andere Lokationen" den Computer auswählen, und in das Verzeichnis /home/GEN24 wechseln.

![Pasted image 20251111184722.png](images/Pasted%20image%2020251111184722.png)

![Pasted image 20251111184754.png](images/Pasted%20image%2020251111184754.png)

![Pasted image 20251111184901.png](images/Pasted%20image%2020251111184901.png)

Danach "Öffnen" drücken. Nun sollte das Verzeichnis in der Auswahl angezeigt werden. Nun noch "+" anklicken, um das /home/GEN24/ Verzeichnis zukünftig in den Backups zu inkludieren.

![Pasted image 20251111185040.png](images/Pasted%20image%2020251111185040.png)

So könnte dann die Backup-Snapshot Methode bei Änderungen von Gen24 oder dem Linux Mint Betriebssystem zur Anwendung kommen:

![Pasted image 20251112084344.png](images/Pasted%20image%2020251112084344.png)

# Weitere TIPPS & TRICKS:

## Änderung von gen24 Crontab Einträgen

Falls Änderungen erwünscht sind, erfolgen diese über den Editor nano oder vi, und werden mit dem contab Befehl "-e" aufgerufen.

```bash
crontab -e
```  

![Pasted image 20251112074351.png](images/Pasted%20image%2020251112074351.png)

Danach werden die aktiven crontab befehle angezeigt, und können direkt verändert werden. Mit der Taste STRG+X und der Aufforderung zum Speichern mit "Y" werden alle Änderungen sofort aktiviert.

Ein erneutes Anzeigen der aktivierten Crontab Einträge erfolgt mit
```bash
crontab -l
``` 

## Manueller Aufruf von gen24 scripts.

Für Testzwecke ist es nach Konfigurationsänderungen oft hilfreich, die GEN24 script manuell aufzurufen, um nicht auf die Zyklen der contrab Aufrufe warten zu müssen. Hier einfach den "absoluten" Pfad des gewünschten Scripts als gen24 user aufrufen:

Beispiel: 
* /home/GEN24/start_PythonScript.sh EnergyController.py logging  
* /home/GEN24/start_PythonScript.sh EnergyController.py schreiben 

Hinweis: 
* Im "logging" Modus werden keine Steuer-Commandos an den Wechselrichter gesendet
* Im "schreiben" Modus sendet das Gen24 Script die Steuer-Commandos an den Wechselrichter

## Install Script & GITHUB Update Tipps:

### MAIN RELEASE (Update über Install_Script)

Sobald eine Änderung im Main Repository stattfindet (MAIN RELEASE), kann dies über den erneuten Aufruf des "install scripts" erfolgen. 
### Minor oder Beta RELEASE Update (Manuell, per git Befehle)

Sollte ein Update auf eine "Minor / Beta" Version nötig sein, welche noch nicht im MAIN Repository liegt, kann das Update manuell erfolgen. 

**Hinweis:** Jedes Update von Minor bzw. Beta Releases kann **unbekannte Risiken und Fehler** hervorrufen. So wird empfohlen, IMMER vorher einem Update **ein aktuelles Backup** aller GEN24 Dateien zu ziehen
(besonders wichtig sind alle SQL Datenbank Dateien, da diese eure gesamte Historie & aktuellsten Prognose Werte beinhalten)

Über User Gen24, in das Verzeichnis /home/GEN24 gehen
```bash
cd /home/GEN24
```

Die wichtigsten git Befehle sind dabei:

* ```git status``` Anzeige der aktuellen REPO über den Befehl status
* ```git fetch```   zeigt alle verfügbaren REPOs an
* ```git checkout v0.38.8``` wechselt in diesem Beispiel auf die REPO Version v.0.38.8
* ```git checkout main``` wechselt auf die "MAIN" Repo von Gen24
* ```git pull``` Zieht den "geänderten Code" aus der zuvor "aus-gecheckten" REPO

Tipp: Dateien die zukünftig nicht mehr überschrieben werden sollen (z.B. weatherData.sqlite) könnten in die Datei .gitignore aufgenommen werden.
### BEISPIEL: Update von 0.38.7 auf 0.38.8

1) Wechsel in das Gen24 Verzeichnis.
2) Prüfen der aktuellen Version mit 
```bash 
git status
``` 

![Bild](images/Pasted_image_20251030102240.png)

3) "Auschecken" in die gewünschte Version 0.38.8 mit 
```bash 
git checkout v0.38.8
``` 

![Bild](images/Pasted_image_20251030102244.png)

4) Update des Codes mit 
```bash 
git pull
```

Danach werden die Code Änderungen aus der Nachfolgerversion "0.38.8" gezogen, und überschrieben.
