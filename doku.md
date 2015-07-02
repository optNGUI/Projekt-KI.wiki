Die in diesem Bachelorprojekt entstandene Software dient der Optimierung beliebiger neuronaler Netze durch verschiedene Optimierungsalgorithmen. Entsprechende implementierte Algorithmen rufen hierbei via SSH mehrfach ein bestehendes neuronales Netz auf und analysieren die Ergebnisse für bestimmte Parameter, die es zu optimieren gilt.
Die Software kann sowohl als [Kommandozeilenanwendung](#cli) als auch durch eine [grafische Oberfläche](#gui) verwendet werden.

## CLI
Von der Kommandozeile aus aufgerufen können folgende Befehle ausgeführt werden:

Befehl                                 |Auswirkung                                                           |
---------------------------------------|---------------------------------------------------------------------|
get algorithms                         | liefert eine Liste von implementierten Algorithmen                  |
get algorithms \<name\>| liefert die möglichen Parameter für den angegebenen Algorithmus                       |
get config            | liefert ein ConfigParser-Objekt, das die aktuell geladene Konfigurationsdatei enthält|
get config \<section\>  | liefert alle Optionen unter der gegebenen Sektion                                    |
get config \<section\> \<option\>  | liefert den Wert der angegebenen Option                                     |
set config \<section\> \<option\> \<value\> | Setzt die angegebene Option auf den angegebenen Wert                 |
set password | Öffnet eine Passworteingabe zur Eingabe des Passworts der SSH-Verbindung zum neuronalen Netz  |
save config | Speichert die Änderungen in der Konfigurationsdatei                                            |
start \<algorithm\> \<params...\> | Startet einen Optimierungsalgorithmus mit den gegebenen Parametern           |

Bevor eine Optimierung gestartet wird sollte mittels "set password" sowie durch Setzen der Optionen "set config SSH host", "set config SSH net" und "set config SSH analysis" das SSH-Passwort, die Serveradresse, der Befehl zum Ausführen des Netzes und der Befehl zum Ausführen der Analyse angegeben werden.