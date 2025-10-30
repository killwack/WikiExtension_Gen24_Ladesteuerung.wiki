<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. Dieser Bereich wird automatisch generiert und darf NICHT manuell veraendert werden. -->
## Inhaltsverzeichnis
- [TEST TOC](#test-toc)
- [TEST TOC](#test-toc)
- [Inhaltsverzeichnis Gen24 Script Installation](#inhaltsverzeichnis-gen24-script-installation)
- [Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script"](#installation-der-gen24-ladesteuerung-per-gen24-installation-script)
    - [ÃƒÅ“ber Curl Befehl:](#ber-curl-befehl)
    - [Oder manuell als Download:](#oder-manuell-als-download)
  - [NÃƒÂ¶tige Individualisierung (Gen24 User; Passwort ...)](#ntige-individualisierung-gen24-user-passwort)
      - [Optional: Anpassung der GEN24 Installationsvariablen:](#optional-anpassung-der-gen24-installationsvariablen)
- [Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:](#erster-zugriff-auf-die-gen24-ladesteuerung-webgui)
  - [Nun prÃƒÂ¼fen wir die angelegten Cronjobs im user gen24](#nun-prfen-wir-die-angelegten-cronjobs-im-user-gen24)
- [Anpassung der Web GUI & Gen24 Konfiguration](#anpassung-der-web-gui-gen24-konfiguration)
  - [Kurzbeschreibung des Konfig-Konzeptes](#kurzbeschreibung-des-konfig-konzeptes)
  - [Kurzbeschreibung der wichtigsten "INI" Dateien:](#kurzbeschreibung-der-wichtigsten-ini-dateien)
  - [Konfiguration der WEBGUI ÃƒÂ¼ber config.php](#konfiguration-der-webgui-ber-configphp)
- [Weitere TIPPS & TRICKS:](#weitere-tipps-tricks)
  - [Install Script & GITHUB Update Tipps:](#install-script-github-update-tipps)
    - [MAIN RELEASE (Update ÃƒÂ¼ber Install_Script)](#main-release-update-ber-installscript)
    - [Minor oder Beta RELEASE Update (Manuell, per git Befehle)](#minor-oder-beta-release-update-manuell-per-git-befehle)
- [BEISPIEL: Update von 0.38.7 auf 0.38.8](#beispiel-update-von-0387-auf-0388)
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->

# TEST TOC
Danach werden die Code Ãƒâ€žnderungen aus der Nachfolgerversion "0.38.8" gezogen, und ÃƒÂ¼berschrieben.
# TEST TOC

# Inhaltsverzeichnis Gen24 Script Installation
***

 # Einleitung

Dieser Abschnitt befasst sich mit der Installation der Gen24 Umgebung in Linux ÃƒÂ¼ber das von Wiggal erstellte install_gen24.sh Script.

Es soll u.a. auch Einsteigern die leichtere MÃƒÂ¶glichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" einfacher zu meistern.

Wie eine Linux Umgebung vorbereitet wird, und was dazu nÃƒÂ¶tig ist kann in einem separaten Wiki Eintrag unter Schritt 1: [[Linux Mint OS Installation fÃƒÂ¼r Gen24 (Schritt 1)]] nachgelesen werden.
# Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script"

In Github von Gen24 kÃƒÂ¶nnen wir das Installation-Script von Wiggal herunter laden. 
### ÃƒÅ“ber Curl Befehl:

Als User pvadmin aus dem Home Verzeichnis folgenden curl command absetzen:

```
curl https://raw.githubusercontent.com/wiggal/GEN24_Ladesteuerung/refs/heads/main/install_gen24.sh >install_gen24.sh
```

### Oder manuell als Download:

Dazu Firefox in Linux Mint aufrufen, und auf die Github Seite von Gen24 gehen:

https://github.com/wiggal/GEN24_Ladesteuerung

Danach laden wir uns das aktuellste install_gen24.sh script (Main Repository empfohlen) herunter, indem wir auf das install_gen24.sh file im Github Repository klicken, und es mit "download raw file" in Linux Mint herunter laden.

![Bild](images/Pasted_image_20251030102100.png)

![Bild](images/Pasted_image_20251030102105.png)

Danach sollte es im home user Verzeichnis vom Admin User "pvadmin" unter "Downloads" verfÃƒÂ¼gbar sein.
## NÃƒÂ¶tige Individualisierung (Gen24 User; Passwort ...)

Wenn man den im Skript vordefinierten "gen24" USER, dessen Passwort ÃƒÂ¤ndern mÃƒÂ¶chte, ist dies vor dem Script start noch ÃƒÂ¼ber den nano editor anzupassen.

![Bild](images/Pasted_image_20251030102112.png)

Was macht das Installation Script "install_gen24.sh"

* prÃƒÂ¼ft die Linux Distro, und lÃƒÂ¤dt die fÃƒÂ¼r Gen24 nÃƒÂ¶tigen Pakete der Linux Distribution herunter
* prÃƒÂ¼ft die Umgebung, zur Installation nÃƒÂ¶tige Berechtigungen uvm.
* legt den GEN24 User samt dem GEN24 Homeverzeichnis an
* ladet und installiert den Gen24 Code aus github (derzeit immer das **Main Repository**)
* konfiguriert und aktiviert die crontab Einstellungen im GEN24 User, welche die einzelnen Gen24 Scripta zeitlich ÃƒÂ¼ber contab gesteuert, zyklisch aufrufen.
#### Optional: Anpassung der GEN24 Installationsvariablen:

* **USERNAME="gen24"**  eigener User Name & Berechtigung fÃƒÂ¼r Gen24
* **PASSWORD="gen24"** User Passwort fÃƒÂ¼r "gen24", wobei fas default passwort unbedingt geÃƒÂ¤ndert werden sollte
* **HOMEDIR="/home/gen24"**  Gen24 User Homeverzeichnis
* **SHELL="/bin/bash"** Shell Type sollte nicht geÃƒÂ¤ndert werden
* **REPO_URL**="https://github.com/wiggal/GEN24_Ladesteuerung.git"  Repository sollte nicht geÃƒÂ¤ndert werden
* **REPO_DIR="/home/GEN24"** Installationsverzeichnis vom GEN24 Code (Default Pfad)

*HINWEIS:* Ich habe das DEFAULT Passwort fÃƒÂ¼r den User gen24 geÃƒÂ¤ndert, und alle sonstigen Einstellungen von Wiggal bei den obigen Default Werten belassen.

Nun die gewÃƒÂ¼nschten Parameter im Installation script anpassen und in Nano abspeichern **(STRG+X und danach die Ãƒâ€žnderungen mit Ja beantworten**)

Danach die Berechtigung des install scripts abÃƒÂ¤ndern, um dass script startbar zu machen:

```chmod 755 ./install_gen24.sh```

Danach das script mit ./install_gen24.sh starten und die Angaben im script folgen

![Bild](images/Pasted_image_20251030102123.png)

Nun werden die entsprechenden Python / PHP Pakete aus Debian / Ubuntu (bei Linux Mint) oder alternativen Linux Derivaten heruntergeladen. 

Nachdem die Pakete installiert wurden wird das gewÃƒÂ¼nschte Home Verzeichnis abgefragt: 
Hier empfiehlt es sich den Standard Vorschlag zu belassen: (FÃƒÂ¼r /home/GEN24 **mit "n" beantworten**)
![Bild](images/Pasted_image_20251030102129.png)

Nun wird die IP Adresse wie das "customer" passwort des Fonius WS abgefragt. 
* Im meinem Beispiel wÃƒÂ¤re die Fronius IP Adresse: 10.10.10.230.
* Nun ebenfalls das "Customer" Passwort (nicht das Techniker! Passwort) eingeben

Nachdem die Angaben vervollstÃƒÂ¤ndigt wurden, kommt die letzte Abfrage zur Installation der Gen24 python scripte welche danach ÃƒÂ¼ber die EintrÃƒÂ¤ge im contab time scheduler aufgerufen werden, und unter dem nun generierten Linux user "gen24" laufen.

![Bild](images/Pasted_image_20251030102135.png)

Der erfolgreiche Abschluss der Installation wird danach angezeigt.

![Bild](images/Pasted_image_20251030102139.png)

# Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:

Gehen wir direkt auf die IP Adresse des oben eingerichteten GEN24 Clients (bei mir http://10.10.10.6) sollte der Apache2 Server bereits erreichbar sein, und die Default Page anzeigen:

![Bild](images/Pasted_image_20251030102144.png)

 Erweitern wir die Adresse um den Port 2424, erscheint erstmals die GEN24 WEBGUI:

![Bild](images/Pasted_image_20251030102148.png)

Im MenÃƒÂ¼ Reiter "config" kÃƒÂ¶nnen wir auch gleich prÃƒÂ¼fen, welche Version installiert wurde. 
(aus dem "Main Repository")
## Nun prÃƒÂ¼fen wir die angelegten Cronjobs im user gen24

* Wechsel auf user gen24 mit ```su - gen24```
* Anzeige der vorinstallierten  jobs mit ```crontab -l```

![Bild](images/Pasted_image_20251030102201.png)

*Hinweis:* Falls Ãƒâ€žnderungen erwÃƒÂ¼nscht sind, erfolgen diese ÃƒÂ¼ber den Editor nano oder vi, und werden mit dem contab Befehl "-e" aufgerufen.

```crontab -e```  
# Anpassung der Web GUI & Gen24 Konfiguration

Einer der vielen Vorteile des GEN24 WebGUIs ist, das GEN24 Konfiguration direkt im WEBGUI erfolgen kann. Dieses schreibt die Konfigurationsparameter in die jeweilige Datei *.ini* wo aus SicherheitsgrÃƒÂ¼nden zur Editierung ein  Passwort benÃƒÂ¶tigt wird.
## Kurzbeschreibung des Konfig-Konzeptes

Die jeweiligen *NAME.ini Dateien* beinhalten immer die Default Werte. Dessen Aufbau ÃƒÂ¤ndern sich sehr hÃƒÂ¤ufig im Laufe der GEN24 Weiterentwicklung.

Damit die lokale, individuelle Konfiguration leicht nachgezogen werden kann, und nicht im Zuge eines Updates ÃƒÂ¼berschrieben wird , wird die Konfiguration in jenen Dateien mit der Endung *NAME_priv.ini Datei* geschrieben.

Alle Konfigurationsdateien liegen immer im Unterverzeichnis CONFIG von Gen24

![Bild](images/Pasted_image_20251030102214.png)
## Kurzbeschreibung der wichtigsten "INI" Dateien:

* ***weather:** Konfiguration der Wetterdaten Abfrage & Quellen 
* ***charge:** Konfiguration des Lade & Entladeverhaltens 
* ***default:** Konfiguration der wichtigsten Umgebungsparameter zur WS Ansteuerung 
* ***dynprice:** Konfiguration der dynamischen Strompreise & Anfrage Quellen 
* ***winter:** spezielle, zeitabhÃƒÂ¤ngige Konfiguration (z.b: nur gÃƒÂ¼ltig in Wintermonaten) 

Hinweis: Auf die einzelnen Konfigurationsparameter wird hier nicht genauer eingegangen. Weitere Details sind im GEN24 Github (WIKI, Dokumentation) zu finden.
## Konfiguration der WEBGUI ÃƒÂ¼ber config.php

Nun sollten wir noch Anpassungen der WEBGUI vornehmen, welche die Anzeigeparameter & das Passwort zur Ãƒâ€žnderung aller "INI" Konfig Dateien ÃƒÂ¼ber das WEBGUI, festlegen.

Die wichtigsten Parameter im config.php, welches im Unterverzeichnis "html" liegt sind:

* $PV_Leistung_KWp = 11.4; Bitte hier die korrekte PV Leistung eintragen. In meinem Fall 7.12  
* $Faktor_PVLeistung_Prognose = 1.00;
* $Diagrammgrenze = 25000;
* $passwd_configedit = "0815" Das "Default Passwort" sollte auf einen anderen PIN geÃƒÂ¤ndert werden

![Bild](images/Pasted_image_20251030102225.png)

-------------------------

# Weitere TIPPS & TRICKS:

## Install Script & GITHUB Update Tipps:

### MAIN RELEASE (Update ÃƒÂ¼ber Install_Script)

Sobald eine Ãƒâ€žnderung im Main Repostory stattfindet (MAIN RELEASE), kann dies ÃƒÂ¼ber den erneuten Aufruf des "install scripts" erfolgen. 
### Minor oder Beta RELEASE Update (Manuell, per git Befehle)

Sollte ein Update auf eine "Minor / Beta" Version nÃƒÂ¶tig sein, welche noch nicht im MAIN Repository liegt, kann das Update manuell erfolgen. 

**Hinweis:** Jedes Update von Minor bzw. Beta Releases kann **unbekannte Risiken und Fehler** hervorrufen. So wird empfohlen, IMMER vorher einem Update **ein aktuelles Backup** aller GEN24 Dateien zu ziehen
(besonders wichtig sind alle SQL Datenbank Dateien, da diese eure gesamte Historie & aktuellsten Prognose Werte beinhalten)

ÃƒÅ“ber User Gen24, in das Verzeichnis /home/GEN24 gehen
```cd /home/GEN24```

Die wichtigsten git Befehle sind dabei:

* ```git status``` Anzeige der aktuellen REPO ÃƒÂ¼ber Befehl*
* ```git fetch```   zeigt alle verfÃƒÂ¼gbaren REPOs an*
* ```git checkout v0.38.8``` wechselt in diesem Beispiel auf die REPO Version v.0.38.8
* ```git checkout main``` wechselt auf die "MAIN" Repo von Gen24*
* ```git pull``` Zieht den "geÃƒÂ¤nderten Code" aus der zuvor "aus-gecheckten" REPO

Tipp: Dateien die zukÃƒÂ¼nftig nicht mehr ÃƒÂ¼berschrieben werden sollen (z.B. weatherData.sqlite) kÃƒÂ¶nnten in die Datei .gitignore aufgenommen werden.
# BEISPIEL: Update von 0.38.7 auf 0.38.8

1) Wechsel in das Gen24 Verzeichnis.
2) PrÃƒÂ¼fen der aktuellen Version mit ```git status``` 

![Bild](images/Pasted_image_20251030102240.png)

3) "Aus-checken" in die gewÃƒÂ¼nschte Version 0.38.8 mit ```git checkout``` 

![Bild](images/Pasted_image_20251030102244.png)

4) Update des Codes mit ```git pull```

Danach werden die Code Ãƒâ€žnderungen aus der Nachfolgerversion "0.38.8" gezogen, und ÃƒÂ¼berschrieben.
