# Nutzen

Aufgrund von ständigem austausch von springboot, tests und neuen funktionalitäten wurde diese Praxis verworfen, build und CD.yml stehen dann aus

# GitHub Workflows Dokumentation

Dieses Repository enthält zwei GitHub Actions Workflows:

- `.github/workflows/debug-comment-check.yml`
- `.github/workflows/ci.yml`

---

##  Debug Comment Check

**Datei:** `.github/workflows/comment-check.yml`  
**Trigger:** Läuft bei jedem `pull_request` gegen den Branch `main`.

### Zweck
Dieser Workflow verhindert, dass versehentlich Debug-Kommentare ins Repository eingecheckt werden.

### Ablauf
1. **Repository Checkout**  
   Lädt den aktuellen Pull-Request-Stand herunter.

2. **Suche nach `// DEBUG` Kommentaren**  
   - Durchsucht den gesamten Code (außer `.github/workflows`) nach Zeilen mit `// DEBUG`.  
   - Falls Treffer gefunden werden, schlägt der Workflow fehl.

3. **Suche nach `/* DEBUG ... */` Block-Kommentaren**  
   - Durchsucht den Code nach Blockkommentaren, die mit `/* DEBUG` beginnen.  
   - Falls Treffer gefunden werden, schlägt der Workflow ebenfalls fehl.

Ergebnis: Nur Pull Requests ohne Debug-Kommentare können gemergt werden.

---

## CI Workflow (Client & Server)

**Datei:** `.github/workflows/ci.yml`  
**Trigger:** Läuft bei jedem `pull_request` gegen `main`, wenn Änderungen an folgenden Pfaden gemacht wurden:
- `robustClient/**`
- `robustServer/**`
- `.github/workflows/**`

### Zweck
Dieser Workflow sorgt dafür, dass **Client** und **Server** bei Änderungen automatisch gebaut, getestet und die Artefakte als Download bereitgestellt werden.

---

### Job 1: `build-client`

**Matrix-Build:**  
- Ubuntu  
- Windows  
- macOS  

**Schritte:**
1. Repository auschecken.  
2. JDK 21 (Temurin) installieren.  
3. `gradlew` ausführbar machen (Unix).  
4. Build & Tests ausführen.  
5. Client-Anwendung mit `jpackage` paketieren.  
6. Artefakte hochladen:
   - Client-**JAR** (`build/libs/*.jar`)  
   - App-Image als **ZIP** (`build/distributions/app-*.zip`)  
   - Plattform-spezifische Installer:  
     - Linux: `.deb`  
     - Windows: `.msi`  
     - macOS: `.pkg`

---

### Job 2: `build-server`

**Matrix-Build:**  
- Ubuntu  
- Windows  
- macOS  

**Schritte:**
1. Repository auschecken.  
2. JDK 21 (Temurin) installieren.  
3. `gradlew` ausführbar machen (Unix).  
4. Server bauen und testen.  
5. Artefakt hochladen:
   - Server-**JAR** (`build/libs/*.jar`)
