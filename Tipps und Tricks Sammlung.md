<!-- markdownlint-disable -->
<!-- TOC START -->
<!-- Hinweis: Die Links im Inhaltsverzeichnis funktionieren nur auf GitHub. -->
## Inhaltsverzeichnis
- [Einleitung](#einleitung)
- [Weitere TIPPS und TRICKS](#weitere-tipps-und-tricks)
  - [Anpassung von gen24 Crontab Einstellungen](#anpassung-von-gen24-crontab-einstellungen)
  - [Manueller Aufruf von gen24 scripts](#manueller-aufruf-von-gen24-scripts)
- [Einfacher Release Update per WebGUI](#einfacher-release-update-per-webgui)
  - [Update Beschreibung im WebGUI](#update-beschreibung-im-webgui)
  - [Das neue Update Log File](#das-neue-update-log-file)
- [Manueller Update oder Downgrade auf bestimmte Releases](#manueller-update-oder-downgrade-auf-bestimmte-releases)
  - [Weitere sehr interessante git Befehle - unsortiert](#weitere-sehr-interessante-git-befehle---unsortiert)
  - [Fall-Beispiel - Gezielter Umstieg auf eine bestimmte Release ID](#fall-beispiel---gezielter-umstieg-auf-eine-bestimmte-release-id)
<!-- TOC END -->
<!-- markdownlint-enable -->

<!-- AUTOGENERATE TOC: YES -->







# Einleitung

Hier habe ich einige Tipps und Tricks zusammengefasst, welche mit Unterstützung von Wiggal bei einigen Problemsuchen und Lösungen recht hilfreich sein könnten:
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

Für Testzwecke ist es nach Konfigurationsänderungen oft hilfreich, die GEN24 script manuell aufzurufen, um nicht auf die Zyklen der contrab Aufrufe warten zu müssen. 

Hier einfach als gen24 ins HOME-Verzeichnis wechseln und das gewünschte Script mit Python ausführen, dadurch werden die Ausgaben direkt im Terminal ausgegeben.

- python EnergyController.py
- python EnergyController.py logging

Hinweis:

- Ohne Parameter wird weder das Logging noch auf den Wechselrichter geschrieben.
- Mit dem Parameter "logging" wird nur das Logging in PV_Daten.sqlite geschrieben, an den Wechselrichter wird nicht geschrieben.
- Im "schreiben" Modus schreibt das Gen24 Script das Logging und sendet die Steuer-Commandos an den Wechselrichter
# Einfacher Release Update per WebGUI
## Update Beschreibung im WebGUI

Ab Version 0.4 wurde GEN24 um eine Update Methode ergänzt. Mit dem Vorteil, das im WebGUI unter Config:

* zur bestehenden Version, die neuere im Main Stream veröffentlichte Version angezeigt wird
* Der Update Prozess darin auch angestoßen werden kann
* Ein Hinweis erfolgt, sollte der Update Änderungen in den ini Files ergeben, welche manuell zu prüfen sind
* Die Ergebnismeldung des Updates als Bericht online angezeigt wird, und zusätzlich in ein neues Updates.log File im Homeverzeichnis von Gen24 geschrieben wird.

Das Update kann im Config Bereich vom WebGUI gestartet werden. 

In diesem Beispiel wird nun angezeigt, das ein Update von Version v.0.38.8 auf Version v0.40.2 möglich wäre:

![Pasted image 20251117082715.png](images/Pasted%20image%2020251117082715.png)

Mit drücken auf 
![Pasted image 20251117082833.png](images/Pasted%20image%2020251117082833.png)
wird der Update Prozess gestartet, wo folgender Hinweis im Falle einer ini Änderung angezeigt wird:

![Pasted image 20251117083105.png](images/Pasted%20image%2020251117083105.png)

In diesem Fallbeispiel gibt es im **default.ini** wie im **config.php** eine Anpassung, welche kontrolliert werden sollte. 

Ebenfalls wird das Ergebnis des Updates im Detail angezeigt:

![Pasted image 20251117083415.png](images/Pasted%20image%2020251117083415.png)

**Exit Code "0"** gibt uns auch den Hinweis, das der Update Prozess erfolgreich abgeschlossen werden konnte.

Nun können wir über ![Pasted image 20251117115143.png](images/Pasted%20image%2020251117115143.png)
aus dem Update Prozess aussteigen, und erneut in das Config Menü wechseln.

Dabei wird der aktuelle Release Stand ausgelesen, und wir sehen das wir nun nach dem Update auf v0.40.2 befinden, welche der aktuellste Stand ist (Hinweis "Aktuell" im Bild)

![Pasted image 20251117083703.png](images/Pasted%20image%2020251117083703.png)

## Das neue Update Log File

Mit dem neuen Feature des WebGUI Updates wurde auch ein neues Logfile eingeführt, wo die Update Historie auslesbar ist. Dies kann ebenfals wie das Crontab Log File, nun im WebGUI "Logs Menü" heruntergeladen und ausgelesen werden.

![Pasted image 20251117083939.png](images/Pasted%20image%2020251117083939.png)

Das neue Log file wird im Heimverzeichnis von GEN24 abgelegt:

![Pasted image 20251117084157.png](images/Pasted%20image%2020251117084157.png)
# Manueller Update oder Downgrade auf bestimmte Releases

Wenn ein Update oder Downgrade auf eine höhere oder niedrigere Version nötig ist, kann dies auch manuell über Git-Befehle durchgeführt werden. 

Bei Git werden die Dateien dabei nicht dauerhaft überschrieben – man wechselt lediglich in eine andere Version des Projekts (Version-Tag) und kannst jederzeit wieder zu einer früheren oder späteren Version zurückkehren. Genau das ist der Vorteil der Versionsverwaltung mit Git (z. B. über GitHub)

**Hinweis:** Jedes Update von Minor bzw. Beta Releases kann dennoch **unbekannte Risiken und Fehler** hervorrufen. So wird empfohlen, IMMER vor einem Update **ein aktuelles Backup** aller GEN24 Dateien zu ziehen.
(besonders wichtig sind alle SQL Datenbank Dateien, da diese eure gesamte Historie & aktuellsten Prognose Werte beinhalten)

Mit dem git status befehl werden auch jene Dateien aufgelistet, welche nicht über Github verwaltet (getracket) werden:

Das sind im typischen Fall alle 

* alle privaten priv.ini Konfigurationsdateien
* alle .sqlite datenbank dateien
* alle automatisch beim Konfig-Update über WebGUI generierten Backup Dateien .sic

![Pasted image 20251119075558.png](images/Pasted%20image%2020251119075558.png)

Über User Gen24, in das Verzeichnis /home/GEN24 gehen
```bash
cd /home/GEN24
```

**Hinweis:**

Ein **Branch** (Entwicklungszweig) ist eine eigene Arbeitslinie im Projekt, in der man Änderungen ausprobieren kann, ohne den Hauptstand zu verändern. Der **main-Branch** (Hauptzweig) ist dieser Hauptstand. Wenn ein Branch **gemergt** wird (d. h. seine Änderungen werden in den main-Branch übernommen), verschwindet er online. Auf dem lokalen Computer bleibt er aber bestehen, bis er vom Entwickler selbst löscht wird.

Ein **Commit** ist ein gespeicherter Projetzustand („Zwischenschritt“) deines Projekts – also eine Version, in der die Änderungen festgehalten werden.

Ein Tag (Release-Tag, z. B. v0.38.8) ist eine markierte Version

Die wichtigsten git Befehle sind dabei:

* `git status` zeigt den aktuellen **Branch** und den Status deiner Änderungen an.
* `git branch -a` zeigt alle verfügbaren lokalen und entfernten Branches an.

* `git fetch` lädt neue Informationen über alle **verfügbaren Branches** vom Server.
    
- `git checkout v0.38.8` wechselt in den Commit, auf den der **Version-Tag v0.38.8** zeigt.
    
- `git checkout main` wechselt zurück in den **Haupt-Branch** (_main_).
    
- `git pull` lädt den **aktuellen Stand des Codes** aus dem zuvor ausgewählten Branch und aktualisiert deine lokale Kopie.

- `git log --oneline --decorate --graph -10` zeigt die **letzten 10 Commits** kompakt mit Markierungen und grafischem Verlauf an.
    
- `git reset --hard 29013b6` setzt dein Projekt **hart** auf den Commit _29013b6_ zurück – alle lokalen Änderungen gehen dabei verloren.

Tipp: Dateien die zukünftig nicht mehr überschrieben werden sollen (z.B. weatherData.sqlite) könnten in die Datei .gitignore aufgenommen werden.
## Weitere sehr interessante git Befehle - unsortiert

```
git log --oneline -50 # Die letzten 50 Einträge der Entwickler Historie anzeigen lassen
git reset --hard 29013b6 # zurücksetzen auf eine bestimmte Release ID
```
## Fall-Beispiel - Gezielter Umstieg auf eine bestimmte Release ID

8,In diesem Beispiel befindet man befindet sich nicht im main-Branch, sondern auf dem Commit des **Version-Tags v0.38.8** was mit dem befehl git branch und git status angezeigt werden kann. 

Ein Rückstieg kann im Fehlerfall nützlich sein, oder wenn man gezielt auf eine vorherige Version zurück steigen will: 

**Beachte**: Alle vorhandenen Code Dateien im Branch werden auf die jeweilige Datei-Version gehoben, und überschrieben.
**Hinweis:** Es ist ratsam, vor dem Update eine Sicherung über Timeshift, oder manuell vom gesamten /home/GEN24 Verzeichnis zu machen, um bei Problemen Datenverluste vermeiden zu können.

Einzelschritte:

* Wir wollen in den main-Branch wechseln und ihn auf den Commit des **Version-Tags v0.38.8** zurücksetzen
* Wir prüfen im Main Branch, auf welchem pfad wir uns grade befinden
* Führen einen git Abgleich auf die Version 0.38.8 in main durch.
* Prüfen den Status über git

Mit git status prüfen wir nun, wo wir uns gerade befinden

![Pasted image 20251116094011.png](images/Pasted%20image%2020251116094011.png)

Der * zeigt den aktuellen branch an, wo man sich derzeit befindet:

![Pasted image 20251116094137.png](images/Pasted%20image%2020251116094137.png)

Um nun nach main zu wechseln, und darin auf eine vorherige Branch wechseln zu können, muss auf die entsprechende TAG ID zurücksetzen werden.

Wir wechseln nun in das main Branch mit:

![Pasted image 20251116094643.png](images/Pasted%20image%2020251116094643.png)

Sehen anhand der Ausgabe, das wir im main nicht am Letztstand der verfügbaren Branches sind. Können dies nochmals verifizieren, indem wir die Entwickler Historie anzeigen lassen: (-10 limitiert auf 10 vorherige releas auflistungen)

```
git log --oneline --decorate --graph -10
```

**Hinweis:**  Mit obigem Befehl starten wir einen eigenen Anzeige Modus, wo die Historie mit Pfeil auf und Ab bequemer angezeigt werden kann. Der Anzeige Modus kann mit der **Taste "q"** beendet werden.
Wir suchen nun nach der HEAD Info: In meinem Fall sieht man, das wir uns im main auf dem Tag 0.38.6 (c03a2ed) befinden:

![Pasted image 20251116100304.png](images/Pasted%20image%2020251116100304.png)

Wir wollen nun auf 0.38.8 wechseln. Dazu müssen wir uns den aktuellen Entwickler-Stand vom git Server holen, und danach von dieser Version wieder auf 0.38.8 zurück steigen (down-graden)

So holen wir den neuesten Stand des **Remote-main-Branches** am Git Server
**(Hinweis - die "lokale" Arbeitskopie wird auf den aktuellsten Commit Stand zurückgesetzt)**
```
git pull
```

Prüfen die Versionshistorie erneut, limitiert auf die letzten 50 Commit Anzeigen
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

Zuletzt sollte die aktuelle Version v0.38.8 auch in der Gen24 WEBGUI unter config angezeigt werden:

![Pasted image 20251116102014.png](images/Pasted%20image%2020251116102014.png)
