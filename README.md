# EP 6 Standortanalyse + DGM
![enter image description here](https://github.com/DHMBerlin/GIS/blob/main/DönermitAussicht.png?raw=true)

Die Dönerläden aus OpenStreetMap (Berlin-Auszug von Geofabrik) und die Höhendaten aus dem Copernicus DEM GLO-30 (30 m, inkl. Gebäude und Bäume) wurden in QGIS eingeladen. Anschließend wurde die unbebaute Flächen im Umkreis von 2 km um jeder Laden analysiert. Die Läden wurden nach der freien Fläche sortiert und die fünf mit dem höchsten Wert herausgefiltert. Die passenden Fotos wurden über Mapillary möglichst in Richtung der besten Sicht ausgewählt und importiert. Zum Schluss wurde das Layout angepasst und um Impressum, Beschreibung, Nordpfeil und Maßstab ergänzt.


# EP 3 Standortanalyse
Standortanalyse![enter image description here](https://github.com/DHMBerlin/GIS/blob/main/Döner-Berlin.png?raw=true)

Berlin-Grenze, Ortsteilgrenzen und Dönerläden laden und lokal zwischenspeichern.
Doppelte OSM-Einträge werden entfernt. Läden, die als Gebäude oder Fläche eingetragen sind, werden auf einen Mittelpunkt reduziert.
Alle Ebenen nach EPSG:25833 (ETRS89 / UTM 33N) umprojizieren, damit der Puffer wirklich 250 m misst.
Nur Läden behalten, die innerhalb der Berlin-Grenze liegen.
Um jeden Laden einen Puffer von 250 m legen, ohne die Puffer zu verschmelzen.
Für jeden Puffer zählen, wie viele Läden darin liegen, den Laden selbst mitgerechnet. Diese Zahl ist die Dichte.
Die Puffer nach dieser Zahl in fünf Klassen einteilen und mit einer Farbskala halbtransparent einfärben.
Für jeden Detail-Ortsteil die Läden darin zählen und durch die Fläche in km² teilen. Das ergibt die Kennzahlen im Kartenkopf. Das Layout bauen


# EP 1 UE 2 Datenklassifikation
Datenklassifikation![enter image description here](https://github.com/DHMBerlin/GIS/blob/main/Berlin_LOR_bev19.png?raw=true)

Die Geometrien der lebensweltlich orientierten Räume (LOR) Berlins und die Einwohnerzahlen von 2019 (Amt für Statistik Berlin-Brandenburg) wurden in QGIS geladen und über den gemeinsamen Raumschlüssel verknüpft. Anschließend wurde mit dem Feldrechner die Fläche jedes Raums bestimmt und daraus die Bevölkerungsdichte in Einwohnern je km² berechnet. Die Daten wurden in vier Karten mit je fünf Klassen und einheitlicher Blaufärbung dargestellt: die absolute Bevölkerung nach Jenks, nach Quantilen und in gleichen Intervallen. Zum Schluss wurden die Karten im Drucklayout nebeneinander angeordnet und um Titel, Legenden, Beschriftungen, Autor und Datenquelle ergänzt. Der Vergleich zeigt, wie stark die Wahl der Bezugsgröße und der Klassifikationsmethode den Eindruck derselben Daten verändert.


# EP 1 UE 1 Einführung QGIS
## Beispiel
Monitoring Soziale Stadtentwicklung![enter image description here](https://github.com/DHMBerlin/GIS/blob/main/EP01_2.png?raw=true)
