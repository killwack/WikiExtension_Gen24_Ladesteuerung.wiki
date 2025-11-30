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
  - [Kurzbeschreibung aller "ini" Konfigurationsdateien](#kurzbeschreibung-aller-ini-konfigurationsdateien)
  - [Konfiguration der WEBGUI aus config_priv.ini](#konfiguration-der-webgui-aus-configprivini)
  - [Erweiterte Sicherung der GEN24 Installation per TimeShift Snapshots](#erweiterte-sicherung-der-gen24-installation-per-timeshift-snapshots)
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
    - INI-Dateien & config.ini bearbeiten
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

Nun das script mit ./install_gen24.sh starten und die Angaben im script folgen

![Bild](images/Pasted_image_20251030102123.png)

Alternativ: 
Folgender Aufruf benötigt keine Auführrechte  
```
source spo.sh
```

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

Einer der vielen Vorteile des GEN24 WebGUIs ist, das GEN24 Konfiguration direkt im WEBGUI erfolgen kann. Dieses schreibt die Konfigurationsparameter in die jeweilige Datei *.ini* wo aus Sicherheitsgründen zur Editierung ein Passwort benötigt wird.
## Kurzbeschreibung des Konfig-Konzeptes

Die jeweiligen *NAME.ini Dateien* beinhalten immer die Default Werte. Dessen Aufbau ändern sich sehr häufig im Laufe der GEN24 Weiterentwicklung.

Damit die lokale, individuelle Konfiguration jener verwendeter Funktionen leicht nachgezogen werden kann, und nicht im Zuge eines Updates überschrieben wird, wird die Konfiguration von jenen Dateien mit der Endung *NAME_priv.ini Datei* ausgelesen.

*Hinweis*: Eure gesamte "private" Konfiguration kann bequem über das Config Menü im GEN24 WebGUI erfolgen. Diese wird dann direkt in die jeweilige *NAME_priv.ini Datei* geschrieben.
*VORTEIL*: Bei einem Update der *NAME.ini* Dateien (z.B: dem Format; Hinweisen in der neue Konfig-Parameter im Zuge der GEN24 Weiterentwicklung) werden eure Konfigurationen nie überschrieben.

![Pasted image 20251130085145.png](images/Pasted%20image%2020251130085145.png)

Variablen, welche keiner Anpassung bedürfen, da z.B. die Funktion nicht verwendet wird, oder mit den Standardwerten betrieben werden kann, müssen nicht zwingend in die *NAME_priv.ini Datei* übernommen werden.

Alle Konfigurationsdateien welche zur Ladesteuerung für GEN24 dienen befinden sich immer im Unterverzeichnis /CONFIG von Gen24, die Einstellungen für die WebGUI im /html Verzeichnis.

![Bild](images/Pasted_image_20251030102214.png)
## Kurzbeschreibung aller "ini" Konfigurationsdateien

* *weather:* Konfiguration der Wetterdaten Abfrage & Quellen 
* *charge:* Konfiguration des Lade & Entladeverhaltens 
* *default:* Konfiguration der wichtigsten Umgebungsparameter zur WS Ansteuerung 
* *dynprice:* Konfiguration der dynamischen Strompreise & Anfrage Quellen 
* *winter:* spezielle, zeitabhängige Konfiguration (z.b: nur gültig in Wintermonaten)
* *html/config*: Konfiguration der WebGUI Parameter (u.a. Passwortschutz)

*Hinweis:* Auf die einzelnen Konfigurationsparameter wird hier derzeit nicht genauer eingegangen. Weitere Details sind im GEN24 Github (WIKI, Dokumentation) zu finden.
## Konfiguration der WEBGUI aus config_priv.ini

Nun sollten wir noch Anpassungen der WEBGUI Einstellungen vornehmen, welche die Anzeigeparameter & das Passwort zur Änderung aller "ini" Konfigurationsdateien über das WEBGUI, festlegen.

Die wichtigsten Parameter im config.ini, welches im Unterverzeichnis "html" liegt sind:

* *PV_Leistung_KWp* = 11.4 Bitte hier die korrekte PV Leistung eintragen. In meinem Fall 7.12  
* *Diagrammgrenze = 25000* Auf diesen Wert wird die Höhe des Diagramms beschränkt, falls höhere Werte vorhanden sind.
* *passwd_configedit* = "0815" Das "Default Passwort" sollte auf einen anderen PIN geändert werden

![Pasted image 20251130085918.png](images/Pasted%20image%2020251130085918.png)

So sind eurer spezifischen PVA Parameter nun in über das WebGUI im Menü Config einzutragen:
*Hinweis:* In diesem Beispiel ist die WEBGUI über IP: und Port 2424  http://10.10.10.6:2424 erreichbar.

Beispiel: PVA Leistung bei 7.2 KWp und Default Passwort bei "0815"

![Pasted image 20251130090040.png](images/Pasted%20image%2020251130090040.png)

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
