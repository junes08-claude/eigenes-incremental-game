# Pfandjäger

Ein 3D-Incremental-Game in der Ich-Perspektive: Du läufst als Pfandsammler durch eine Stadt, sammelst Flaschen und Dosen, bringst sie zum Pfandautomaten und baust dir nach und nach ein Recycling-Imperium auf.

**Spielen:** `pfand/index.html` im Browser öffnen (lädt Three.js von cdnjs, sonst keine Installation).

- Steuerung: ins Bild klicken, Maus = umschauen, WASD = laufen, Shift = rennen, Esc = Maus frei für den Shop. Am Handy: Joystick links, rechts wischen zum Umschauen.
- Ausrüstung in Stufen: Behälter (Plastiktüte → Eimer → Rucksack → … → Pfand-Zeppelin), Greifer (Hände → Greifzange → … → Traktorstrahl), Fortbewegung (Latschen → Fahrrad → Lastenrad → Golfwagen → Jetpack)
- Training-Upgrades, Helfer, Gebäude mit Einkommen pro Sekunde (Kiosk bis Orbital-Recycling)
- 8 Flaschensorten mit verschiedenem Wert, goldene Flaschen (25×), Sammlung
- Pfand-Verstärker: seltene Lichtstrahlen ab der Innenstadt, dauerhafter Bonus
- 5 Gebiete: Wohnviertel, Stadtpark, Innenstadt, Festival, Schrottplatz
- Rebirth ab 5.000 € pro Runde: Öko-Punkte für dauerhafte Upgrades
- Spielstand wird automatisch im Browser gespeichert

Balancing steht in den Tabellen `LINES`, `UPS`, `HUPS`, `BLD`, `ECO`, `AMPS`, `BTYPES`, `ZONES` und `QUESTS` im Script.
