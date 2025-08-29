# Bedienungsanleitung

## Setup
 [Anleitungen](https://github.com/Robust-Games/robust/wiki/Installations%E2%80%90-&-Setup%E2%80%90Anleitungen)

## Geplant für linux, windows, MacOs: 

1.) Umgesetzt im Branch *Windows-distribution*:

Öffne Ordner robust/bin/app.bat
Doppelklick auf Datei app.bat

2.) Umgesetzt im Branch *linux-distribution*
```bash
cd robust
./install.sh
```
Doppelklick auf die Anwendung im Robust Ordner


## Spiel starten
1. In IntelliJ folge dem Pfad:
```robust/robustClient/src/main/java/com/robustgames/robustclient/application/RobustApplication```

2. Klicke den grünen Run Button

# Hauptmenü

<img src="./docs/assets/men%C3%BC.png" alt="menü" width="97%"/>
<img src="./docs/assets/men%C3%BCstart.png" alt="menüstart" width="32%"/> <img src="./docs/assets/men%C3%BCoption.png" alt="menüoption" width="32%"/>  <img src="./docs/assets/menücredits.png" alt="Zweites Bild" width="32%"/> 

Start Game:
Gibt dir die Möglichkeit den Spielmodus zu wählen, folgende Optionen stehen hier zur Verfügung:
- Online: Multiplayer über den Server, Spiel an zwei Rechnern
- Hotseat: Mehrere Spieler spielen abwechselnd am gleichen Gerät
- Back: zurück zum Hauptmenü

---
# Map
![start.png](docs/assets/start.png)

---

# Rundenablauf
## **Phase 1:** 
### Zugplanung

Der Spieler verfügt über **5 Aktionspunkte (AP)** pro Zug, um seine Aktionen zu planen. Aktionen werden mit dem Klick auf den eignen Panzer verfügbar. Folgende Aktionen stehen zur Verfügung:

- **Move-Button**:  
  Kosten: 1 AP pro Feld  
  Betretbare Felder werden farblich hervorgehoben und die AP-Kosten die das Betreten dieses Feldes kostet angezeigt.
- **RotateLeft-PfeilButton**:  
  Kosten: 1 AP  
  Rotiert die Richtung in der der Panzer sich ausrichtet gegen den Uhrzeigersinn
- **RotateRight-Pfeilbutton**:  
  Kosten: 0 AP  
  Rotiert die Richtung in der der Panzer sich ausrichtet mit dem Uhrzeigersinn
- **Shoot-Button**:  
  Kosten: 3 AP  
  Mögliche Ziele werden farblich hervorgehoben. Der Schuss erfolgt auf das ausgewählte Feld.



### Zug beenden

Nachdem die gewünschten Aktionen geplant wurden, **muss** der Zug mit dem **"_End Turn_"-Button** abgeschlossen werden. Erst dann wird die Ausführung gestartet.


## **Phase 2:** 
### Ausführungsstart

Nachdem beide Spieler ihre Aktionen gewählt haben, werden die Spielzüge simultan ausgeführt.

### Ablauf der Aktions-Ausführung

Regeln:
* Nach einer Shoot Aktion keine Bewegung möglich
* Vor einer Shoot Aktion, Bewegung oder Rotation nur um zwei Felder möglich (2 AP move + 3 AP Shoot = 5 AP)

#### Alternative nicht implementiert

Werden die Aktionen gleichzeitig von beiden Spielern gewählt, erfolgt die Ausführung nach folgender Reihenfolge:

**Beispiel 1:**  
- Spieler 1: move  
- Spieler 2: shoot  

 Reihenfolge der Ausführung: 
Spieler 1 move > Spieler 2 shoot

**Beispiel 2:**  
- Spieler 1: shoot, move  
- Spieler 2: move, shoot  

Reihenfolge der Ausführung:  
Spieler 1 shoot > Spieler 1 und Spieler 2 move > Spieler 1 shoot

**Beispiel 3:**  
- Spieler 1: move, shoot  
- Spieler 2: shoot, move  

Reihenfolge der Ausführung:  
Spieler 1 move > Spieler 1 und Spieler 2 shoot > Spieler 1 move

---

# Spielende

Das Spiel endet, wenn entweder eine Stadt oder ein Panzer zerstört wird.

**Besondere Regel bei gleichzeitiger Zerstörung:**  
Falls im letzten Zug sowohl ein Panzer als auch eine Stadt oder zwei Städte und zwei Panzer zerstört werden, endet das Spiel unentschieden.
