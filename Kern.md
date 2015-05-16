#Kern

* [Features](#features)
* [Projektplan](#plan)

***

##Features <a name="features"></a>
1. [Config einlesen](#config)
2. [Optimierung starten](#opt)
    1. Genesis starten
    2. Analyse auswerten sobald Genesis abgeschlossen
    3. Nächste Iteration starten oder abbrechen
3. [Ergebnisse ausgeben](#out)

Hier entsteht eine Liste von akzeptierten Messages und damit einhergehenden Features des Kerns.

###Einlesen der Konfiguration<a name="config"></a>

* [Modul zum Einlesen einer Konfigurationsdatei](https://docs.python.org/3/library/configparser.html)
* Falls keine gültige Konfigurationsdatei angegeben wurde, werden Fallback values geladen.
* Anbindung an GUI

###Optimierung<a name="opt"></a>

Selber arbeiten :disappointed_relieved:
* Schnittstelle für Algorithmen definieren 
    * Erweiterbarkeit
    * Statusabfrage eines laufenden Algorithmus' (jeder Algorithmus ein Thread)
    * Definiere Base class für Algorithmus, welche in __init__ eine neue Instanz erzeugt und startet
* Fertige Algorithmen einbinden
    * Diese wären lediglich Funktionsobjekte, welche als Übergabeparameter in die Algorithmen-Klasse übergeben werden
* Neue Algorithmen implementieren
   * Kern erstellt eigenständig Liste der vorhandenen Algorithmen und stellt diese für die GUI bereit
   * Diese Algorithmen können dann per Strings identifiziert werden; der Kern übersetzt diese Strings in die Algorithmen und kann sie aufrufen
* Fitness bestimmen
    * Anbindung an GUI

###Ausgabe der Ergebnisse<a name="out"></a>

* Ausgabe von Statusmeldungen, Zwischenergebnissen, Endergebnis über ein in der Config definierten Dateistream
* GUI hört auf Dateistream
