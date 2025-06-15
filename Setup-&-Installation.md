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

### 1.2 **IntelliJ IDEA installieren**
Lade IntelliJ IDEA herunter und installiere es:
[https://www.jetbrains.com/idea/download/](https://www.jetbrains.com/idea/download/)

### 1.3 **Projekt klonen**
Über HTTPS:
```bash
git clone https://github.com/Robust-Games/robust.git
cd robust
```
Von hier die Repository von Client und Server erreichbar

### 1.4 **Projekt in IntelliJ öffnen**

### 1.5 **Abhängigkeiten herunterladen**

IntelliJ lädt die Abhängigkeiten automatisch (JavaFX, FXGL, Spring Boot, JUnit).
Bei Problemen run:
´´ ./gradlew clean build --refresh-dependencies ´´
### 1.6 **Build und Tests ausführen**

```bash
./gradlew
```

oder in IntelliJ über das Build- und Test-Tool.

### 1.7 **Assets bearbeiten (optional)**

* Tilemaps mit **Tiled** erstellen: [https://www.mapeditor.org/](https://www.mapeditor.org/)
* Animationen mit **Aseprite** bearbeiten: [https://www.aseprite.org/](https://www.aseprite.org/)

---

## 3. Deployment-Details

### **GitLab** dient als zentrale Versionsverwaltung und CI/CD-Plattform.
### 1. 1. CI/CD-Pipeline automatisiert:

* Build-Prozess
* Testausführung (JUnit)

---

## 4. Hinweis

Passe ggf. Pfade und Befehle an deine Projektstruktur und Umgebung an.
