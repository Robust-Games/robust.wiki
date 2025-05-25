# Client erhält Fehlermeldung vom Server

**Akteur:** Server  
**Ziel:** Dem Client ungültige Aktionen oder technische Fehler melden  
**Vorbedingung:** Ungültiger Zug oder Kommunikationsfehler  
**Nachbedingung:** Client erhält verständliche Fehlerrückgabe  

## Ablauf
1. Server erkennt Problem (z. B. Regelverstoß)  
2. Server erstellt strukturierte Fehlermeldung (z. B. JSON)  
3. Client zeigt diese an und blockiert weitere Aktion  
