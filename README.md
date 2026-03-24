# Tree Planter Script / Baumraster-Erstellung

Ein Python-Tool zur automatischen Erstellung von Baumrastern innerhalb definierter Formen. Das Programm ermöglicht die Platzierung von Bäumen verschiedener Kronendurchmesser in geometrischen Flächen mit interaktiver Vorschau und Anpassungsmöglichkeiten.

## Features

- **Unterstützte Dateiformate**:
  - Eingabe: DXF, Shapefile (.shp), SVG
  - Ausgabe: DXF, Shapefile (.shp), SVG

- **Flexible Baumkonfiguration**:
  - Beliebig viele unterschiedliche Kronendurchmesser
  - Prozentuale Verteilung der verschiedenen Baumgrößen
  - Individuelle Farbauswahl für jeden Durchmesser
  - Anpassbare Füllungsintensität

- **Platzierungsoptionen**:
  - Zufällige Verteilung
  - Cluster-Verteilung
  - Rasterbasierte Platzierung (bei einzelnem Durchmesser)
  - Kombinierte Varianten

- **Interaktive Vorschau**:
  - Echtzeit-Visualisierung der Baumplatzierung
  - Anpassung der Füllungsintensität via Slider
  - Bildschirmfüllende Vorschau

- **Batch-Verarbeitung**:
  - Verarbeitung mehrerer Dateien gleichzeitig
  - Automatische Generierung eindeutiger Dateinamen

## Voraussetzungen

### Python-Version
- Python 3.x

### Erforderliche Bibliotheken

```bash
pip install ezdxf numpy matplotlib shapely fiona pyproj svgpathtools
```

## Installation

1. Repository klonen:
```bash
git clone https://github.com/Jakende/tree-planter-script.git
cd tree-planter-script
```

2. Abhängigkeiten installieren:
```bash
pip install -r requirements.txt
```

## Verwendung

1. Programm starten:
```bash
python "Erstellung Baumraster_Mischung_Forma.py"
```

2. **Eingabeparameter festlegen**:
   - Kreisauflösung (Standard: 36)
   - Anzahl unterschiedlicher Kronendurchmesser
   - Für jeden Durchmesser:
     - Durchmesser in Metern
     - Prozentualer Anteil
     - Farbe (Hex-Code oder über Farbwähler)
   - Optional: Cluster-Einstellungen aktivieren
   - Variante wählen (zufällig, Cluster, oder beide)

3. **Ausgabeformate auswählen**:
   - Shapefile (.shp)
   - SVG Datei (.svg)
   - DXF Datei (.dxf)

4. **Eingabedateien auswählen**:
   - Eine oder mehrere Dateien im DXF-, Shapefile- oder SVG-Format

5. **Ausgabeverzeichnis wählen**

6. **Interaktive Anpassung**:
   - Füllungsintensität mit Slider anpassen (0.1 - 2.0)
   - Vorschau der Baumplatzierung prüfen
   - Mit "Bearbeitung abschließen" bestätigen

7. **Ausgabe**:
   - Automatische Generierung der gewählten Dateiformate
   - Eindeutige Dateinamen bei mehreren Varianten

## Funktionsweise

### Flächenberechnung
Das Programm berechnet die Fläche der eingegebenen Form mittels Shoelace-Formel und ermittelt die optimale Anzahl von Bäumen basierend auf:
- Gesamtfläche
- Kronendurchmesser
- Prozentuale Verteilung
- Füllungsintensität

### Baumplatzierung

#### Einzelner Durchmesser
Bei nur einem Baumdurchmesser wird ein regelmäßiges Raster verwendet:
- Mindestabstand zwischen Bäumen: 
  - Bei Durchmesser ≥ 3m: 1.3 × Durchmesser
  - Bei Durchmesser < 3m: 1.0 × Durchmesser

#### Mehrere Durchmesser
Bei mehreren Durchmessern erfolgt eine zufällige Platzierung mit Überlappungsprüfung:
- Größere Bäume werden zuerst platziert
- Mindestabstand: 0.3 × Radius zur Vermeidung von Überlappungen

### Koordinatensysteme
- Für Shapefiles wird das CRS (Coordinate Reference System) automatisch erkannt
- Für DXF-Dateien kann ein EPSG-Code angegeben werden
- SVG-Dateien können skaliert werden

## DXF-Ausgabestruktur

Die exportierten DXF-Dateien enthalten:
- Layer "Geometrie": Ursprüngliche Form
- Layer "Bäume_[Durchmesser]m": Baumkronen nach Durchmesser gruppiert
- True Color RGB-Werte für jeden Baum
- Einheiten in Metern

## Shapefile-Ausgabestruktur

Shapefiles enthalten Baum-Polygone (approximierte Kreise) mit folgenden Attributen:
- `id`: Eindeutige ID
- `radius`: Radius in Metern
- `diameter`: Durchmesser in Metern
- `color`: Farbe als Hex-Code

## Einschränkungen

- Maximale Anzahl Bäume pro Durchmesser: 100.000
- Vorschau beschränkt auf 1.000 Bäume (Performance)
- DWG-Dateien müssen vorher in DXF konvertiert werden

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz - siehe LICENSE Datei für Details.

## Autor

Jakob Endemann

## Mitwirken

Pull Requests sind willkommen! Für größere Änderungen öffne bitte zuerst ein Issue.

## Bekannte Probleme

- Bei sehr komplexen Formen kann die Berechnung einige Zeit in Anspruch nehmen
- Die SVG-Unterstützung ist experimentell und möglicherweise nicht mit allen SVG-Dateien kompatibel
