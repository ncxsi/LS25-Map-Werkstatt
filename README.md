# LS25 Map Werkstatt

Kartengenerator für den Landwirtschafts-Simulator 25: Ort aussuchen, das Programm baut daraus eine Map mit echtem Gelände, Feldern und Häusern. Die Maps sind im Spiel noch nicht getestet. Für die fertige Map muss der LS25 auf dem PC installiert sein.

Hier gibt es nur das fertige Programm. Der Quellcode ist nicht öffentlich.

## Installieren

1. [LS25-Map-Werkstatt-Setup.exe herunterladen](https://github.com/ncxsi/LS25-Map-Werkstatt/releases/latest/download/LS25-Map-Werkstatt-Setup.exe) (Windows 10 oder 11, 64 Bit).
2. Doppelklicken. Das Setup ist nicht signiert, deshalb kann Windows warnen: „Weitere Informationen“, dann „Trotzdem ausführen“.

Neue Versionen: im Programm auf das Zahnrad klicken, dann „Nach Updates suchen“.

Projekte liegen in `Dokumente\LS25 Map Werkstatt` und bleiben bei Updates erhalten. Heruntergeladene Daten liegen in `%LOCALAPPDATA%\LS25 Map Werkstatt\cache`; der Ordner darf gelöscht werden.

## So sieht es aus

Alle Bilder zeigen ein Beispiel aus dem Nördlinger Ries.

**Ort, Größe und Drehung wählen**
![Startansicht mit Deutschlandkarte und Einstellungen](bilder/start.jpg)

**Fertige Map mit Feldern und AutoDrive-Netz**
![Karte mit erkannten Feldern, Wegen und Höfen](bilder/karte.jpg)

**Derselbe Ausschnitt im Luftbild**
![Luftbild mit Feldgrenzen](bilder/luftbild.jpg)

**3D-Ansicht mit Gelände und Häusern**
![3D-Ansicht eines Hofes zwischen Feldern](bilder/3d.jpg)

Bildquellen: © OpenStreetMap contributors (ODbL); Bayerische Vermessungsverwaltung – www.geodaten.bayern.de, CC BY 4.0, Daten verändert; Felder: Bayerisches Staatsministerium für Ernährung, Landwirtschaft, Forsten und Tourismus, CC BY 4.0, bearbeitet; EOxCloudless 2016 by EOX IT Services GmbH (enthält veränderte Copernicus-Sentinel-Daten 2016), CC BY 4.0.

## Datenquellen

- © OpenStreetMap contributors, ODbL: Karte, Suche, Straßen, Gebäudearten, Höfe
- Bayerisches Staatsministerium für Ernährung, Landwirtschaft, Forsten und Tourismus, CC BY 4.0: Feldgrenzen und Früchte (InVeKoS-Schläge)
- Bayerische Vermessungsverwaltung – www.geodaten.bayern.de, CC BY 4.0: Gelände (DGM1), Häuser (LoD2), Luftbild (DOP20)
- Copernicus GLO-30: Gelände außerhalb Bayerns
- EOxCloudless 2016, CC BY 4.0: Satellitenbild in der Kartenansicht
- Bibliotheken: MapLibre GL JS (BSD-3-Clause), three.js (MIT), pywebview (BSD-3-Clause)
