# Lokale Installation

## Voraussetzungen

- **Java Development Kit (JDK)** – empfohlen: Java 21
- **IntelliJ IDEA** (Community oder Ultimate)
- **Gradle** – Wrapper im Projekt ausreichend
- **Git** – zum Klonen des Repositories

---

## 1. Repository klonen

```bash
git clone https://github.com/Robust-Games/robust.git

## 2. Projekt in IntelliJ öffnen

- IntelliJ starten  
- `File` > `Open` > Projektordner auswählen  
- IntelliJ erkennt automatisch `build.gradle.kts` und importiert das Projekt

---

## 3. Gradle-Abhängigkeiten laden

- IntelliJ lädt automatisch alle Abhängigkeiten  
- Build ausführen: Gradle > Reload Project

---

## 4. Java-Version konfigurieren

- `File` > `Project Structure`
  - **Project SDK** auf Java 21 setzen
  - Unter **Modules > Language Level** dieselbe Version wählen

---

## 5. Startklasse ausführen

- Rechtsklick auf `RobustApplication.java` > `Run 'Main'`  
- Alternativ: Neue Run-Konfiguration vom Typ `Application` anlegen

---

## 7. Zur Entwicklung Beitragen

```bash
### 1. Neuen Branch erstellen und wechseln
git checkout -b feature/mein-neuer-branch

### 2. Änderungen machen und committen
git add .
git commit -m "Initialer Commit auf neuem Branch"

### 3. Branch auf Remote pushen
git push -u origin feature/mein-neuer-branch