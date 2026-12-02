# NFC-Antenne 13,56 MHz (Entwurf, ungetestet)

- 110x50 mm, 2 Lagen, ca. 1,6 Windungen, Spurbreite 0,8 mm, fuer Glas 90x50 mm
- Differentiell, zwei SMD-Pads (2x3 mm, 4 mm Mittenabstand) CENTER/SHIELD fuer Pigtail, direkt aufloeten; Klebezone (Silkscreen) rechts daneben, Kabel flach entlang der Kante, ohne Kabelbinder
- Ferritfolie auf der Rueckseite (Metallgehaeuse) erforderlich
- C1 (0603) optional zum Abstimmen, unbestueckt
- Induktivitaet nur grob berechnet (~1,4 uH); DRC und Abgleich per Messung (NanoVNA) stehen aus
- Schaltplan: pruefen, ob J1 beide TX-Zweige fuehrt (Schirm = GND wuerde nicht passen)

- Lichtfenster 50x28 mm (Radius 1 mm) in der Spulenmitte; kleine PMMA (2-2,5 mm) darin, dahinter ein PMMA-Streifen (ca. 94x33 mm, 0,5-0,8 mm) bis zu den LEDs
- 6 Side-View-LEDs 0603 (D1-D6, je 3 pro Platinenende bei x=+-48 mm) mit je einem Vorwiderstand R1-R6 (0603, 100R Platzhalter, je nach LED/Strom anpassen); Versorgung ueber J2 (JST SH SM02B-SRSS-TB, 1,0 mm, SMD, Pin 1 = +3V3 ueber Transistor, Pin 2 = GND/Kathode) an der rechten kurzen Seite (oben rechts), Kabel zeigt nach +x
- LED-Strom: ESP32-GPIO nur bis ca. 10-12 mA; bei mehreren LEDs N-MOSFET/NPN-Transistor auf der Hauptplatine (Schaltplan erweitern)
- Ferrit (84x46) durchgehend; Ausschnitte nur fuer Kabel-Pads und LED-Pads (Cmts.User)
