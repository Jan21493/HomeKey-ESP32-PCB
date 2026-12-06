# Intercom Lower Front PCB mit NFC und Mikrofon (v0.5)

Front-Platine hinter der Glasscheibe (90x50 mm) im Metallgehaeuse: 13,56-MHz-PCB-Antenne, Kantenbeleuchtung, I2S-Mikrofon und Anschluss fuer rote/blaue Status-LED. Passend zur Hauptplatine dieses Repos (PN5321).

## Eckdaten
- Platine 128x58 mm, 2 Lagen, 1,6 mm; Spule und Lichtfenster mittig hinter dem Glas
- Antenne: Rechteckspule (ca. 1,4 uH, nur berechnet, Abgleich per NanoVNA), 2 Loetpads (3x3 mm) fuer Pigtail; C1 (0603, DNP) optional zum Abstimmen
- Ferritfolie 84x46 mm mit Aussparung fuer Pads/Kabel auf der Rueckseite (zum Metallgehaeuse), ueber die gesamte Spule
- Lichtfenster: Milchige PMMA 70,5x31 mm im Ausschnitt, darunter klare PMMA zur Lichtverteilung; die Dicke soll zur Platinendicke passen (1,6 mm Platine <-> PMMA entsprechend waehlen)
- Mikrofon U2 DMM-4026-B-I2S-R (PUI, I2S, LR=GND = linker Kanal, CONFIG=GND), C2 100 nF; Schallloch durch die Platine, in Frontplatte/Gehaeuse muss eine Oeffnung sein (liegt ca. 5 mm neben dem Glas)
- 8 weisse Seiten-LEDs D1-D8 (E6X0802CWAY1UDA, 4 je Schmalseite) mit Vorwiderstaenden R1-R8, gemeinsam geschaltet ueber Q1 (AO3400A), R17 100R Gate, R18 10k Pulldown
- Rote LED (D9, R22, Q3) und blaue LED (D10, R25, Q2) werden extern ueber J3/J5 angeschlossen (Aussparungen "Red"/"Blue", 4,3 mm); Gate-Widerstaende 100R, Pulldowns 10k

## Stecker (JST PH, SMD, 2,0 mm, verpolsicher)
| Stecker | Typ | Belegung |
|---|---|---|
| J2 | B5B-PH-SM4-TB | 1 +3V3 (LEDs), 2 LED_RED, 3 LED_CTRL, 4 LED_BLUE, 5 GND |
| J4 | B8B-PH-SM4-TB | 1 +3V3 (Mikrofon), 2 GND, 3 I2S_SD, 4 GND, 5 I2S_SCK, 6 GND, 7 I2S_WS, 8 GND |
| J3 | B2B-PH-SM4-TB | rote LED: 1 Anode (ueber R22), 2 Kathode (Q3) |
| J5 | B2B-PH-SM4-TB | blaue LED: 1 Anode (ueber R25), 2 Kathode (Q2) |

LED-Netz (`*_S3`) und Mikrofon-Netz (`*_P4`) sind getrennt, damit PWM-Stoerungen nicht ins Mikrofon gelangen; beide muessen auf der Hauptplatine angeschlossen werden. GND-Pins in J4 schirmen die I2S-Leitungen ab.

## Hinweise / offen
- LED-Strom: Vf der LEDs 3,0 V typ. (2,7-3,4 V), max. 20 mA; mit 22R an 3,3 V stark streuend. Empfehlung: LED-Versorgung auf 5 V und R1-R8 ca. 120R (bzw. Konstantstrom)
- Hauptplatine (`NFC.kicad_sch`): Gegenstecker und freie GPIOs fuer LED_CTRL, LED_RED, LED_BLUE, I2S_SCK/WS/SD ergaenzen; J1 muss beide Antennenzweige fuehren (Schirm = GND passt nicht)
- Dateien: `NFC-Front.kicad_*` (KiCad 10), `Libraries/` (Mikrofon, Footprints), `Gerbers/`, `production/` (JLCPCB), `preview.png`
- Ungetestet; Spulenabgleich und Akustik (Schallloch) muessen am Aufbau geprueft werden
