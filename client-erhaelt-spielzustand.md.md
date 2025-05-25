# Client erhält Spielzustand vom Server

**Akteur:** Client  
**Ziel:** Spieloberfläche mit aktuellem Zustand aktualisieren  
**Vorbedingung:** Server hat gültige Spielstanddaten gesendet  
**Nachbedingung:** Client zeigt korrekten Stand der Map und Einheiten  

## Ablauf
1. Client empfängt neue Spieldaten über HTTPS  
2. Client verarbeitet und aktualisiert Darstellung  
