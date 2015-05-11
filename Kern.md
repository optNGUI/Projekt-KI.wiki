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


###Einlesen der Konfiguration<a name="config"></a>

* [Modul zum Einlesen einer Konfigurationsdatei](https://docs.python.org/3/library/configparser.html)
* Anbindung an GUI

###Optimierung<a name="opt"></a>

Selber arbeiten :disappointed_relieved:
* Schnittstelle für Algorithmen definieren 
    * Erweiterbarkeit
* Fertige Algorithmen einbinden
* Neue Algorithmen implementieren
* Fitness bestimmen
    * Anbindung an GUI

###Ausgabe der Ergebnisse<a name="out"></a>

* Ausgabe von Statusmeldungen, Zwischenergebnissen, Endergebnis über ein in der Config definierten Dateistream
* GUI hört auf Dateistream

***

## Projektplan <a name="plan"></a>
* 06.05. - Bestehende Software sichten, Projektplan erstellen
* 13.05. - Bestehende Software des vorherigen Bachelorprojekts sichten, Schnittstelle an CommandLine/GUI entwerfen, ConfigParser verwenden
* 20.05. - Schnittstelle an GUI implementieren, Interfaces für Funktionalitäten definieren
* 27.05. - Anbindung an Netz, einen einfachen Algorithmus einbinden, testen
* 03.06. - Weitergucken, bisschen links und rechts.
    * Weitere Algorithmen
    * Veränderungen an Schnittstellen nötig?
    * Evaluation
* 17.06. - Fertig sein?

* 14.07. - Präsentation