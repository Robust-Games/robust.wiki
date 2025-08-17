# Projektübersicht

## Projektbeschreibung
**ROBUST** ist ein rundenbasiertes Multiplayer-Strategiespiel.  
Jede:r Spieler:in steuert einen Panzer auf einer isometrischen Karte. Die verfügbaren Aktionen (move, rotate, shoot) werden zeitgleich von den Spielern gewählt und anschließend **synchron** ausgeführt. Dadurch entsteht ein strategisches, spannendes Spielerlebnis, das Planung und Vorahnung erfordert.

---

## Projektziele
- Entwicklung eines funktionierenden **Online-Multiplayer-Spiels**
- Anwendung von **Softwareentwicklungs-Methoden im Team**
- Umsetzung einer eigenen Benutzeroberfläche
- Implementierung einer robusten Architektur
- Erweiterbarkeit für zukünftige Features

---

## Gameplay
- Zwei Spieler treten mit je einem Panzer gegeneinander an
- Map besteht aus Spielfeldern entweder leer oder mit Bergen, Städten, Panzern
- Das Spielfeld ist zerstörbar und beeinflusst die Taktik
- Aktionen kosten AP
- Die Rundenlogik führt gewählten Aktionen **gleichzeitig** aus
- **Ziel:** Gegnerischen Panzer oder gegnerische Stadt zerstören

→ weiteres hier: [Benutzerdokumentation](./Benutzerdokumentation)

---

## Features
### Bereits umgesetzt
- Strategischer Zwei-Spieler-Modus (PvP)
- Isometrische Karte mit fester Spiellogik
- Sinnvolle, faire Rundenlogik
- Stabile Netzwerkkommunikation über zentralen Server
- Benutzerfreundliche grafische Oberfläche

### Geplante Erweiterungen
- Mehr Fahrzeuge und Karten
- Power-Ups und Schadensmodell
- Fog of War
- Verbesserte Animationen und UI-Design
- Lobby-System für Multiplayer-Spiele

---

## Grundlegende Technologien
- **Java** mit dem Game-Framework **FXGL**
- **Entity-Component-System (ECS)** zur sauberen Trennung von Daten & Logik
- **FXGL Netzwerk-API** für Client-Server-Kommunikation
- **Sprites & Animationen** erstellt mit *Aseprite* und *Tiled*

→ weiteres hier: [Entwicklerdokumentation](./Entwicklerdokumentation)

---

Für technische Details und weiterführende Informationen siehe die [Entwicklerdokumentation](./Entwicklerdokumentation).
