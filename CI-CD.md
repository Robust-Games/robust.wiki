# GitHub Actions Workflow: Build robustServer

Dieser Workflow automatisiert den Build-Prozess des `robustServer`-Moduls auf GitHub bei Änderungen im Code oder den Workflows.

##  Trigger

Der Workflow wird ausgelöst bei:

- **Push** auf die Branches `main` oder `tests`, **wenn** Dateien in diesen Pfaden geändert wurden:
  - `robustServer/**`
  - `.github/workflows/**`
  
- **Pull Requests**, die auf `main` oder `tests` zielen und Änderungen in den oben genannten Pfaden enthalten.

Ziel: Builds nur auslösen, wenn relevante Teile des Repos betroffen sind (Backend-Logik oder Buildskripte).

---

## Schritte im Job `build`

| Schritt | Beschreibung |
|--------|--------------|
| **Checkout Repo** | Holt den aktuellen Stand des Repos in die Runner-Umgebung. |
| **Set up JDK 21** | Installiert Java 21 (Temurin), um den Build auszuführen. |
| **gradlew ausführbar machen** | Macht das Gradle-Wrapper-Skript im `robustServer`-Verzeichnis ausführbar (`chmod +x`). |
| **Projekt bauen (ohne Tests)** | Führt den Build-Prozess mit Gradle aus, jedoch ohne Tests (`-x test`). Dadurch wird nur der Code kompiliert und gepackt. |
| **Build-Artefakte hochladen** | Lädt die erzeugte `.jar`-Datei (aus `build/libs/`) als Artefakt in GitHub hoch, damit sie später heruntergeladen oder verwendet werden kann. |
| **Java-Version prüfen** | Gibt die aktuell verwendete Java-Version aus – zur Kontrolle. |
| **Spring Boot Version prüfen** | Zeigt die genaue Version der Spring-Boot-Abhängigkeit (`spring-boot-starter`) im Projekt. Nützlich zur Überprüfung von Versionskonflikten. |
| **Dependency Updates prüfen** | Listet mögliche Updates für Abhängigkeiten mithilfe des Plugins `com.github.ben-manes.versions`. Damit lässt sich technische Schuld frühzeitig erkennen. |

---

## Hinweise

- Es werden **keine Unit-Tests** oder statischen Analysen durchgeführt.
- Für vollständige CI (z. B. mit Tests, Linting oder Security-Checks) müsste der Workflow erweitert werden.
- Der Workflow ist für ein Java-Projekt mit **Gradle** und Unterverzeichnis `robustServer` konfiguriert.


