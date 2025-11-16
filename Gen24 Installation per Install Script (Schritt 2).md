<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. -->
## Inhaltsverzeichnis
- [Einleitung](#einleitung)
- [Installation per GEN24 Installation-Script](#installation-per-gen24-installation-script)
    - [Per Curl Befehl](#per-curl-befehl)
    - [Alternativ manuell per Download](#alternativ-manuell-per-download)
  - [Vorbereitung individueller Einstellungen](#vorbereitung-individueller-einstellungen)
      - [Anpassung der GEN24 Installationsvariablen](#anpassung-der-gen24-installationsvariablen)
- [Erster Zugriff auf das GEN24 WebGUI](#erster-zugriff-auf-das-gen24-webgui)
  - [Testen der angelegten Cronjobs](#testen-der-angelegten-cronjobs)
- [Anpassung der Gen24 Konfiguration](#anpassung-der-gen24-konfiguration)
  - [Kurzbeschreibung des Konfig-Konzeptes](#kurzbeschreibung-des-konfig-konzeptes)
  - [Kurzbeschreibung der wichtigsten "INI" Dateien](#kurzbeschreibung-der-wichtigsten-ini-dateien)
  - [Konfiguration der WEBGUI aus config.php](#konfiguration-der-webgui-aus-configphp)
  - [Erweiterte Sicherung der GEN24 Installation per TimeShift Snapshots](#erweiterte-sicherung-der-gen24-installation-per-timeshift-snapshots)
- [Weitere TIPPS und TRICKS](#weitere-tipps-und-tricks)
  - [Anpassung von gen24 Crontab Einstellungen](#anpassung-von-gen24-crontab-einstellungen)
  - [Manueller Aufruf von gen24 scripts](#manueller-aufruf-von-gen24-scripts)
  - [Install Script und GitHUB Update Tipps](#install-script-und-github-update-tipps)
    - [Manueller RELEASE Update](#manueller-release-update)
    - [BEISPIEL: Update von 0.38.7 auf 0.38.8](#beispiel-update-von-0387-auf-0388)
    - [Weitere git Befehle - unsortiert:](#weitere-git-befehle---unsortiert)
- [z.B. man möchte auf folgende ID zurücksetzen: 29013b6 (tag: v0.38.8)](#zb-man-mchte-auf-folgende-id-zurcksetzen-29013b6-tag-v0388)
    - [Beispiel - Gezielter Umstieg auf eine bestimmte Release](#beispiel---gezielter-umstieg-auf-eine-bestimmte-release)
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->








# Einleitung

Dieser Abschnitt befasst sich mit der Installation der Gen24 Umgebung in Linux über das von Wiggal erstellte install_gen24.sh Script.

Es soll u.a. auch Einsteigern die leichtere Möglichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" einfacher zu meistern.

Wie eine Linux Umgebung vorbereitet wird, und was dazu nötig ist kann in einem separaten Wiki Eintrag unter Schritt 1: [[Linux Mint OS Installation von Gen24 (Schritt 1)]] nachgelesen werden.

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
# Installation per GEN24 Installation-Script

In Github von Gen24 können wir das Installation-Script von Wiggal herunterladen. 
### Per Curl Befehl

Als User pvadmin aus dem Home Verzeichnis folgenden curl-Befehl absetzen:

```bash
curl https://raw.githubusercontent.com/wiggal/GEN24_Ladesteuerung/refs/heads/main/install_gen24.sh >install_gen24.sh
```

### Alternativ manuell per Download

Dazu Firefox in Linux Mint aufrufen, und auf die Github Seite von Gen24 gehen:

https://github.com/wiggal/GEN24_Ladesteuerung

Danach laden wir uns das aktuellste install_gen24.sh script (Main Repository empfohlen) herunter, indem wir auf das install_gen24.sh file im Github Repository klicken, und es mit "download raw file" in Linux Mint herunter laden.

![Bild](images/Pasted_image_20251030102100.png)

![Bild](images/Pasted_image_20251030102105.png)

Danach sollte es im home user Verzeichnis vom Admin User "pvadmin" unter "Downloads" verfügbar sein.
## Vorbereitung individueller Einstellungen

Wenn man den im Skript vordefinierten "gen24" USER, dessen Passwort ändern möchte, ist dies vor dem Scriptstart noch über den nano editor anzupassen.

![Bild](images/Pasted_image_20251030102112.png)

Was macht das Installation Script "install_gen24.sh"

* prüft die Linux Distro, und lädt die für Gen24 nötigen Pakete der Linux Distribution herunter
* prüft die Umgebung, zur Installation nötige Berechtigungen uvm.
* legt den GEN24 User samt dem GEN24 Homeverzeichnis an
* lädt und installiert den Gen24 Code aus github (derzeit immer das **Main Repository**)
* konfiguriert und aktiviert die crontab Einstellungen im GEN24 User, welche die einzelnen Gen24 Scripta zeitlich über crontab gesteuert, zyklisch aufrufen.
#### Anpassung der GEN24 Installationsvariablen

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

# Erster Zugriff auf das GEN24 WebGUI

Gehen wir direkt auf die IP Adresse des oben eingerichteten GEN24 Clients (bei mir http://10.10.10.6) sollte der Apache2 Server bereits erreichbar sein, und die Default Page anzeigen:

![Bild](images/Pasted_image_20251030102144.png)

 Erweitern wir die Adresse um den Port 2424, erscheint erstmals die GEN24 WEBGUI:

![Bild](images/Pasted_image_20251030102148.png)

Im Menü Reiter "config" können wir auch gleich prüfen, welche Version installiert wurde. 
(aus dem "Main Repository")
## Testen der angelegten Cronjobs

* Wechsel auf user gen24 mit
```bash 
su - gen24
```
* Anzeige der vorinstallierten  jobs mit 
```bash
crontab -l
```

![Pasted image 20251112094126.png](images/Pasted%20image%2020251112094126.png)
# Anpassung der Gen24 Konfiguration

Einer der vielen Vorteile des GEN24 WebGUIs ist, das GEN24 Konfiguration direkt im WEBGUI erfolgen kann. Dieses schreibt die Konfigurationsparameter in die jeweilige Datei *.ini* wo aus Sicherheitsgründen zur Editierung ein  Passwort benötigt wird.
## Kurzbeschreibung des Konfig-Konzeptes

Die jeweiligen *NAME.ini Dateien* beinhalten immer die Default Werte. Dessen Aufbau ändern sich sehr häufig im Laufe der GEN24 Weiterentwicklung.

Damit die lokale, individuelle Konfiguration leicht nachgezogen werden kann, und nicht im Zuge eines Updates überschrieben wird , wird die Konfiguration in jenen Dateien mit der Endung *NAME_priv.ini Datei* geschrieben.

Alle Konfigurationsdateien liegen immer im Unterverzeichnis CONFIG von Gen24

![Bild](images/Pasted_image_20251030102214.png)
## Kurzbeschreibung der wichtigsten "INI" Dateien

* ***weather:** Konfiguration der Wetterdaten Abfrage & Quellen 
* ***charge:** Konfiguration des Lade & Entladeverhaltens 
* ***default:** Konfiguration der wichtigsten Umgebungsparameter zur WS Ansteuerung 
* ***dynprice:** Konfiguration der dynamischen Strompreise & Anfrage Quellen 
* ***winter:** spezielle, zeitabhängige Konfiguration (z.b: nur gültig in Wintermonaten) 

Hinweis: Auf die einzelnen Konfigurationsparameter wird hier nicht genauer eingegangen. Weitere Details sind im GEN24 Github (WIKI, Dokumentation) zu finden.
## Konfiguration der WEBGUI aus config.php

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
## Erweiterte Sicherung der GEN24 Installation per TimeShift Snapshots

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

# Weitere TIPPS und TRICKS

## Anpassung von gen24 Crontab Einstellungen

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

## Manueller Aufruf von gen24 scripts

Für Testzwecke ist es nach Konfigurationsänderungen oft hilfreich, die GEN24 script manuell aufzurufen, um nicht auf die Zyklen der contrab Aufrufe warten zu müssen. Hier einfach den "absoluten" Pfad des gewünschten Scripts als gen24 user aufrufen:

Beispiel: 
* /home/GEN24/start_PythonScript.sh EnergyController.py logging  
* /home/GEN24/start_PythonScript.sh EnergyController.py schreiben 

Hinweis: 
* Im "logging" Modus werden keine Steuer-Commandos an den Wechselrichter gesendet
* Im "schreiben" Modus sendet das Gen24 Script die Steuer-Commandos an den Wechselrichter

## Install Script und GitHUB Update Tipps

### Manueller RELEASE Update 

Sollte ein Update auf eine höhere Version nötig sein, kann das Update manuell erfolgen. 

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
### Weitere git Befehle - unsortiert:

```
git checkout main   # auf main wechseln
		git pull    # main auf aktuellen Stand bringen
git log --oneline -50 # Die letzten 50 Commits anzeigen, um die Entwickler Historie anzuzeigen
# z.B. man möchte auf folgende ID zurücksetzen: 29013b6 (tag: v0.38.8)
git reset --hard 29013b6 # damit ist main auf v0.38.8
```
### Beispiel - Gezielter Umstieg auf eine bestimmte Release

In diesem Beispiel befindet man sich nicht im main repository, sondern direkt im release pfad 0.38.8, was mit dem befehl git branch und git status angezeigt werden kann. 

Ein Rückstieg kann im Fehlerfall nützlich sein, oder wenn man gezielt auf eine vorherige Version zurück steigen will: 

VORSICHT: Alle vorhandenen Code Dateien im Repository werden damit aber überschrieben. 
**Hinweis:** Es ist wichtig, vorab dem eine Sicherung über Timeshift, oder manuell vom gesamten /home/GEN24 Verzeichnis zu machen, um bei Problemen Datenverluste vermeiden zu können.

Einzelschritte:

* Wir wollen in den Main Branch umsteigen, und dort auf release 0.38.8 wechseln.
* Wir prüfen im Main repository, auf welchem release pfad wir uns grade befinden
* Führen einen git abgleich auf die release 0.38.8 in main durch.
* Prüfen die git release danach

Mit git status prüfen wir nun, wo wir uns gerade befinden

![Pasted image 20251116094011.png](images/Pasted%20image%2020251116094011.png)

Der * zeigt den aktuellen repository pfad an, wo man sich derzeit befindet:

![Pasted image 20251116094137.png](images/Pasted%20image%2020251116094137.png)

Um nun nach Main zu wechseln, und auf darin auf eine vorherige Release wechseln zu können, muss auf die entsprechende Release ID zurücksetzen werden.

Wir wechseln nun in das main repository mit:

![Pasted image 20251116094643.png](images/Pasted%20image%2020251116094643.png)

Sehen anhand der Ausgabe, das wir im Main nicht am Letztstand der verfügbaren Releases sind. Können dies nochmals verifizieren, indem wir die Entwickler Historie anzeigen lassen: (-10 limitiert auf 10 vorherige releas auflistungen)

```
git log --oneline --decorate --graph -10
```

**Hinweis:**  Mit obigem Befehl starten wir einen eigenen Anzeige Modus, wo die Historie mit Pfeil auf und Ab bequemer angezeigt werden kann. Der Anzeige Modus kann mit der **Taste "q"** beendet werden.
Wir suchen nun nach der HEAD Info: In meinem Fall sieht man, das wir uns im main in der release 0.38.6 befinden:

![Pasted image 20251116100304.png](images/Pasted%20image%2020251116100304.png)

Wir wollen nun auf 0.38.8 wechseln. Dazu müssen wir uns den aktuellen code holen (upgraden), und danach von dieser Version wieder auf 0.38.8 zurück steigen (downgraden)

So bringen wir Main auf den letztgültigen Release-Stand 
**(VORSICHT - ältere Code Daten werden damit nun überschrieben!)**
```
git pull
```

Prüfen die version erneut mit 50 commit anzeigen 
```
git log --oneline --decorate --graph -50
```

Erkennen nun über die HEAD Anzeige im Log, das wir uns auf Release 0.40.1 in main befinden, mit der ID 95f3e9c

![Pasted image 20251116101300.png](images/Pasted%20image%2020251116101300.png)

Da wir aber auf die Release v0.38.8 in main wechseln wollen, suchen wir im log nach der dazu gehörigen Release ID:

![Pasted image 20251116101615.png](images/Pasted%20image%2020251116101615.png)

Nun wechseln wir auf die ID 29013b6 (tag: v0.38.8) CHANGELOG.md v0.38.8 ready mit:

```
git reset --hard 29013b6
```

![Pasted image 20251116101803.png](images/Pasted%20image%2020251116101803.png)
Prüfen erneut über git log den HEAD status:

![Pasted image 20251116101852.png](images/Pasted%20image%2020251116101852.png)

Zuletzt sollte die Release v0.38.8 auch in der Gen24 WEBGUI unter config angezeigt werden:

![Pasted image 20251116102014.png](images/Pasted%20image%2020251116102014.png)
