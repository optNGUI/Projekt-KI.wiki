## 1. Aufbau der Frames
  - MainFrame: 
    - Eingabefenster für Startsequenz
    - Button zur Auswahl des Algorithmus -> öffnet neuen addAlgo Frame
    - Tabelle zur Einsicht und Änderung der Aufträge:
      Anzuzeigende Elemente:
      - Algorithmus, Parameter, Start/Stopzeit, Dauer, weitere nach Status:
      - beendete Aufträge nicht änderbar
      - laufende Aufträge stoppbar
      - ausstehende Aufträge änderbar/entfernbar -> öffnet neuen addAlgo Frame mit geladenen Daten
    - Button zum Starten der Analyse
    - Fenster zur Anzeige der Messages vom Kern
  - addAlgo Frame:
    - Auswahlfenster für Algorithmen (aus der config zu lesen)
    - Algorithmusspezifische Eingabefenster der gewünschten Parameter
    - Button zum Abbrechen der Auswahl
    - Button zum hinzufügen der Auswahl
  - Frame für die ssh-Anmeldung
    - Eingabefenster Nutzername
    - Eingabefenster Passwort (zu verschleiern)
    - Button zum anmelden         
## 2. Anbindung an den Messagequeue
    - Buttons und Eingabefenster schicken (vorher zu definierende) Messages an den Queue
    - Messages vom Kern gehen in das Anzeigefenster
    - Bei Bedarf Anpassung der Auftragstabelle (Status, Laufzeit, etc.)          
## 3. Verschönerung (falls noch Zeit übrig)
    - Buttons, Hintergrund, Schriftart, etc.
