# JLCPCB-Produktionsdaten (Leiterplatte + SMT-Bestückung)

| Datei | Wofür | Upload bei JLCPCB |
|---|---|---|
| `USB-LiDAR-VL53L9_gerber.zip` | Gerber (6 Lagen) + Excellon-Bohrdaten (PTH/NPTH) | „Add gerber file“ |
| `USB-LiDAR-VL53L9_BOM_JLCPCB.csv` | Stückliste mit LCSC-Teilenummern | PCB Assembly → „BOM“ |
| `USB-LiDAR-VL53L9_CPL_JLCPCB.csv` | Bestückungsdaten (Pick & Place), oben und unten | PCB Assembly → „CPL“ |

Erzeugt am 2026-12-04 aus `pcb/USB-LiDAR-VL53L9.kicad_pcb`. Die Gerber-Dateien sind die der KiCad Fabrication
Toolkit-Ausgabe (`../USB-LiDAR-VL53L9_gerber.zip`); seit ihrer Erzeugung wurde am Layout nur ein 3D-Modellpfad
geändert. Die CPL stimmt Bauteil für Bauteil mit `../positions.csv` überein (Ursprung = Aux-Origin 150/100 mm).

## Bestelloptionen Leiterplatte

| Parameter | Wert |
|---|---|
| Lagen | 6 |
| Abmessungen | 34,0 × 30,2 mm |
| Dicke | 1,6 mm |
| Kleinste Leiterbahn | 0,1537 mm (≈ 6 mil, USB-Differenzialpaar) |
| Vias | 0,3 mm Bohrung / 0,6 mm Ring, nur Durchkontaktierungen (keine Blind/Buried) |
| Oberfläche | ENIG empfohlen (LGA-Gehäuse VL53L9CX und LSM6DSV, QFN) |
| Impedanzkontrolle | Ja, falls das USB-Paar auf 90 Ω ausgelegt ist: JLC-6-Lagen-Stackup wählen, mit dem die Bahnbreite berechnet wurde |
| Lötstopp / Bestückungsdruck | nach Wunsch |

## Bestelloptionen Bestückung

- **Standard PCBA**, **beide Seiten** bestücken: 40 Bauteile oben, 28 unten. Economic-Bestückung ist nicht möglich
  (beidseitig; zudem sind LSM6DSV16BX und VL53L9CX als „standard only“ gelistet).
- Nicht bestückt (bewusst nicht in BOM/CPL): J3 (Programmierstecker, DNP) und TP1, TP2, TP9 (Testpads).

## Bitte vor der Bestellung prüfen

**Verfügbarkeit (Lagerstand JLCPCB am 2026-12-04):**

| Ref | Teil | LCSC | Lager | Hinweis |
|---|---|---|---|---|
| U1 | VL53L9CXV0VE/1 | C52174842 | 7 | ~90 $/Stück; reicht für höchstens 7 Boards, ggf. über „Pre-order“/Global Sourcing nachbestellen |
| J1 | USB4106-GF-A | C55143539 | 0 | Pre-order nötig, oder Alternative mit gleichem Land Pattern (s. u.) |
| U4 | TLV73312PDBVR (TI) | C473364 | 1 | Pin-kompatible Alternative: TPTLV73312PDBVR (TECH PUBLIC, C2940627, 413 Stück) |
| C36 | C0805C472KDRACTU (4,7 nF/1 kV) | C2171183 | 46 | reicht für Kleinserien |
| U2 | STM32C552KEU6 | C53358590 | 71 | |
| U3 | LSM6DSV16BXTR | C5267394 | 85 | |

**Alternativen für J1 (gleiches 16-Pin-Land-Pattern: Schirmlaschen ±4,32 mm, Haltestifte ±2,89 mm):**

| Teil | LCSC | Lager | Preis (1 Stk.) |
|---|---|---|---|
| GCT USB4105-GF-A | C3020560 | 1 684 | 1,02 $ |
| HRO TYPE-C-31-M-12 | C165948 | 367 230 | 0,19 $ |

Vor dem Tausch Gehäusemaße und Überstand an der Platinenkante mit dem Datenblatt abgleichen.

**Ersetzte Herstellerteilenummern** (gleiches Bauteil, andere Bestellnummer):

- R23: RC0603FR-**13**1ML → RC0603FR-**07**1ML (nur andere Rollengröße).
- Y1: TSX-3225 16.0000MF09Z-AC0 ist bei JLCPCB nicht gelistet → Epson X1E0000210019 (TSX-3225, 16 MHz, 9 pF, ±10 ppm).
- U10: USBLC6-2SC6 original von ST (C7519) gewählt; günstigere Zweitquellen gibt es (z. B. UMW C2687116).

**Rotation / Lage in JLCPCBs Bestückungsvorschau:** Die Drehwinkel kommen aus KiCad (Footprint-Nullage nach IPC);
nur U10 (SOT-23-6) hat, wie im Fabrication Toolkit, die bekannte +180°-Korrektur. Bei den Bauteilen mit
eigenen Footprints (U1, U2, U3, U4–U8, U12–U14, J1) die Pin-1-Lage in der Vorschau von JLCPCB kontrollieren und
dort ggf. drehen. Bei J1 liegt der Footprint-Ursprung 1,14 mm neben der Mitte der Pads; in der Vorschau
ebenfalls kontrollieren.

## Neu erzeugen

Jedes bestückte Symbol im Schaltplan und jeder Footprint im PCB hat ein Feld `LCSC` mit der Nummer aus dieser BOM.
Das KiCad Fabrication Toolkit übernimmt es beim nächsten Export automatisch in die Spalte „LCSC Part #“.
