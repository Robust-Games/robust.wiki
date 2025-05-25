# Server leitet validierten Spielzug an Gegenspieler weiter

**Akteur:** Server  
**Ziel:** Spielzug an alle relevanten Clients weitergeben  
**Vorbedingung:** Spielzug ist gültig und akzeptiert  
**Nachbedingung:** Alle Clients haben aktualisierten Spielstand erhalten  

## Ablauf
1. Server speichert neuen Spielstatus  
2. Server sendet neuen Zustand als HTTPS-Response oder Push  
3. Clients aktualisieren ihre Anzeige  
