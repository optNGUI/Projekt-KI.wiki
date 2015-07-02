* [Zielsetzung](#zielsetzung)
* [Architektur](#architektur)
* [Terminplanung](#terminplanung)

## Zielsetzung
Ziel des Projektes ist ein in Python implementiertes Framework zur Optimierung der Parameter beliebiger neuronaler Netze.

Hierzu soll sowohl eine Kommandozeilenanwendung, als auch eine GUI für diese entstehen.
Die Anwendung soll durch konfigurierbare Parameter selbstständig ein gegebenes neuronales Netz ausführen, die Ergebnisse mithilfe eines gegebenen Analysescripts analysieren, und mithilfe verschiedener Algorithmen die Parameter des Netzes hinsichtlich der vorherigen Analyse optimieren.

## Architektur
Das Framework gliedert sich in folgende Komponenten:
* Kern
    * Führt die Optimierung hinsichtlich im Voraus konfigurierter Parameter aus
    * [Details](Kern)
* Kommandozeileninterface
    * Ermöglicht die Konfiguration und Ausführung des Kerns über die Kommandozeile
* GUI
    * Ermöglicht die Konfiguration und Ausführung des Kerns über eine graphische Oberfläche
    * [Details](GUI)

Die Kommunikation zwischen Kern und Benutzerschnittstelle (Kommandozeileninterface bzw. GUI) erfolgt über ein nachrichtenbasiertes System.
Jeweils ein Nachrichtenqueue ermöglicht eine Kommunikation vom Kern zur Benutzerschnittstelle bzw. von der Benutzerschnittstelle zum Kern. Durch diese Queues können Befehle von der Benutzerschnittstelle an den Kern, Rückgabewerte von Aufrufen vom Kern zur Benutzerschnittstelle, oder Statusmeldungen übertragen werden.

Diese nachrichtenbasierte Kommunikation ermöglicht eine klare Trennung zwischen Kern und Benutzerschnittstelle, wodurch sowohl zur Laufzeit als auch bei der Entwicklung beide Komponenten weitestgehend voneinander getrennt betrachtet werden können, was ein einfaches Austauschen bzw. Abändern der Benutzerschnittstelle ohne Eingriff in den Kern ermöglicht.

## Terminplanung
* 06.05.
    * Bestehende Software sichten :white_check_mark:
    * Projektplan erstellen :white_check_mark:
* 13.05.
    * Schnittstelle an CommandLine/GUI entwerfen :white_check_mark:
        * Die Schnittstelle wird wie oben beschrieben über eine nachrichtenbasierte Kommunikation erfolgen
    * ConfigParser verwenden :white_check_mark:
        * Ein ConfigParser wurde eingebunden, der ein einfaches Lesen und Schreiben von konfigurierbaren Parametern ermöglicht
    * Mockup für GUI entwerfen :white_check_mark: 
    * Erste Elemente der GUI implementieren :white_check_mark: 
* 20.05.
    * Schnittstelle an GUI implementieren :white_check_mark: 
    * Verwendbare Nachrichten definieren :white_check_mark: 
    * Interfaces für Kernfunktionalitäten definieren :white_check_mark: 
* 27.05.
    * Anbindung an Netz :white_check_mark: 
    * einen einfachen Algorithmus einbinden :white_check_mark:
    * Testen :white_check_mark:
* 03.06.
    * Weitere Algorithmen einbinden :white_check_mark:
    * Schnittstellen auf nötige Veränderungen überprüfen :white_check_mark:
    * Evaluation des Frameworks :white_check_mark:
* 17.06.
    * Projektabschluss
* 14.07.
    * Präsentation



