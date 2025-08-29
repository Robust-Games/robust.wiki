# Nutzen

Aufgrund von ständigem austausch von springboot, tests und neuen funktionalitäten wurde diese Praxis verworfen, verbeleibt da update geplant

## 1) Build (`Build.yml`)

**Zweck:** Schneller Build des **robustServer** (ohne Tests) zur Verifikation der Build-Pipeline und zum Bereitstellen eines JAR-Artefakts.

**Trigger:**
- `push` und `pull_request` auf `main` oder `tests`
- Nur wenn sich etwas unter `robustServer/**` oder `.github/workflows/**` ändert

**Läuft auf:** `ubuntu-latest`

**Wesentliche Schritte:**
- Checkout & JDK 21 (Temurin)
- `chmod +x robustServer/gradlew`
- **Build ohne Tests:** `./gradlew build -x test` (`working-directory: robustServer`)
- **Artefakt-Upload:** `robustServer/build/libs/*.jar`
- Diagnose:
  - `java -version`
  - Spring Boot Dependency Insight: `./gradlew dependencyInsight --dependency spring-boot-starter`
  - Abhängigkeiten prüfen: `./gradlew dependencyUpdates`

**Ergebnis:**
- Artefaktpaket `build-artifacts` (Server-JARs) im Actions-Run zum Download

---

## 2) Continuous Delivery (`Continuous Delivery.yml`)

**Zweck:** **Automatische Releases** für **Server** und **Client** bei jedem Push auf `main`.

**Trigger:**
- `push` auf `main`

**Jobs:**
### a) `build-and-release-robustServer`
- Checkout & JDK 21
- `chmod +x robustServer/gradlew`
- **Build:** `./gradlew build`
- Commit-Message einlesen (für Release-Body)
- **GitHub Release erstellen**:
  - **Tag:** `robustServer-${{ github.sha }}`
  - **Name:** `robustServer Release ${{ github.sha }}`
  - **Body:** letzte Commit-Message
- **JAR hochladen:** `robustServer/build/libs/*.jar`

### b) `build-and-release-robustClient`
- Analog zum Server:
  - **Tag:** `robustClient-${{ github.sha }}`
  - **Name:** `robustClient Release ${{ github.sha }}`
  - **Body:** letzte Commit-Message
  - **JAR hochladen:** `robustClient/build/libs/*.jar`

**Ergebnis:**
- Zwei Releases pro Commit auf `main`: eines für **Server**, eines für **Client**, jeweils mit JAR-Assets.

---

## 3) Continuous Integration (`Continuous Integration.yml`)

**Zweck:** **Tests & Coverage** für **Client** und **Server** bei Änderungen oder PRs.

**Trigger:**
- `push` und `pull_request` auf `main` oder `tests`
- Nur wenn sich etwas unter `robustClient/**`, `robustServer/**` oder `.github/workflows/**` ändert

**Jobs:**
### a) `test-robustClient`
- Checkout & JDK 21
- `chmod +x robustClient/gradlew`
- **Tests:** `./gradlew test`
- **Coverage-Report:** `./gradlew jacocoTestReport`
- **Upload Coverage (Artefakt):** `robustClient/build/reports/jacoco/test/html`

### b) `test-robustServer`
- Checkout & JDK 21
- `chmod +x robustServer/gradlew`
- **Tests:** `./gradlew test`
- **Coverage-Report:** `./gradlew jacocoTestReport`
- **Upload Coverage (Artefakt):** `robustServer/build/reports/jacoco/test/html`

**Ergebnis:**
- Testläufe für beide Module
- Downloadbare **HTML-Coverage-Reports** als Actions-Artefakte

---

## 4) Debug Comment Check (`Debug Comment Check.yml`)

**Zweck:** Verhindert, dass **Debug-Kommentare** ins Repo gelangen.

**Trigger:**
- `push` und `pull_request` auf `main` oder `tests`

**Job:** `check-debug-comments`
- Sucht rekursiv (außer `.github/workflows`) nach:
  - **Inline:** `// DEBUG`
  - **Block:** `/* DEBUG`
- **Bei Fund:** Fehlerausgabe + **Exit 1** (Workflow schlägt fehl)
- **Bei Nicht-Fund:** Positive Meldung

**Ergebnis:**
- PRs/Commits werden blockiert, solange Debug-Kommentare vorhanden sind

---

## 5) Zusammenspiel der Workflows

- **Build**: schneller „Smoke Build“ des Servers ohne Tests – gut für frühes Feedback und Artefakte in PRs.
- **Continuous Integration**: führt **Tests + Coverage** für **beide** Module aus – gatekeeper für Qualität.
- **Debug Comment Check**: läuft zusätzlich und verhindert versehentliche Debug-Reste.
- **Continuous Delivery**: erzeugt **Produkt-Releases** (Server & Client) **nur** auf `main` und lädt JARs hoch.

**Empfohlener Flow:**
1. Feature/Issue-Branch → PR
2. **CI** + **Debug Check** müssen grün sein
3. Merge nach `main`
4. **CD** erzeugt automatisch Releases für Server & Client
