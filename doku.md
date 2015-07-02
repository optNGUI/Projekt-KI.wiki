Die in diesem Bachelorprojekt entstandene Software dient der Optimierung beliebiger neuronaler Netze (oder auch anderer parameterabhängiger Systeme) durch verschiedene Optimierungsalgorithmen. Entsprechende [implementierte Algorithmen](#implementierte-algorithmen) rufen hierbei via SSH mehrfach ein bestehendes neuronales Netz auf und analysieren die Ergebnisse für bestimmte Parameter, die es zu optimieren gilt.
Die Software kann sowohl als [Kommandozeilenanwendung](#cli) als auch durch eine [grafische Oberfläche](#gui) verwendet werden.

## CLI
Von der Kommandozeile aus aufgerufen können folgende Befehle ausgeführt werden:

Befehl                                 |Auswirkung                                                           |
---------------------------------------|---------------------------------------------------------------------|
`help`                                  | Liefert eine Liste möglicher Befehle, ähnlich dieser Tabelle
`get algorithms`                         | liefert eine Liste von [implementierten Algorithmen](#implementierte-algorithmen)                  |
`get algorithms <name>`| liefert die möglichen Parameter für den angegebenen Algorithmus                       |
`get config`           | liefert ein ConfigParser-Objekt, das die aktuell geladene Konfigurationsdatei enthält|
`get config <section>`  | liefert alle Optionen unter der gegebenen Sektion                                    |
`get config <section> <option>`  | liefert den Wert der angegebenen Option                                     |
`set config <section> <option> <value>` | Setzt die angegebene Option auf den angegebenen Wert                 |
`set password` | Öffnet eine Passworteingabe zur Eingabe des Passworts der SSH-Verbindung zum neuronalen Netz  |
`save config` | Speichert die Änderungen in der Konfigurationsdatei                                            |
`start <algorithm> <params...>` | Startet einen Optimierungsalgorithmus mit den gegebenen Parametern           |

Bevor eine Optimierung gestartet wird sollten folgende Befehle aufgerufen werden:

Befehl                               |Auswirkung                                                            |
-------------------------------------|----------------------------------------------------------------------|
`set password`                         | Setzt das SSH Passwort                                               |
`set config SSH host <Befehl>`         | Setzt die Serveradresse                                              |
`set config SSH net <Befehl>`                   | Setzt den Befehl zur Ausführung des neuronalen Netzes                |
`set config SSH analysis <Befehl>`              | Setzt den Befehl zur Ausführung der Analyse                          |


## GUI

## Implementierte Algorithmen

### simple_genetic
`simple_genetic i_length p_count=100 generations=100 i_min=0 i_max=100`

Ein einfacher genetischer Algorithmus, basierend auf [diesem Beispiel](http://lethain.com/genetic-algorithms-cool-name-damn-simple/)

### random_search
`random_search i_length step_size=5 steps=100 i_min=0 i_max=100`

Eine einfache randomisierte Suche

### Erweiterung
Weitere Algorithmen können einfach eingebunden werden, indem sie in der Datei `opt_neuron/core/algorithms.py` mit der Annotation `@__add_alg` als Funktionen definiert werden.
Die Fitness einer bestimmten Instanz von Parameterkombinationen für das Netz sollte hierbei durch `self.fitness(*params)` ermittelt werden.