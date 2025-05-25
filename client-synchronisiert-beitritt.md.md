# Client synchronisiert Spielzustand beim Beitritt

**Akteur:** Client  
**Ziel:** Spielstand laden, um dem Spiel beizutreten  
**Vorbedingung:** Spieler wurde zu Spiel instanziiert  
**Nachbedingung:** Client zeigt aktuellen Zustand korrekt an  

## Ablauf
1. Client sendet Request „Spiel beitreten“  
2. Server liefert aktuellen Zustand des Spiels  
3. Client stellt Spiel entsprechend dar  
