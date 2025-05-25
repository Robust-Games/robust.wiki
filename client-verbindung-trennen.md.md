# Client trennt Verbindung zum Server

**Akteur:** Client oder Server  
**Ziel:** Spieler verlässt Spiel, Ressourcen werden freigegeben  
**Vorbedingung:** Aktive Spielverbindung  
**Nachbedingung:** Spielerstatus wird im Server gespeichert oder verworfen  

## Ablauf
1. Client sendet Leave-Request oder Verbindung bricht ab  
2. Server entfernt Spieler aus Lobby oder Spiel  
3. Optional: Spiel wird für anderen Spieler pausiert oder beendet  
