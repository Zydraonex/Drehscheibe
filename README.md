# Lok-Drehscheibe

3D-druckbare Lok-Drehscheibe für Duplo-kompatible Spielzeugeisenbahnen, konstruiert in FreeCAD.
Eine quadratische Grundplatte mit acht Gleisabgängen und einem eingelassenen Drehteller, der mit einem Stift in acht Positionen eingerastet wird.

![Übersicht der Bauteile](images/overview.png)

## Bauteile

| Teil | Datei | Abmessungen (B × T × H) | Beschreibung |
|------|-------|-------------------------|--------------|
| ![](images/Drehscheibe_Unten.png) | `Drehscheibe_Unten` | 314,6 × 314,6 × 15,9 mm | **Grundplatte**: Duplo-Noppen an den Ecken, 8 Gleisanschlüsse mit Puzzle-Verbindern und eine runde Vertiefung (Ø 250 mm) für den Drehteller. Mittelloch als Drehachse, 8 Rastlöcher im Abstand von 45°. |
| ![](images/Drehscheibe_Innen.png) | `Drehscheibe_Innen` | Ø 249,6 × 15,9 mm | **Drehteller**: trägt das durchgehende Gleis und Duplo-Noppen. Der Zapfen an der Unterseite (Ø ≈ 100 mm) führt den Teller im Mittelloch der Grundplatte. Ein Loch für den Arretierstift. |
| ![](images/Drehscheibe_Stift.png) | `Drehscheibe_Stift` | Ø 14 × 9 mm | **Arretierstift**: wird durch den Drehteller in eines der Rastlöcher der Grundplatte gesteckt und hält den Teller in Position. |

## Dateien

| Endung | Inhalt |
|--------|--------|
| `*.FCStd` | FreeCAD-Quelldateien (`Drehscheibe_Unten` mit vollständigem PartDesign-Verlauf; `Innen` und `Stift` als Volumenkörper) |
| `*.stl` | Exportierte Netze für den Slicer |
| `LokDrehscheibe.3mf` | Druckprojekt |
| `Drehscheibe_Unten.3mf` | Druckprojekt nur für die Grundplatte |
| `images/` | Aus FreeCAD erzeugte Ansichten (Übersicht, Explosionsansicht, Einzelteile, Draufsicht) |

## Zusammenbau

![Explosionsansicht](images/exploded.png)

1. Den Drehteller (`Drehscheibe_Innen`) mit dem Zapfen nach unten in die Vertiefung der Grundplatte (`Drehscheibe_Unten`) setzen.
2. Den Teller drehen, bis das Gleis mit dem gewünschten Abgang fluchtet.
3. Den Stift (`Drehscheibe_Stift`) durch das Loch im Teller in das darunterliegende Rastloch stecken.

![Draufsicht, zusammengebaut](images/assembly_top.png)

## Hinweise

- In den FreeCAD-Dateien sind die Teile so modelliert, wie sie zusammengebaut liegen, aber auf dem Kopf (Noppen zeigen nach −Z). Die Bilder zeigen sie umgedreht, also so, wie sie benutzt werden.
- Die Einzelbilder sind nicht maßstäblich. Die Größen stehen in der Tabelle oben.

## Lizenz

© 2026 Timo Klein

Konstruktion (FCStd, STL, 3MF), Bilder und Dokumentation stehen unter der Lizenz [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.de), siehe [`LICENSE`](LICENSE).

Du darfst das Projekt nachbauen, verändern und weitergeben, **aber nicht kommerziell nutzen**. Dazu gehört auch, dass du keine gedruckten Teile oder fertigen Drehscheiben verkaufen darfst. Bei jeder Weitergabe musst du den Urheber nennen, zum Beispiel so:

> Lok-Drehscheibe von Timo Klein, CC BY-NC 4.0, mit Link auf dieses Projekt

Bei geänderten Versionen musst du angeben, dass sie verändert wurden. Für eine kommerzielle Nutzung frag bitte beim Autor nach.

**Kontakt:** [info@etechnik-klein.de](mailto:info@etechnik-klein.de)
