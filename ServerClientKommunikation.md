# Client-Server Kommunikation

Die Client-Server-Kommunikation basiert auf dem FXGL-Netzwerkmodul (`Client<Bundle>`, `Connection<Bundle>`) und der Nachrichten-Struktur **Bundle**.

---

## Ablauf

Die Kommunikation in deinem Projekt läuft über TCP-Sockets. 

**Sequenzdiagramm**

![sequenzdiagramm.png](docs/assets/sequenzdiagramm.png)


### 1. Spielstart & Verbindung

* Der Spieler wählt **Online** aus (`RobustApplication.selectedGamemode = ONLINE`).
* TPC-Client wird erstellt:
```java
Client<Bundle> client = getNetService().newTCPClient(ip, port);
```
* `initializeNetworkClient("localhost", 55555)` wird aufgerufen.

* Der TCP‑Client verbindet sich asynchron mit dem Server (connectAsync()).
* Beim Verbindungsaufbau wird ein Handshake durch ein **"hello"-Bundle** an den Server gesendet.

```java
Bundle hello = new Bundle("hello");
conn.send(hello);
```

---

### 2. Server weist Rolle zu

* Server antwortet mit `assign_id` und `GameStart`-Bundles.
* Client speichert `clientId` und `assignedPlayer` (z. B. "PLAYER1").
* Danach wird die Map geladen und der Online-UI-Flow gestartet (`initOnlineGameLogicAndUI`).

---

### 3. Aktionen (Client → Server)

Aktionen werden beim **Queueing** (Planung) gesendet, nicht bei der Ausführung. Sie sind serialisiert durch die Bundle.

* **MovementAction**:

  ```java
  Bundle moveBundle = BundleFactory.createMoveActionBundle(entity, gridTarget);
  moveBundle.put("clientId", clientId);
  conn.send(moveBundle);
  ```
* **RotateAction**:

  ```java
  Bundle rotateBundle = BundleFactory.createRotateActionBundle(entity, textureName);
  conn.send(rotateBundle);
  ```
* **ShootAction**:

  ```java
  Bundle shootBundle = BundleFactory.createShootActionBundle(entity, originalTarget);
  conn.send(shootBundle);
  ```

---

### 4. Aktionen (Server → Client)

Der Server sammelt die Aktionen aller Spieler und sendet sie zurück.

Beispiele für eingehende Nachrichten:

* **MoveAction**: Enthält `entityId`, Zielkoordinaten. → Client findet Tank und führt eine `MovementAction` aus.
* **RotateAction**: Enthält `entityId`, neue Richtung. → Client führt `RotateAction` aus.
* **ShootAction**: Enthält `shooterId`, `targetId`. → Client spielt `ShootAction` ab.

```java
case "MoveAction" -> {
    long entityId = responseBundle.get("entityId");
    double toX = responseBundle.get("toX");
    double toY = responseBundle.get("toY");
    // Finde Tank und füge MovementAction hinzu
}
```

---

### 5. Rundenende & Synchronisierung

* Wenn beide Spieler **End Turn** klicken, sendet der Server ein **"ExecuteTurn"-Bundle**.
* Alle pausierten Aktionen werden freigegeben und ausgeführt.
* Aktionspunkte (`APComponent`) werden zurückgesetzt.

```java
case "ExecuteTurn" -> {
    FXGL.getGameWorld().getEntitiesByType(TANK).forEach(tank -> {
        ActionComponent ac = tank.getComponent(ActionComponent.class);
        if (ac.isPaused()) ac.resume();
        tank.getComponent(APComponent.class).reset();
    });
}
```
