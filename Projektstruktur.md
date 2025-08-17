# Package Übersicht
![package.png](docs/assets/package.png)

# Projektstruktur root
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
├── robustServer/          # Server fxgl-net Modul/ FXGL-NetServer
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
# Projektstruktur explizit

## robustClient > FXGL-Spiel
```text
.
├── application/                                  # FXGL-Application Layer (Spielstart, Szenen, Netcode-Entry)
│   └── RobustApplication.java                    # Haupt-App (FXGL Settings, Menüs, Map/Tanks spawnen, Online/Local-Setup, Net-Handler). 
├── business/                                     # Spiellogik & Game-Objekte (ECS-Ansatz)
│   ├── actions/                                  # Ausführbare, während des Zugs pausierte Aktionen
│   │   ├── MovementAction.java                   # Animierte Bewegung zum Ziel, Network-Bundle beim Queueing. 
│   │   ├── RotateAction.java                     # Drehen der Tank-Ansicht
│   │   └── ShootAction.java                      # Schuss-Aktion (Ziel fixiert, Turm dreht, Explosion/Schaden). 
│   ├── entitiy/                                  # Entity-Typen & Komponenten (ECS-Daten)
│   │   ├── components/
│   │   │   ├── animations/                       # Visuelle Komponenten (Sprite-/Frame-Animationen)
│   │   │   │   ├── AnimCityComponent.java        # Städte-States/Attack-Anim je nach HP. 
│   │   │   │   ├── AnimExplosionComponent.java   # Explosionseffekt bei Treffern. 
│   │   │   │   ├── AnimMountainComponent.java    # Berg-Zerstörungs-Animation & Removal. 
│   │   │   │   ├── AnimSelectionComponent.java   # Auswahlhervorhebung 
│   │   │   │   ├── AnimTankComponent.java        # Tank Animationen. 
│   │   │   │   ├── AnimTankTurret.java           # Schussrückstoß-Animation der Kanone. 
│   │   │   │   └── AnimZero.java                 # Zier-/Ambient-Animation im Hintergrund. 
│   │   │   ├── APComponent.java                  # Aktionspunkte (RechargeableInt, max 5, Reset pro Runde). 
│   │   │   ├── CityDataComponent.java            # Besitzer/Textures einer City (OWNER, View). 
│   │   │   ├── IDComponent.java                  # Eindeutige Entity-ID (für Netzwerk Zuordnung). 
│   │   │   ├── MovementComponent.java            # Move 
│   │   │   ├── RotateComponent.java              # Links/Rechts-Drehen  
│   │   │   ├── SelectableComponent.java          # Markiert Tank als ausgewählt, blendet Auswahl-Anim ein. 
│   │   │   ├── ShellComponent.java               # Projektil-Bewegung bis Ziel, dann Despawn. 
│   │   │   ├── ShootComponent.java               # Aiming-Modus: Ziele und Ziel-Overlays, Turm folgt Maus. 
│   │   │   └── TankDataComponent.java            # Tank-Zustand (Initial/New Texture, Turm/Hull, InitialPos). 
│   │   └── EntityType.java                       # Entity-Typen (CITY, TANK, TILE, …). 
│   ├── factories/                                # Erzeuger/Spawner & Netzwerk-Bundles
│   │   ├── BundleFactory.java                    # Serialisiert Aktionen (Move/Rotate/Shoot), PlayerReady. 
│   │   ├── IDFactory.java                        # Thread-sichere ID-Vergabe (long, hochzählend). 
│   │   ├── MapFactory.java                       # Spawns: Tiles/Move-/Attack-Overlays, Berge, Shells, UI-Pfeile. 
│   │   ├── PlayerFactory.java                    # Spawns Tanks/Cities (HP-Bars, AP/Rotate/ActionComponent, Click-Logik). 
│   │   └── PowerupFactory.java                   # (Platzhalter) künftige Powerups. 
│   └── logic/                                    # Spiel- & Rundenlogik
│       ├── Direction.java                        # Richtungen (UP/DOWN/LEFT/RIGHT) für Movement. 
│       ├── Gamemode.java                         # LOCAL vs. ONLINE (steuert UI/Netzverhalten). 
│       ├── gameService/                          # Map-/Turn-/Game-State-Services
│       │   ├── GameState.java                    # Siegbedingungen, Dialoge, HP-Bar-Factory. 
│       │   ├── MapService.java                   # Grid/Screen/Isometrie-Konvertierung, Kollisions-/Existenzchecks. 
│       │   └── TurnService.java                  # Zugreihenfolge, gleichzeitige Aktionsausführung, AP-Reset. 
│       ├── Player.java                           # Spieler-Enum (PLAYER1/PLAYER2). 
│       └── tankService/
│           ├── MovementService.java              # Move-Ziele, Layering gg. Berge, Move-Queue. 
│           ├── RotateService.java                # Tank- & Turmrotation. 
│           └── ShootService.java                 # Schuss-Planung/Ausführung, Treffer/Explosion, (Back/Side/Front-Dmg vorbereitet). 
├── config/
│   └── config.json                               # Spiel-/Projektkonfiguration – projektspezifisch
└── presentation/                                 # UI/Scenes/Menüs (FXGL)
    ├── scenes/
    │   ├── EndTurnView.java                      # „End Turn“-Button: AP=0, TurnService.nextPlayer(), Online: PlayerReady. 
    │   ├── menus/
    │   │   ├── RobustMainMenu.java               # Hauptmenü (Start Online/Hotseat, Options, Credits, Animations). 
    │   │   └── RobustPauseMenu.java              # Pause-Menü (Continue/Options/Exit, Scale-In Animation). 
    │   ├── RobustStartupScene.java               # Splash/Startup-Szene (Hintergrund+Logo). 
    │   ├── TankButtonView.java                   # In-Game-Buttons (Move/Shoot) inkl. Tooltips/Aktionswechsel. 
    │   └── TankDataView.java                     # AP-Anzeige des selektierten Tanks (gebunden an APComponent). 
    └── UIElements/
        ├── OptionsView.java                      # Options (Fullscreen, Music/Sound Slider an FXGL-Settings gebunden). 
        └── RobustButton.java                     # Einheitliches Button-Widget (Styling, Click-Action). 
```
## robustServer > FXGL-Network
```test
.
└── robustserver
    ├── GameSession.java
    ├── PlayerConnectionHandler.java
    └── RobustServerApplication.java
```
## Grund für Multimodul:
Getrennte Abhängigkeiten, Modularität