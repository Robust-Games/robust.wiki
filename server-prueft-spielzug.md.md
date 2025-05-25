# Server prüft Spielzug

**Akteur:** Server  
**Ziel:** Validierung eines empfangenen Spielzugs  
**Vorbedingung:** Server hat Spielzustand und empfangenen Spielzug  
**Nachbedingung:** Spielzug ist akzeptiert oder abgelehnt  

## Ablauf
1. Server analysiert Zugdaten  
2. Server prüft Konsistenz mit aktuellem Spielstatus  
3. Antwort (gültig/ungültig) wird vorbereitet  
