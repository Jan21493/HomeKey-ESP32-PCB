# HomeKey-NFC-Front (Entwurf v0.2, ungetestet)

Front-Platine hinter der Glasscheibe: 13,56-MHz-PCB-Antenne, Kantenbeleuchtung, I2S-Mikrofon, rote/blaue Status-LED.

- 130x60 mm, 2 Lagen; Glas 90x50 mm, Spule und Lichtfenster mittig; Spule ca. 1,4 uH (nur berechnet, Abgleich per NanoVNA offen)
- Antenne differentiell, SMD-Pads CENTER/SHIELD (Pigtail direkt anloeten); C1 (0603) optional zum Abstimmen, unbestueckt
- Ferritfolie auf der Rueckseite (Metallgehaeuse) erforderlich, ueber die gesamte Spule, ohne Knicke
- Lichtfenster in der Spulenmitte; kleine PMMA im Fenster, groessere PMMA innen aufgeklebt bis zu den LEDs
- 8 Side-View-LEDs 0603 (D1-D8, je 4 pro kurzer Seite) mit Vorwiderstaenden R1-R8 (100R Platzhalter), geschaltet ueber Q1 (SOT-23 N-MOSFET, z. B. 2N7002), R17 Gate 100R, R18 Pulldown 100k
- U2 ICS-43434 (I2S-Mikrofon) mit Schallloch zur Glasseite, C2 100 nF; Glas/Gehaeuse braucht dort eine Oeffnung oder Dichtung
- D9 rot (R19 330R) und D10 blau (R20 100R), Glasseite, direkt per GPIO
- J2: JST PH B8B-PH-SM4-TB (SMD, 2,0 mm, 8-polig): 1 3V3, 2 GND, 3 LED_CTRL, 4 I2S_BCLK, 5 I2S_WS, 6 I2S_SD, 7 LED_RED, 8 LED_BLUE
- `NFC-Front.kicad_sch`: Schaltplan als Dokumentation; die Platine ist per Skript erzeugt und nicht ueber Footprints mit dem Schaltplan verknuepft
- Hauptplatine (`NFC.kicad_sch`): Gegenstecker und freie GPIOs fuer BCLK/WS/SD/LED_CTRL/RED/BLUE ergaenzen; J1 muss beide TX-Zweige fuehren (Schirm = GND passt nicht)
- Footprints vereinfacht: LED-Abstrahlrichtung, Steckerhoehe und Mikrofon-Port pruefen
