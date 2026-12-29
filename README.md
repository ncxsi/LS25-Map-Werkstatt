# LS25 Map Werkstatt

**[⬇ Programm für Windows herunterladen](https://github.com/ncxsi/LS25-Map-Werkstatt/releases/latest/download/LS25-Map-Werkstatt-Setup.exe)**

Kartengenerator für den Landwirtschafts-Simulator 25: Ort aussuchen, das Programm baut daraus eine Map mit echtem Gelände, Feldern und Häusern. Die Maps sind im Spiel noch nicht getestet. Für die fertige Map muss der LS25 auf dem PC installiert sein.

Hier gibt es nur das fertige Programm. Der Quellcode ist nicht öffentlich.

## Installieren

1. [LS25-Map-Werkstatt-Setup.exe herunterladen](https://github.com/ncxsi/LS25-Map-Werkstatt/releases/latest/download/LS25-Map-Werkstatt-Setup.exe) (Windows 10 oder 11, 64 Bit).
2. Doppelklicken. Das Setup ist nicht signiert, deshalb kann Windows warnen: „Weitere Informationen“, dann „Trotzdem ausführen“.

Neue Versionen: im Programm auf das Zahnrad klicken, dann „Nach Updates suchen“.

Projekte liegen in `Dokumente\LS25 Map Werkstatt` und bleiben bei Updates erhalten. Heruntergeladene Daten liegen in `%LOCALAPPDATA%\LS25 Map Werkstatt\cache`; der Ordner darf gelöscht werden.

## Neu in 0.1.2

- Hallen in 3D selbst bauen oder vorhandene Gebäude in Hallen umbauen
- Brücken, Gräben, Fußwege, Fahrbahnmarkierungen und Verkehrsschilder setzen
- Farmland bearbeiten, dazu Reis, Wein und Oliven
- Farben, Fenster und Türen von eigenen Fotos übernehmen
- Haustüren und Tore gehen auf
- Fertige Map mit „In LS25 übernehmen“ in den Mods-Ordner legen

Diese Funktionen sind im Spiel noch nicht getestet.

## Map ins Spiel bringen

Im Projekt auf „In LS25 übernehmen“ klicken. Das Programm öffnet jede Datei mit eigenen Häusern oder Fahrspuren im GIANTS Editor, speichert sie und legt die fertige Map in den Mods-Ordner. Der Editor geht dabei viele Male auf und zu, das kann dauern. Solange den Editor nicht selbst bedienen, außer er fragt etwas.

Dafür muss der kostenlose GIANTS Editor 10 installiert sein ([gdn.giants-software.com](https://gdn.giants-software.com)). Nach der Installation einmal starten und den Ordner von LS25 einstellen.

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
- Bayerische Vermessungsverwaltung, CC BY 4.0: Luftbild DOP20 auf den Dächern, Oberflächenmodell DOM20 für Kamine
- Panoramax, Lizenz und Urheber stehen am Foto: Straßenfotos im Haus-Editor, nur zur Ansicht
- Luftbilder und Geodaten der Länder: Nordrhein-Westfalen: Geobasis NRW, dl-de/zero-2-0; Niedersachsen: LGLN, CC BY 4.0; Rheinland-Pfalz: GeoBasis-DE / LVermGeoRP, dl-de/by-2-0, www.lvermgeo.rlp.de; Sachsen: GeoSN, dl-de/by-2-0; Brandenburg: GeoBasis-DE/LGB, dl-de/by-2-0; Berlin: Geoportal Berlin, dl-de/zero-2-0; Luftbild: GeoBasis-DE/LGB, dl-de/by-2-0; Mecklenburg-Vorpommern: GeoBasis-DE/M-V, CC BY 4.0; Baden-Württemberg: LGL, www.lgl-bw.de, dl-de/by-2-0; Hessen: Hessische Verwaltung für Bodenmanagement und Geoinformation; Thüringen: GDI-Th, CC BY 4.0; Sachsen-Anhalt: GeoBasis-DE / LVermGeo ST, dl-de/by-2-0; Schleswig-Holstein: GeoBasis-DE/LVermGeo SH, CC BY 4.0; Saarland: GeoBasis DE/LVGL-SL; Bremen: Landesamt GeoInformation Bremen, CC BY 4.0; Hamburg: Freie und Hansestadt Hamburg, Landesbetrieb Geoinformation und Vermessung, dl-de/by-2-0
- EOxCloudless 2016, CC BY 4.0: Satellitenbild in der Kartenansicht
- Bibliotheken: MapLibre GL JS (BSD-3-Clause), three.js (MIT), pywebview (BSD-3-Clause)
