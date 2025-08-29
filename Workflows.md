# Issue anlegen

## 1. Issue anlegen
- Erstelle ein neues Issue im GitHub-Repository.
- Verwende einen **aussagekräftigen Titel**.
- Beschreibe im **Beschreibungstext**:
  - Ziel / Problemstellung
  - Erwartetes Ergebnis
  - Falls möglich: Schritte zur Reproduktion (bei Bugs)
  - Screenshots, Logs oder Code-Snippets (falls relevant)

---

## 2. Projekt Zuordnen
- **Art des Issues**:
  - `Multiplayer` 
  - `Panzer` 
  - `Testing` 
  - `Documentation` 
  - `Map` 
  - `UI` 


---

## 3. Aufwandsschätzung mit T-Shirt-Größen
Jedes Issue wird mit einer **T-Shirt-Größe (S, M, L, XL)** bewertet.  
Die Größen sind **an Zeitaufwand gekoppelt**:

| Größe | Aufwand | Zeitäquivalent |
|-------|---------|----------------|
| **S** | klein   | ~ 3 Stunden |
| **M** | mittel  | ~ 5 Stunden |
| **L** | groß    | ~ 1 Tag |
| **XL**| sehr groß | ~ 1 Woche oder mehr |

- Die Größe wird als Label im Issue vergeben (`size/S`, `size/M`, `size/L`, `size/XL`).
- Schätzung erfolgt im Team oder durch den Issue-Ersteller mit Review durch andere.

---

## 4. Zuweisung
- Weise das Issue einem verantwortlichen Entwickler zu.
- Falls unklar, bleibt das Issue zunächst unassigned und wird im nächsten Team-Meeting verteilt.

---

# Branch Management

## 1. Grundprinzip
- Jedes **Issue** erzeugt einen **eigenen Branch**.
- Der **Branchname entspricht dem Issue**:
  - Format: `<issue-name>-<name>`


## 2. Branch-Erstellung
1. Stelle sicher, dass dein lokales Repository auf dem neuesten Stand ist:
```bash
   git checkout main
   git pull origin main
```
Erstelle den neuen Branch basierend auf main:
```bash
git checkout -b <issue-name>-<name>
```
# Quality Assurance

## Review & Merge

- Jeder PR benötigt mindestens ein Code Review.
- Nach erfolgreichem Review und ggf. Tests wird der Branch in main gemerged.
- Der Branch kann danach gelöscht werden

## Testing
Test durch alle Use-Cases hindurch

## Pull Request

## 1. PR-Erstellung
- Jeder Branch, der ein Issue bearbeitet, wird nach Fertigstellung per **Pull Request (PR)** gegen `main` gemerged.
- Im PR-Text:
  - kurze Beschreibung der Änderungen
  - Referenz zum Issue 

---

## 2. Sichtung
- Sobald ein PR erstellt wurde, **sehen sich alle Teammitglieder den Code an**.
- Ziel: gemeinsames Verständnis und frühe Fehlererkennung.

---

## 3. Review
- Danach folgt ein **Code Review**:
  - Prüfen von Funktionalität, Lesbarkeit und Einhaltung des Stils
  - Bei Problemen oder Fragen werden **Kommentare direkt im PR** hinterlassen
  - Änderungen werden im Branch umgesetzt und erneut gepusht
  - Diskussionen werden im PR geführt, bis alle offenen Punkte geklärt sind

---

## 4. Vorstellung im Daily
- **Neue Features** werden im **Daily vorgestellt**:
  - Kurze Demo oder Erklärung der Änderungen
  - Feedback der anderen einholen
  - Ggf. Anpassungen auf Basis der Rückmeldungen

---

## 5. Abschluss & Merge
- Nach erfolgreichem Review und Vorstellung kann der PR gemerged werden.
- Issue schließen, zugehörigen Branch löschen
