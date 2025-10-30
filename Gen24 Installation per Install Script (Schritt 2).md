<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. Dieser Bereich wird automatisch generiert und darf NICHT manuell veraendert werden. -->
## Inhaltsverzeichnis
- [TEST TOC](#test-toc)
- [TEST TOC](#test-toc)
- [Inhaltsverzeichnis Gen24 Script Installation](#inhaltsverzeichnis-gen24-script-installation)
- [Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script"](#installation-der-gen24-ladesteuerung-per-gen24-installation-script)
    - [ÃƒÆ’Ã†â€™Ãƒâ€¦Ã¢â‚¬Å“ber Curl Befehl:](#ber-curl-befehl)
    - [Oder manuell als Download:](#oder-manuell-als-download)
  - [NÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Individualisierung (Gen24 User; Passwort ...)](#ntige-individualisierung-gen24-user-passwort)
      - [Optional: Anpassung der GEN24 Installationsvariablen:](#optional-anpassung-der-gen24-installationsvariablen)
- [Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:](#erster-zugriff-auf-die-gen24-ladesteuerung-webgui)
  - [Nun prÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼fen wir die angelegten Cronjobs im user gen24](#nun-prfen-wir-die-angelegten-cronjobs-im-user-gen24)
- [Anpassung der Web GUI & Gen24 Konfiguration](#anpassung-der-web-gui-gen24-konfiguration)
  - [Kurzbeschreibung des Konfig-Konzeptes](#kurzbeschreibung-des-konfig-konzeptes)
  - [Kurzbeschreibung der wichtigsten "INI" Dateien:](#kurzbeschreibung-der-wichtigsten-ini-dateien)
  - [Konfiguration der WEBGUI ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber config.php](#konfiguration-der-webgui-ber-configphp)
- [Weitere TIPPS & TRICKS:](#weitere-tipps-tricks)
  - [Install Script & GITHUB Update Tipps:](#install-script-github-update-tipps)
    - [MAIN RELEASE (Update ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber Install_Script)](#main-release-update-ber-installscript)
    - [Minor oder Beta RELEASE Update (Manuell, per git Befehle)](#minor-oder-beta-release-update-manuell-per-git-befehle)
- [BEISPIEL: Update von 0.38.7 auf 0.38.8](#beispiel-update-von-0387-auf-0388)
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->



# TEST TOC
Danach werden die Code ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderungen aus der Nachfolgerversion "0.38.8" gezogen, und ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼berschrieben.
# TEST TOC

# Inhaltsverzeichnis Gen24 Script Installation
***

 # Einleitung

Dieser Abschnitt befasst sich mit der Installation der Gen24 Umgebung in Linux ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber das von Wiggal erstellte install_gen24.sh Script.

Es soll u.a. auch Einsteigern die leichtere MÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶glichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" einfacher zu meistern.

Wie eine Linux Umgebung vorbereitet wird, und was dazu nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tig ist kann in einem separaten Wiki Eintrag unter Schritt 1: [[Linux Mint OS Installation fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Gen24 (Schritt 1)]] nachgelesen werden.
# Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script"

In Github von Gen24 kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen wir das Installation-Script von Wiggal herunter laden. 
### ÃƒÆ’Ã†â€™Ãƒâ€¦Ã¢â‚¬Å“ber Curl Befehl:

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

Danach sollte es im home user Verzeichnis vom Admin User "pvadmin" unter "Downloads" verfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gbar sein.
## NÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Individualisierung (Gen24 User; Passwort ...)

Wenn man den im Skript vordefinierten "gen24" USER, dessen Passwort ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndern mÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶chte, ist dies vor dem Script start noch ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber den nano editor anzupassen.

![Bild](images/Pasted_image_20251030102112.png)

Was macht das Installation Script "install_gen24.sh"

* prÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ft die Linux Distro, und lÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤dt die fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Gen24 nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tigen Pakete der Linux Distribution herunter
* prÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ft die Umgebung, zur Installation nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tige Berechtigungen uvm.
* legt den GEN24 User samt dem GEN24 Homeverzeichnis an
* ladet und installiert den Gen24 Code aus github (derzeit immer das **Main Repository**)
* konfiguriert und aktiviert die crontab Einstellungen im GEN24 User, welche die einzelnen Gen24 Scripta zeitlich ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber contab gesteuert, zyklisch aufrufen.
#### Optional: Anpassung der GEN24 Installationsvariablen:

* **USERNAME="gen24"**  eigener User Name & Berechtigung fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r Gen24
* **PASSWORD="gen24"** User Passwort fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r "gen24", wobei fas default passwort unbedingt geÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndert werden sollte
* **HOMEDIR="/home/gen24"**  Gen24 User Homeverzeichnis
* **SHELL="/bin/bash"** Shell Type sollte nicht geÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndert werden
* **REPO_URL**="https://github.com/wiggal/GEN24_Ladesteuerung.git"  Repository sollte nicht geÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndert werden
* **REPO_DIR="/home/GEN24"** Installationsverzeichnis vom GEN24 Code (Default Pfad)

*HINWEIS:* Ich habe das DEFAULT Passwort fÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r den User gen24 geÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndert, und alle sonstigen Einstellungen von Wiggal bei den obigen Default Werten belassen.

Nun die gewÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschten Parameter im Installation script anpassen und in Nano abspeichern **(STRG+X und danach die ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderungen mit Ja beantworten**)

Danach die Berechtigung des install scripts abÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndern, um dass script startbar zu machen:

```chmod 755 ./install_gen24.sh```

Danach das script mit ./install_gen24.sh starten und die Angaben im script folgen

![Bild](images/Pasted_image_20251030102123.png)

Nun werden die entsprechenden Python / PHP Pakete aus Debian / Ubuntu (bei Linux Mint) oder alternativen Linux Derivaten heruntergeladen. 

Nachdem die Pakete installiert wurden wird das gewÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschte Home Verzeichnis abgefragt: 
Hier empfiehlt es sich den Standard Vorschlag zu belassen: (FÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼r /home/GEN24 **mit "n" beantworten**)
![Bild](images/Pasted_image_20251030102129.png)

Nun wird die IP Adresse wie das "customer" passwort des Fonius WS abgefragt. 
* Im meinem Beispiel wÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤re die Fronius IP Adresse: 10.10.10.230.
* Nun ebenfalls das "Customer" Passwort (nicht das Techniker! Passwort) eingeben

Nachdem die Angaben vervollstÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndigt wurden, kommt die letzte Abfrage zur Installation der Gen24 python scripte welche danach ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber die EintrÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ge im contab time scheduler aufgerufen werden, und unter dem nun generierten Linux user "gen24" laufen.

![Bild](images/Pasted_image_20251030102135.png)

Der erfolgreiche Abschluss der Installation wird danach angezeigt.

![Bild](images/Pasted_image_20251030102139.png)

# Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:

Gehen wir direkt auf die IP Adresse des oben eingerichteten GEN24 Clients (bei mir http://10.10.10.6) sollte der Apache2 Server bereits erreichbar sein, und die Default Page anzeigen:

![Bild](images/Pasted_image_20251030102144.png)

 Erweitern wir die Adresse um den Port 2424, erscheint erstmals die GEN24 WEBGUI:

![Bild](images/Pasted_image_20251030102148.png)

Im MenÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ Reiter "config" kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnen wir auch gleich prÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼fen, welche Version installiert wurde. 
(aus dem "Main Repository")
## Nun prÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼fen wir die angelegten Cronjobs im user gen24

* Wechsel auf user gen24 mit ```su - gen24```
* Anzeige der vorinstallierten  jobs mit ```crontab -l```

![Bild](images/Pasted_image_20251030102201.png)

*Hinweis:* Falls ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderungen erwÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nscht sind, erfolgen diese ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber den Editor nano oder vi, und werden mit dem contab Befehl "-e" aufgerufen.

```crontab -e```  
# Anpassung der Web GUI & Gen24 Konfiguration

Einer der vielen Vorteile des GEN24 WebGUIs ist, das GEN24 Konfiguration direkt im WEBGUI erfolgen kann. Dieses schreibt die Konfigurationsparameter in die jeweilige Datei *.ini* wo aus SicherheitsgrÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nden zur Editierung ein  Passwort benÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tigt wird.
## Kurzbeschreibung des Konfig-Konzeptes

Die jeweiligen *NAME.ini Dateien* beinhalten immer die Default Werte. Dessen Aufbau ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndern sich sehr hÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ufig im Laufe der GEN24 Weiterentwicklung.

Damit die lokale, individuelle Konfiguration leicht nachgezogen werden kann, und nicht im Zuge eines Updates ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼berschrieben wird , wird die Konfiguration in jenen Dateien mit der Endung *NAME_priv.ini Datei* geschrieben.

Alle Konfigurationsdateien liegen immer im Unterverzeichnis CONFIG von Gen24

![Bild](images/Pasted_image_20251030102214.png)
## Kurzbeschreibung der wichtigsten "INI" Dateien:

* ***weather:** Konfiguration der Wetterdaten Abfrage & Quellen 
* ***charge:** Konfiguration des Lade & Entladeverhaltens 
* ***default:** Konfiguration der wichtigsten Umgebungsparameter zur WS Ansteuerung 
* ***dynprice:** Konfiguration der dynamischen Strompreise & Anfrage Quellen 
* ***winter:** spezielle, zeitabhÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ngige Konfiguration (z.b: nur gÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ltig in Wintermonaten) 

Hinweis: Auf die einzelnen Konfigurationsparameter wird hier nicht genauer eingegangen. Weitere Details sind im GEN24 Github (WIKI, Dokumentation) zu finden.
## Konfiguration der WEBGUI ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber config.php

Nun sollten wir noch Anpassungen der WEBGUI vornehmen, welche die Anzeigeparameter & das Passwort zur ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderung aller "INI" Konfig Dateien ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber das WEBGUI, festlegen.

Die wichtigsten Parameter im config.php, welches im Unterverzeichnis "html" liegt sind:

* $PV_Leistung_KWp = 11.4; Bitte hier die korrekte PV Leistung eintragen. In meinem Fall 7.12  
* $Faktor_PVLeistung_Prognose = 1.00;
* $Diagrammgrenze = 25000;
* $passwd_configedit = "0815" Das "Default Passwort" sollte auf einen anderen PIN geÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤ndert werden

![Bild](images/Pasted_image_20251030102225.png)

-------------------------

# Weitere TIPPS & TRICKS:

## Install Script & GITHUB Update Tipps:

### MAIN RELEASE (Update ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber Install_Script)

Sobald eine ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderung im Main Repostory stattfindet (MAIN RELEASE), kann dies ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber den erneuten Aufruf des "install scripts" erfolgen. 
### Minor oder Beta RELEASE Update (Manuell, per git Befehle)

Sollte ein Update auf eine "Minor / Beta" Version nÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶tig sein, welche noch nicht im MAIN Repository liegt, kann das Update manuell erfolgen. 

**Hinweis:** Jedes Update von Minor bzw. Beta Releases kann **unbekannte Risiken und Fehler** hervorrufen. So wird empfohlen, IMMER vorher einem Update **ein aktuelles Backup** aller GEN24 Dateien zu ziehen
(besonders wichtig sind alle SQL Datenbank Dateien, da diese eure gesamte Historie & aktuellsten Prognose Werte beinhalten)

ÃƒÆ’Ã†â€™Ãƒâ€¦Ã¢â‚¬Å“ber User Gen24, in das Verzeichnis /home/GEN24 gehen
```cd /home/GEN24```

Die wichtigsten git Befehle sind dabei:

* ```git status``` Anzeige der aktuellen REPO ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼ber Befehl*
* ```git fetch```   zeigt alle verfÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼gbaren REPOs an*
* ```git checkout v0.38.8``` wechselt in diesem Beispiel auf die REPO Version v.0.38.8
* ```git checkout main``` wechselt auf die "MAIN" Repo von Gen24*
* ```git pull``` Zieht den "geÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¤nderten Code" aus der zuvor "aus-gecheckten" REPO

Tipp: Dateien die zukÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nftig nicht mehr ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼berschrieben werden sollen (z.B. weatherData.sqlite) kÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¶nnten in die Datei .gitignore aufgenommen werden.
# BEISPIEL: Update von 0.38.7 auf 0.38.8

1) Wechsel in das Gen24 Verzeichnis.
2) PrÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼fen der aktuellen Version mit ```git status``` 

![Bild](images/Pasted_image_20251030102240.png)

3) "Aus-checken" in die gewÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼nschte Version 0.38.8 mit ```git checkout``` 

![Bild](images/Pasted_image_20251030102244.png)

4) Update des Codes mit ```git pull```

Danach werden die Code ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¾nderungen aus der Nachfolgerversion "0.38.8" gezogen, und ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¼berschrieben.
