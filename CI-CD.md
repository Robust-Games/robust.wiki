# GitHub Actions Workflows für RobustServer

Dieses Dokument beschreibt zwei zentrale GitHub Actions Workflows, die für das Projektmodul `RobustServer` konfiguriert sind:

- **Build**: Kompiliert und verpackt den Code (ohne Tests)
- **Continuous Integration (CI)**: Führt Tests aus und erzeugt Coverage-Berichte

---

## 1. Build Workflow

###  Trigger

Der Build startet bei:

- Push auf `main` oder `tests` (nur wenn Änderungen in diesen Pfaden vorliegen):
  - `robustServer/**`
  - `.github/workflows/**`

- Pull Requests auf dieselben Branches und Pfade.

### Job: `build`

| Schritt                      | Beschreibung                                                                                   |
|-----------------------------|-----------------------------------------------------------------------------------------------|
| Checkout Repo               | Klont das Repository in den Runner.                                                           |
| Set up JDK 21               | Installiert Java 21 (Temurin) für den Build-Prozess.                                          |
| Gradle Wrapper ausführbar machen | Macht `./gradlew` ausführbar.                                                             |
| Projekt bauen (ohne Tests)  | Baut das Projekt mit `./gradlew build -x test`.                                               |
| Build-Artefakte hochladen   | Lädt die erzeugte `.jar`-Datei als Artefakt in GitHub hoch.                                  |
| Java-Version prüfen         | Gibt die verwendete Java-Version aus.                                                        |
| Spring Boot Version prüfen  | Listet die Spring-Boot-Abhängigkeit im Projekt auf.                                          |
| Dependency Updates prüfen   | Prüft verfügbare Updates für Dependencies via Plugin `com.github.ben-manes.versions`.        |

###  Zweck

Sicherstellung, dass der Code ohne Fehler kompiliert, sowie Überblick über verwendete Java- und Spring-Versionen und Abhängigkeitsstatus.

---

## 2. Continuous Integration (Test & Coverage)

###  Trigger

Der CI-Testworkflow wird bei denselben Bedingungen wie der Build ausgelöst, aber mit Pfad- und Branch-Unterscheidung für `RobustServer` (Großschreibung beachten):

- Push oder Pull Request auf `main` oder `tests`
- Änderungen in:
  - `RobustServer/**`
  - `.github/workflows/**`

###  Job: `test`

| Schritt                      | Beschreibung                                                                                   |
|-----------------------------|-----------------------------------------------------------------------------------------------|
| Checkout Repo               | Klont das Repository.                                                                          |
| Set up JDK 21               | Installiert Java 21 (Temurin).                                                                |
| Gradle Wrapper ausführbar machen | Macht `./gradlew` ausführbar.                                                             |
| Tests ausführen             | Führt Unit- und Integrationstests mit `./gradlew test` aus.                                   |
| Coverage-Report erzeugen    | Erzeugt Code-Coverage-Bericht mit `jacocoTestReport`.                                         |
| Coverage-Report hochladen   | Lädt den Coverage-Report (`build/reports/jacoco/test/html`) als Artefakt hoch.                 |

###  Zweck

Automatisches Testen des Codes und Erfassung der Testabdeckung zur Qualitätssicherung.



