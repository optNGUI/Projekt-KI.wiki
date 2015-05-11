# Bachelor-Projekt: Optimierung biologisch-realistischer Neuronenmodelle
## Gruppe Kern:
[Kern](Kern) - Moritz, Can, Julian
## Gruppe GUI:
[GUI](GUI) - Chris, Szymon

## Struktur
[Moritz]

So. Ich bastel derzeit die grundsätzliche Struktur zusammen.
Das ganze soll später so aussehen:
Es gibt ein Verzeichnis (Package) opt_neuron, in dem die GUI, Core und eine run.py (welche eine Funktion run(args) enthält) liegen.

Der Haupteinstiegspunkt ist eine main.py, die auf derselben Verzeichnisebene wie opt_neuron liegt. Diese main.py kann mit diversen Argumenten aufgerufen, z.B. --gui um die GUI in opt_neuron zu starten, mit --config <path/to/config/file>, um die Optimierung direkt zu starten, oder diversen anderen Argumenten (die möglicherweise noch die Config nachträglich beeinflussen/überschreiben können) wie Ausgabe der Version oder eines Hilfetextes.

Der Switch --gui sorgt dafür, dass die GUI gestartet wird. Diese muss dann selbstständig opt_neuron.run.run(args) aufrufen, und zwar mit den richtigen Parametern (wird noch spezifiziert). [Und achtet hierbei darauf, dass der Aufruf in einem neuen Thread geschieht, damit die GUI nicht hängt.]
Bei diesem Switch kann außerdem ein String angegeben werden, der es ermöglicht, ein anderes GUI-Package zu laden, z.B. 'gui2'. Definiert in eurer GUI am besten einen einfachen entry point, mit der die GUI gestartet werden kann.


Mit dem Switch --config startet main.py opt_neuron.run.run(args) und lässt die Ausgabe zusätzlich auf den Bildschirm anzeigen.
Denkbar wäre noch ein Switch, um ein CLI zu starten, welches auch eine Eingabe über ein Terminal ermöglicht.


Am Ende funktioniert das dann so, dass man das gesamte Package opt_neuron plus main.py und einer setup.py ausliefert. Mit der setup.py kann das Package opt_neuron installiert werden, sodass man von überall mit der main.py arbeiten kann.


