# Verwendete Tools & Technologien
* Overleaf / LaTeX – Protokolle und Dokumentation
* draw.io – Diagrammerstellung
* Tiled – Tilemap-Editor
* Aseprite – Erstellung von Animationen und Pixel-Art
* GitLab – Projektmanagement, Versionskontrolle
* CD/CI – Continuous Deployment & Integration

Development Stack (Java-basiert)
* Java Version 21 – Hauptprogrammiersprache
* IntelliJ IDEA – Entwicklungsumgebung
* JavaFX – GUI-Framework
* FXGL – Game-Engine auf JavaFX-Basis
* JUnit – Testing-Framework
* FXGL-Bundle – Server- und API-Management

---

# Projektstruktur

* robustClient > FXGL-Spiel
* robustServer > FXGL-Network

→ weiteres hier: [Projektstruktur](https://github.com/Robust-Games/robust/wiki/Projektstruktur)

---

#  Entity-Component-Modell

* Entity = ID
* Component = reine Daten
* System = verarbeitet Entities mit bestimmten Komponenten
* Trennung von Logik & Daten → testbar & modular

→ weiteres hier: [EntitätComponentenModell.md](Entit%C3%A4tComponentenModell.md)

---

# Client-Server Kommunikation
* **Client → Server**: Aktionen in geplanter Form (Bundles).
* **Server → Client**: Validierte Aktionen + Spielstart/ID/TurnSync.
* **Synchronisierung**: Erst bei `ExecuteTurn` werden Aktionen tatsächlich ausgeführt.

→ weiteres hier: [ServerClientKommunikation.md](ServerClientKommunikation.md)


## Threading‑Modell 

Die FXGL‑Netzwerkebene verarbeitet die TCP‑I/O außerhalb des JavaFX‑Threads. Der Verbindungsaufbau erfolgt mit client.connectAsync(), damit der UI/Game‑Loop nicht blockiert.
Message Handling auf JavaFX‑Thread: Ihr registriert die Handler via
```java
conn.addMessageHandlerFX((c, responseBundle) -> { /* ... */ });

```
Das `...HandlerFX` garantiert, dass der Callback auf dem JavaFX Application Thread läuft. Dadurch sind Aufrufe wie getGameWorld().spawn(...), ActionComponent.addAction(...), UI‑Änderungen usw. thread‑safe zum FXGL/JavaFX‑State.

Application auf JavaFX-Thread: Rendering, Entity‑Lifecycle und UI laufen auf dem JavaFX‑Thread. Änderungen an Entities/Scene/Views daher immer dort ausführen.

UI‑Änderungen per Platform.runLater:
```java
Platform.runLater(() -> FXGL.<RobustApplication>getAppCast()
.getEndTurnView().disableProperty().setValue(false));
```

### Best Practices

* Nicht blockieren: Netzwerk immer asynchron starten (connectAsync()), keine langen Operationen im Handler ausführen.
* Nur UI/World vom JavaFX‑Thread aus ändern: addMessageHandlerFX 
* Determinismus im Multiplayer: Eingehende Bundles erzeugen gequeue‑te, pausierte Actions (isLocal=false). Die tatsächliche Ausführung passiert synchron nach ExecuteTurn. Damit werden Race Conditions zwischen zwei Clients vermieden. 



# Assets

Technologien gewählt, da Open Source und Isometrie möglich.

## Asperite für Objekte
Animationen mit **Aseprite** bearbeiten: [https://www.aseprite.org/](https://www.aseprite.org/)
![obejct.png](docs/assets/obejct.png)
Asset ablegen unter: 
ab jetzt kann es für neue Entitäten verwedent werden


## Tiled für die Map
Tilemaps mit **Tiled** erstellen: [https://www.mapeditor.org/](https://www.mapeditor.org/)
![tiled.png](docs/assets/tiled.png)
map ablegen unter:
Hier Code anpassen

