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
Danach werden die Code Ã„nderungen aus der Nachfolgerversion "0.38.8" gezogen, und Ã¼berschrieben.
# TEST TOC

# Inhaltsverzeichnis Gen24 Script Installation
***

 # Einleitung

Dieser Abschnitt befasst sich mit der Installation der Gen24 Umgebung in Linux Ã¼ber das von Wiggal erstellte install_gen24.sh Script.

Es soll u.a. auch Einsteigern die leichtere MÃ¶glichkeit geben, die Installation der von Wiggal entwickelten "GEN24 Ladesteuerung" einfacher zu meistern.

Wie eine Linux Umgebung vorbereitet wird, und was dazu nÃ¶tig ist kann in einem separaten Wiki Eintrag unter Schritt 1: [[Linux Mint OS Installation fÃ¼r Gen24 (Schritt 1)]] nachgelesen werden.
# Installation der Gen24 Ladesteuerung per GEN24 "Installation-Script"

In Github von Gen24 kÃ¶nnen wir das Installation-Script von Wiggal herunter laden. 
### Ãœber Curl Befehl:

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

Danach sollte es im home user Verzeichnis vom Admin User "pvadmin" unter "Downloads" verfÃ¼gbar sein.
## NÃ¶tige Individualisierung (Gen24 User; Passwort ...)

Wenn man den im Skript vordefinierten "gen24" USER, dessen Passwort Ã¤ndern mÃ¶chte, ist dies vor dem Script start noch Ã¼ber den nano editor anzupassen.

![Bild](images/Pasted_image_20251030102112.png)

Was macht das Installation Script "install_gen24.sh"

* prÃ¼ft die Linux Distro, und lÃ¤dt die fÃ¼r Gen24 nÃ¶tigen Pakete der Linux Distribution herunter
* prÃ¼ft die Umgebung, zur Installation nÃ¶tige Berechtigungen uvm.
* legt den GEN24 User samt dem GEN24 Homeverzeichnis an
* ladet und installiert den Gen24 Code aus github (derzeit immer das **Main Repository**)
* konfiguriert und aktiviert die crontab Einstellungen im GEN24 User, welche die einzelnen Gen24 Scripta zeitlich Ã¼ber contab gesteuert, zyklisch aufrufen.
#### Optional: Anpassung der GEN24 Installationsvariablen:

* **USERNAME="gen24"**  eigener User Name & Berechtigung fÃ¼r Gen24
* **PASSWORD="gen24"** User Passwort fÃ¼r "gen24", wobei fas default passwort unbedingt geÃ¤ndert werden sollte
* **HOMEDIR="/home/gen24"**  Gen24 User Homeverzeichnis
* **SHELL="/bin/bash"** Shell Type sollte nicht geÃ¤ndert werden
* **REPO_URL**="https://github.com/wiggal/GEN24_Ladesteuerung.git"  Repository sollte nicht geÃ¤ndert werden
* **REPO_DIR="/home/GEN24"** Installationsverzeichnis vom GEN24 Code (Default Pfad)

*HINWEIS:* Ich habe das DEFAULT Passwort fÃ¼r den User gen24 geÃ¤ndert, und alle sonstigen Einstellungen von Wiggal bei den obigen Default Werten belassen.

Nun die gewÃ¼nschten Parameter im Installation script anpassen und in Nano abspeichern **(STRG+X und danach die Ã„nderungen mit Ja beantworten**)

Danach die Berechtigung des install scripts abÃ¤ndern, um dass script startbar zu machen:

```chmod 755 ./install_gen24.sh```

Danach das script mit ./install_gen24.sh starten und die Angaben im script folgen

![Bild](images/Pasted_image_20251030102123.png)

Nun werden die entsprechenden Python / PHP Pakete aus Debian / Ubuntu (bei Linux Mint) oder alternativen Linux Derivaten heruntergeladen. 

Nachdem die Pakete installiert wurden wird das gewÃ¼nschte Home Verzeichnis abgefragt: 
Hier empfiehlt es sich den Standard Vorschlag zu belassen: (FÃ¼r /home/GEN24 **mit "n" beantworten**)
![Bild](images/Pasted_image_20251030102129.png)

Nun wird die IP Adresse wie das "customer" passwort des Fonius WS abgefragt. 
* Im meinem Beispiel wÃ¤re die Fronius IP Adresse: 10.10.10.230.
* Nun ebenfalls das "Customer" Passwort (nicht das Techniker! Passwort) eingeben

Nachdem die Angaben vervollstÃ¤ndigt wurden, kommt die letzte Abfrage zur Installation der Gen24 python scripte welche danach Ã¼ber die EintrÃ¤ge im contab time scheduler aufgerufen werden, und unter dem nun generierten Linux user "gen24" laufen.

![Bild](images/Pasted_image_20251030102135.png)

Der erfolgreiche Abschluss der Installation wird danach angezeigt.

![Bild](images/Pasted_image_20251030102139.png)

# Erster Zugriff auf die GEN24 Ladesteuerung WEBGUI:

Gehen wir direkt auf die IP Adresse des oben eingerichteten GEN24 Clients (bei mir http://10.10.10.6) sollte der Apache2 Server bereits erreichbar sein, und die Default Page anzeigen:

![Bild](images/Pasted_image_20251030102144.png)

 Erweitern wir die Adresse um den Port 2424, erscheint erstmals die GEN24 WEBGUI:

![Bild](images/Pasted_image_20251030102148.png)

Im MenÃ¼ Reiter "config" kÃ¶nnen wir auch gleich prÃ¼fen, welche Version installiert wurde. 
(aus dem "Main Repository")
## Nun prÃ¼fen wir die angelegten Cronjobs im user gen24

* Wechsel auf user gen24 mit ```su - gen24```
* Anzeige der vorinstallierten  jobs mit ```crontab -l```

![Bild](images/Pasted_image_20251030102201.png)

*Hinweis:* Falls Ã„nderungen erwÃ¼nscht sind, erfolgen diese Ã¼ber den Editor nano oder vi, und werden mit dem contab Befehl "-e" aufgerufen.

```crontab -e```  
# Anpassung der Web GUI & Gen24 Konfiguration

Einer der vielen Vorteile des GEN24 WebGUIs ist, das GEN24 Konfiguration direkt im WEBGUI erfolgen kann. Dieses schreibt die Konfigurationsparameter in die jeweilige Datei *.ini* wo aus SicherheitsgrÃ¼nden zur Editierung ein  Passwort benÃ¶tigt wird.
## Kurzbeschreibung des Konfig-Konzeptes

Die jeweiligen *NAME.ini Dateien* beinhalten immer die Default Werte. Dessen Aufbau Ã¤ndern sich sehr hÃ¤ufig im Laufe der GEN24 Weiterentwicklung.

Damit die lokale, individuelle Konfiguration leicht nachgezogen werden kann, und nicht im Zuge eines Updates Ã¼berschrieben wird , wird die Konfiguration in jenen Dateien mit der Endung *NAME_priv.ini Datei* geschrieben.

Alle Konfigurationsdateien liegen immer im Unterverzeichnis CONFIG von Gen24

![Bild](images/Pasted_image_20251030102214.png)
## Kurzbeschreibung der wichtigsten "INI" Dateien:

* ***weather:** Konfiguration der Wetterdaten Abfrage & Quellen 
* ***charge:** Konfiguration des Lade & Entladeverhaltens 
* ***default:** Konfiguration der wichtigsten Umgebungsparameter zur WS Ansteuerung 
* ***dynprice:** Konfiguration der dynamischen Strompreise & Anfrage Quellen 
* ***winter:** spezielle, zeitabhÃ¤ngige Konfiguration (z.b: nur gÃ¼ltig in Wintermonaten) 

Hinweis: Auf die einzelnen Konfigurationsparameter wird hier nicht genauer eingegangen. Weitere Details sind im GEN24 Github (WIKI, Dokumentation) zu finden.
## Konfiguration der WEBGUI Ã¼ber config.php

Nun sollten wir noch Anpassungen der WEBGUI vornehmen, welche die Anzeigeparameter & das Passwort zur Ã„nderung aller "INI" Konfig Dateien Ã¼ber das WEBGUI, festlegen.

Die wichtigsten Parameter im config.php, welches im Unterverzeichnis "html" liegt sind:

* $PV_Leistung_KWp = 11.4; Bitte hier die korrekte PV Leistung eintragen. In meinem Fall 7.12  
* $Faktor_PVLeistung_Prognose = 1.00;
* $Diagrammgrenze = 25000;
* $passwd_configedit = "0815" Das "Default Passwort" sollte auf einen anderen PIN geÃ¤ndert werden

![Bild](images/Pasted_image_20251030102225.png)

-------------------------

# Weitere TIPPS & TRICKS:

## Install Script & GITHUB Update Tipps:

### MAIN RELEASE (Update Ã¼ber Install_Script)

Sobald eine Ã„nderung im Main Repostory stattfindet (MAIN RELEASE), kann dies Ã¼ber den erneuten Aufruf des "install scripts" erfolgen. 
### Minor oder Beta RELEASE Update (Manuell, per git Befehle)

Sollte ein Update auf eine "Minor / Beta" Version nÃ¶tig sein, welche noch nicht im MAIN Repository liegt, kann das Update manuell erfolgen. 

**Hinweis:** Jedes Update von Minor bzw. Beta Releases kann **unbekannte Risiken und Fehler** hervorrufen. So wird empfohlen, IMMER vorher einem Update **ein aktuelles Backup** aller GEN24 Dateien zu ziehen
(besonders wichtig sind alle SQL Datenbank Dateien, da diese eure gesamte Historie & aktuellsten Prognose Werte beinhalten)

Ãœber User Gen24, in das Verzeichnis /home/GEN24 gehen
```cd /home/GEN24```

Die wichtigsten git Befehle sind dabei:

* ```git status``` Anzeige der aktuellen REPO Ã¼ber Befehl*
* ```git fetch```   zeigt alle verfÃ¼gbaren REPOs an*
* ```git checkout v0.38.8``` wechselt in diesem Beispiel auf die REPO Version v.0.38.8
* ```git checkout main``` wechselt auf die "MAIN" Repo von Gen24*
* ```git pull``` Zieht den "geÃ¤nderten Code" aus der zuvor "aus-gecheckten" REPO

Tipp: Dateien die zukÃ¼nftig nicht mehr Ã¼berschrieben werden sollen (z.B. weatherData.sqlite) kÃ¶nnten in die Datei .gitignore aufgenommen werden.
# BEISPIEL: Update von 0.38.7 auf 0.38.8

1) Wechsel in das Gen24 Verzeichnis.
2) PrÃ¼fen der aktuellen Version mit ```git status``` 

![Bild](images/Pasted_image_20251030102240.png)

3) "Aus-checken" in die gewÃ¼nschte Version 0.38.8 mit ```git checkout``` 

![Bild](images/Pasted_image_20251030102244.png)

4) Update des Codes mit ```git pull```

Danach werden die Code Ã„nderungen aus der Nachfolgerversion "0.38.8" gezogen, und Ã¼berschrieben.
