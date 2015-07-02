##Features <a name="features"></a>
1. [Config einlesen](#config)
2. [Optimierung starten](#opt)
    1. Genesis (oder anderes Netz) starten
    2. Analyse auswerten sobald Genesis abgeschlossen
    3. Nächste Iteration starten oder abbrechen
3. [Ergebnisse ausgeben](#out)

Hier entsteht eine Liste von akzeptierten Messages und damit einhergehenden Features des Kerns.


###Messages
Messages sind vom Typ util.Message. Nur solche können durch die MessageQueue geschickt werden. Jede Message hat einen Typ (msg.type), eine Priorität (msg.priority), und einen Inhalt (msg.content). Der Inhalt muss immer ein String sein, ansonsten wird ein TypeError verursacht. Messages können verglichen werden: Sie sind genau dann gleich ('=='), wenn sowohl ihr Inhalt als auch ihre Priorität identisch sind.
Der Kern empfängt nun alle Messages, die in seine Queue geschickt werden. Alle CommandMessages parst er nun, indem er nach dem Inhalt unterscheidet: Der Inhalt kann aus mehreren Worten bestehen, die durch Leerzeichen getrennt sind, z.B. 'get hello_world'. Dies würde den Kern dazu veranlassen, eine Hello World-Message zu senden.

###Einlesen der Konfiguration<a name="config"></a>

* [Modul zum Einlesen einer Konfigurationsdatei](https://docs.python.org/3/library/configparser.html)
* Falls keine gültige Konfigurationsdatei angegeben wurde, werden Fallback values geladen.
* Anbindung an GUI

###Optimierung<a name="opt"></a>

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
    * Anbindung an Benutzerschnittstelle

###Ausgabe der Ergebnisse<a name="out"></a>

* Ausgabe von Statusmeldungen, Zwischenergebnissen, Endergebnis über Nachrichtenqueues


###SSH-Schnittstelle:
Siehe net.py. Authentifizierung mittels Passwort und ssh-pass