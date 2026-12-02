# NFC-Antenne 13,56 MHz (Entwurf, ungetestet)

- 86x50 mm, 2 Lagen, ca. 1,6 Windungen, Spurbreite 0,8 mm, fuer Glas 90x50 mm
- Differentiell, zwei SMD-Pads (2x3 mm, 4 mm Mittenabstand) CENTER/SHIELD fuer Pigtail, direkt aufloeten; Klebezone (Silkscreen) rechts daneben, Kabel flach entlang der Kante, ohne Kabelbinder
- Ferritfolie auf der Rueckseite (Metallgehaeuse) erforderlich
- C1 (0603) optional zum Abstimmen, unbestueckt
- Induktivitaet nur grob berechnet (~1,4 uH); DRC und Abgleich per Messung (NanoVNA) stehen aus
- Schaltplan: pruefen, ob J1 beide TX-Zweige fuehrt (Schirm = GND wuerde nicht passen)
