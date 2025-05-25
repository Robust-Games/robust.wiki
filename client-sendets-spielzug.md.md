# Client sendet Spielzug an Server

**Akteur:** Client (Spieler)  
**Ziel:** Spielzug an Server übermitteln  
**Vorbedingung:** Spieler hat einen gültigen Zug vorbereitet  
**Nachbedingung:** Server erhält den Zug zur Validierung  

## Ablauf
1. Spieler tätigt Zug im Client  
2. Client erstellt HTTPS-Request mit Spieldaten  
3. Request wird an Server gesendet  
