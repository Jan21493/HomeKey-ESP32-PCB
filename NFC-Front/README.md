# Intercom Lower Front PCB mit NFC und Mikrofon (v0.5)

Front-Platine hinter der Glasscheibe (90x50 mm) im Metallgehaeuse: 13,56-MHz-PCB-Antenne, Kantenbeleuchtung, I2S-Mikrofon und Anschluss fuer rote/blaue Status-LED. Passend zur Hauptplatine dieses Repos (PN5321).

## Eckdaten
- Platine 128x58 mm, 2 Lagen, 1,6 mm; Spule und Lichtfenster mittig hinter dem Glas
- Antenne: Rechteckspule (ca. 1,4 uH, nur berechnet, Abgleich per NanoVNA), 2 Loetpads (3x3 mm) fuer Pigtail; C1 (0603, DNP) optional zum Abstimmen
- Ferritfolie 84x46 mm mit Aussparung fuer Pads/Kabel auf der Rueckseite (zum Metallgehaeuse), ueber die gesamte Spule
- Lichtfenster: Milchige PMMA 70,5x31 mm im Ausschnitt, darunter klare PMMA zur Lichtverteilung; die Dicke soll zur Platinendicke passen (1,6 mm Platine <-> PMMA entsprechend waehlen)
- Mikrofon U2 DMM-4026-B-I2S-R (PUI, I2S, LR=GND = linker Kanal, CONFIG=GND), C2 100 nF; Schallloch durch die Platine, in Frontplatte/Gehaeuse muss eine Oeffnung sein (liegt ca. 5 mm neben dem Glas)
- 8 weisse Seiten-LEDs D1-D8 (E6X0802CWAY1UDA, 4 je Schmalseite) mit Vorwiderstaenden R1-R8 (120R, 5 V), gemeinsam geschaltet ueber Q1 (AO3400A), R17 100R Gate, R18 10k Pulldown
- Rote LED 151033RS03000 (D9, R22 150R, Q3) und blaue LED 151033BS03000 (D10, R25 100R, Q2), 3 mm THT, 5 V werden extern ueber J3/J5 angeschlossen (Aussparungen "Red"/"Blue", 4,3 mm); Gate-Widerstaende 100R, Pulldowns 10k

## Stecker (JST PH, SMD, 2,0 mm, verpolsicher)
| Stecker | Typ | Belegung |
|---|---|---|
| J2 | B5B-PH-SM4-TB | 1 +5V (LEDs), 2 LED_RED, 3 LED_CTRL, 4 LED_BLUE, 5 GND |
| J4 | B8B-PH-SM4-TB | 1 +3V3 (Mikrofon), 2 GND, 3 I2S_SD, 4 GND, 5 I2S_SCK, 6 GND, 7 I2S_WS, 8 GND |
| J3 | B2B-PH-SM4-TB | rote LED: 1 Anode (ueber R22), 2 Kathode (Q3) |
| J5 | B2B-PH-SM4-TB | blaue LED: 1 Anode (ueber R25), 2 Kathode (Q2) |

LED-Netz (`*_S3`) und Mikrofon-Netz (`*_P4`) sind getrennt, damit PWM-Stoerungen nicht ins Mikrofon gelangen; beide muessen auf der Hauptplatine angeschlossen werden. GND-Pins in J4 schirmen die I2S-Leitungen ab.

## Hinweise / offen
- LED-Strom bei 5 V (4,75-5,05 V): weiss ca. 16 mA (11-20 mA), rot ca. 17 mA (14-20 mA), blau ca. 17 mA (11,5-22,5 mA); alle Widerstaende JLCPCB Basic (120R C22787, 150R C22808, 100R C22775)
- 5-V-Schiene muss die Hauptplatine liefern (zweiter TPS5430, R_FB2 3k3, ca. 4,9 V); `+5V` ersetzt das fruehere `+3.3V_S3`
- Hauptplatine (`NFC.kicad_sch`): Gegenstecker und freie GPIOs fuer LED_CTRL, LED_RED, LED_BLUE, I2S_SCK/WS/SD ergaenzen; J1 muss beide Antennenzweige fuehren (Schirm = GND passt nicht)
- Dateien: `NFC-Front.kicad_*` (KiCad 10), `Libraries/` (Mikrofon, Footprints), `Gerbers/`, `production/` (JLCPCB), `preview.png`
- Ungetestet; Spulenabgleich und Akustik (Schallloch) muessen am Aufbau geprueft werden
