# Bachelor-Projekt: Optimierung biologisch-realistischer Neuronenmodelle

## Struktur
Für eine Beschreibung der übergeordneten Struktur des Projektes siehe [Projektplan](Projektplan) 

## Gruppe Kern:
[Kern](Kern) - Moritz, Can, Julian
## Gruppe GUI:
[GUI](GUI) - Chris, Szymon

## Struktur
[Moritz]

Wie heute besprochen steht nun die Struktur. Kurze Zusammenfassung der besprochenen Themen:

Einstieg in das Programm ist eine run.py im opt_neuron-Package. Diese nimmt die Kommandozeilenparameter auf und verarbeitet diese. In Abhängigkeit der Parameter wird zunächst die Config eingelesen, falls eine als Parameter spezifiziert wurde (sonst werden Standardwerte gesetzt). Daraufhin wird der Kern initialisiert, der nun auf Eingaben wartet. Falls ein interaktives Interface (sei es GUI oder CLI) angefordert wurde, werden die In-Queue und Out-Queue des Kerns mit dem interaktiven Interface verbunden, durch welches nun Befehle an den Kern gegeben und Meldungen des Kernes empfangen werden können.

Die Messages macht Julian.
Die Messages hat Julian mittlerweile gemacht :smile: :+1:

klappt.
lääääääuft bei Moritz.

## Windows
Hab gerade geschaut was man braucht um Gtk3-Applikationen unter Windows laufen zu lassen.
Wie sich herausstellt, nicht viel:

* [Python3] *(duh)*
* [PyGObject for Windows]

Das scheint soweit OK zu funktionieren. Ob wir das Projekt noch extra als stand-alone für Windows packen, ist eine andere Frage. _--polemon_



  [Python3]: https://www.python.org/downloads/
  [PyGObject for Windows]: http://sourceforge.net/projects/pygobjectwin32/


## SSH
Um sich von außen (Privatrechner) auf den das Netzwerk ausführenden Rechner zu tunneln sind folgende Befehle notwendig:

* Auf dem Rechner im Labor: ssh -NL 5000:141.83.85.6:22 localhost &
* Auf dem Rechner im Labor: ssh -NR 19999:localhost:5000 \<Matrikelnummer\>@ssh-gate.uni-luebeck.de &
* Auf dem Privatrechner: ssh -NL 22:localhost:19999 \<Matrikelnummer\>@ssh-gate.uni-luebeck.de &
* Auf dem Privatrechner (bzw. in python): ssh bachelor1@localhost &