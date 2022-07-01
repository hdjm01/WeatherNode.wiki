Inhalt
=============================================

Commands
---------------------------------------------

BME280 - return JSON Data

Parameter
---------------------------------------------

* Temperatur
* Luftfeuchte
* Luftdruck

# Sonstiges
Informationen zum Sketch/Projekt sollen auch ausgegeben werden

# Zeitlicher Ablauf

## Zeitgesteuert 

In definierten Intervallen schreibt [[WeatherNode]] selbst auf die Ausgabe.

## Pull

Nur nach dem Erhalt eines Signals wird auf die Ausgabe geschrieben.

# Datenformat

## JSON
Die Ausgabe kann als [[JSON]] formatiert sein.