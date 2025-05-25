# Client stellt Verbindung zum Server her

**Akteur:** Client  
**Ziel:** Spielinstanz beitreten und Spielumgebung initialisieren  
**Vorbedingung:** Client ist gestartet  
**Nachbedingung:** Server kennt Spieler, initialer Zustand geladen  

## Ablauf
1. Client sendet HTTPS-Request zum Verbindungsaufbau  
2. Server prüft Spieler-ID / Authentifizierung  
3. Server sendet Spielstatus zurück  
4. Client speichert und zeigt diesen  
