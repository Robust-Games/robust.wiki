# Projekt Setup Anleitung

## 1. Abhängigkeiten / Voraussetzungen

1. Java Development Kit (JDK) 21
1. IntelliJ IDEA (Community oder Ultimate Edition)
1. Tiled (für Tilemaps)
1. Aseprite (für Animationen/Pixeldesign)
1. Git (für Versionskontrolle)
1. Internetverbindung für initiales Dependency-Setup
1. Gradle oder Maven (je nach Projekt)

---

## 2. Schritt-für-Schritt-Anleitung für lokale Installation

###1.1 **Java 21 installieren**
Stelle sicher, dass Java 21 auf deinem System installiert ist.
Prüfen mit:

```bash
java -version
```

###1.2 **IntelliJ IDEA installieren**
Lade IntelliJ IDEA herunter und installiere es:
[https://www.jetbrains.com/idea/download/](https://www.jetbrains.com/idea/download/)

###1.3 **Projekt klonen**

```bash
git clone <GitLab-Repository-URL>
cd <Projektordner>
```

###1.4 **Projekt in IntelliJ öffnen**
Öffne das geklonte Projekt als Maven- oder Gradle-Projekt (je nach Konfiguration).

###1.5 **Abhängigkeiten herunterladen**
IntelliJ lädt die Abhängigkeiten automatisch (JavaFX, FXGL, Spring Boot, JUnit).

###1.6 **Build und Tests ausführen**

```bash
./gradlew build test
```

oder in IntelliJ über das Build- und Test-Tool.

###1.7 **Assets bearbeiten (optional)**

* Tilemaps mit **Tiled** erstellen: [https://www.mapeditor.org/](https://www.mapeditor.org/)
* Animationen mit **Aseprite** bearbeiten: [https://www.aseprite.org/](https://www.aseprite.org/)

---

## 3. Deployment-Details

###**GitLab** dient als zentrale Versionsverwaltung und CI/CD-Plattform.
###1. 1. CI/CD-Pipeline automatisiert:

* Build-Prozess
* Testausführung (JUnit)
* Deployment auf Test- oder Produktionsserver (Spring Boot API)

### 3.3 Deployment erfolgt per Spring Boot:

```bash
./gradlew bootRun
```

oder als erstelltes JAR:

```bash
java -jar build/libs/deinprojekt.jar
```

### 3.4 Monitoring und Logs über Spring Boot Actuator (sofern konfiguriert).

---

## 4. Hinweis

Passe ggf. Pfade und Befehle an deine Projektstruktur und Umgebung an.
