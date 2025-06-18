# Projektstruktur

```text
# 📁 Projektstruktur – Robust

```text
.
├── lib/                   # Externe Abhängigkeiten (JARs, u.a. Spring Boot, Jackson)
├── logs/                  # FXGL Logdateien (automatisch generiert)
├── MeetingLog/            # Protokolle als PDF
├── README.md              # Projektübersicht & Anleitung
├── robustClient/          # Spielclient (Frontend mit FXGL)
│   ├── build/             # Build-Artefakte
│   ├── build.gradle.kts   # Gradle Build-Script (Kotlin DSL)
│   ├── gradle/            # Gradle Wrapper Config
│   ├── gradlew, .bat      # Wrapper Startskripte
│   ├── settings.gradle.kts
│   ├── src/               # Quellcode & Tests
│   └── system/            # FXGL-Bundle, Dokumentation
├── robustServer/          # Server (Spring Boot, REST/HTTP)
│   ├── build/             # Build-Artefakte
│   ├── build.gradle.kts
│   ├── gradle/
│   ├── gradlew, .bat
│   ├── settings.gradle.kts
│   ├── src/main/          # Java-Servercode
│   └── src/tests/         # Java-Testcode
system
    ├── fxgl.bundle        # FXGL-Bundle
    ├── workflow           # CI/CD
    └── Readme.txt

```

