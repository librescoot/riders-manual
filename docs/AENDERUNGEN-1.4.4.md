# Versionsabgleich: Stable 1.4.4

Die deutsche und englische Ausgabe beziehen sich auf das [Stable-Manifest v1.4.4](https://github.com/librescoot/librescoot/blob/ab9a5f109e9d3d634a64bf3a7d0a76b85ce7eaba/stable.env) und [Installer v1.4.10](https://github.com/librescoot/installer/tree/v1.4.10).

- Kapitel 4: Beim Entsperren direkt in Fahrbereitschaft bleibt die Sitzbank geschlossen, auch wenn automatisches Öffnen eingestellt ist ([vehicle-service v0.15.1](https://github.com/librescoot/vehicle-service/tree/v0.15.1)).
- Kapitel 7 und 10: Bei zwei angeschlossenen Fahrakkus kann der gesunde Akku neben einem tiefentladenen Akku den Roller versorgen. Ein leerer Lesewert löst B33 nicht mehr aus ([Akku-Freigabe](https://github.com/librescoot/battery-service/commit/a488f29), [Fehlerbehandlung](https://github.com/librescoot/battery-service/commit/b088283)).
- Kapitel 9: Wiederholung nach abgebrochenem Download, Rückkehr zur vorherigen Version nach wiederholt erfolglosem Start und Unterstützung kompakterer Pakete für künftige Updates ([Firmware-Release](https://github.com/librescoot/librescoot/releases/tag/v1.4.4)).

Die Bedienung von Navigation und Fahrtenbuch bleibt gleich. Die [Bildnachweise](../inputs/screenshots/README.md) nennen weiterhin die Version, mit der die Aufnahmen entstanden sind.
