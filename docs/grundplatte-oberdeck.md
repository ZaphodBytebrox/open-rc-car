# Grundplatte und Oberdeck

- **Anforderungen:** `docs/anforderungen/grundplatte-oberdeck.md` (Kürzel CHA, Fassung 3)
- **Fusion:** Projekt „open-rc-car“, Design „open-rc-car-grundplatte“, **Version 15** (Einsatzbohrung der Akkuanschläge 4,1 mm nach der Passungsprobe ES, siehe [Einsatzbohrung nach Passungsprobe](#einsatzbohrung-nach-passungsprobe-es-version-15)), abgeleitet von „open-rc-car-skelett“ **v21** (Fassung 3, Abgleich mit den Messwerten des Bausatzes, siehe [Fassung 3](#fassung-3-abgleich-mit-skelett-v21)). Ältere Stände: Version 14 Fassung 3 nach Review 1, Version 13 Fassung 3 vor Review 1, Version 8 Zwischenstand des Neuaufbaus, Version 9 vor Review 1, Version 10 nach Review 1, Version 11 mit Fügespiel, Version 12 mit Überstand 20 mm (Änderung 2026-11-13, abgeleitet von Skelett v12).
- **Exporte (aus Version 15):** `cad/fusion/chassis-grundplatte-oberdeck.f3d`, `cad/step/chassis-grundplatte-oberdeck.step` (8 Druckkörper), STL der vier Akkuanschläge `print/stl/chassis-akkuanschlag-*.stl` neu. Unverändert: `cad/step/chassis-grundplatte-alu.step` (1 Körper, aus Version 13), STL Grundplatte vorne (Version 13), Grundplatte hinten, Oberdeck und Mittelstütze (Version 12); ihre Geometrie hat sich nicht geändert.
- **Stand:** 2026-12-31

Die Grundplatte trägt alle Baugruppen und legt deren **Lochbilder** fest (Schnittstellenblatt unten). Für den Druck ist sie zweiteilig mit Stoß in der Fahrzeugmitte, für die spätere Alufräsung einteilig. Das Oberdeck läuft mittig längs über der Kardanwelle und liegt auf beiden Achsgetrieben und auf einer neuen **Mittelstütze** auf. Vier Anschläge legen den Akku fest. Vorne und hinten ist die Platte über die Getriebe hinaus verlängert (Rammschutz, Karosseriehalter). Neben den Getrieben sind die Fußflächen der **Querlenkerböcke** reserviert, neben dem Servo die der **Lagerböcke des Lenkhebelsystems**.

![Grundplatte, Oberdeck, Mittelstütze und Anschläge](images/grundplatte-iso.png)

*Von rechts oben, hinten ist links unten. Blau: Grundplatte hinten, orange: Grundplatte vorne (im Stoß oben), schwarz: Oberdeck, violett: Mittelstütze, grün: Akkuanschläge, magenta: reservierte Fußflächen der Querlenkerböcke und Lenkhebel-Lagerböcke (kein Bauteil).*

![Von oben](images/grundplatte-oben.png)

*Von oben, vorne ist rechts, links ist oben.*

![Von unten](images/grundplatte-unten.png)

*Von unten (vorne ist rechts, die rechte Fahrzeugseite mit dem Raster ist oben). Alle Bohrungen mit 90°-Senkung. Die Senkungen der 15 Stoßbohrungen liegen im hinteren Teil (blau, untere Lage).*

![Mit Skelett](images/grundplatte-skelett-iso.png)

*Mit den Hüllkörpern von Skelett v21 (ohne Räder, Radräume, Wellenräume und Akku-Entnahmeweg), Version 13, hinten ist links unten. Magenta: reservierte Fußflächen.*

![Fassung 3: Bereich vorne mit Skelett v21](images/grundplatte-fassung3-vorne.png)

*Fassung 3, von oben, Ausschnitt X ≈ −95…175 (vorne ist rechts, links ist oben; ohne Oberdeck). Servo (dunkelblau, rechts neben der Kardanwelle) mit dem neuen Servohalter-Lochbild: 2 Löcher hinter dem Servo, 2 rechts daneben zwischen Servo und UBEC. Der vordere Akkuanschlag (grün) steht rechts neben dem XT60 (rot, vor dem Akku).*

## Einsatzbohrung Mittelstütze nach Passungsprobe EW (Version 16)

Nutzerangabe 2026-12-31: Die Probe EW (Gewindeeinsatz waagerecht, ruthex RX-M3x5.7, PETG) ergibt dasselbe Maß wie die Probe ES: **4,1 mm**. `gp_ms_einsatz_d` 4,0 → **4,1 mm**. Damit haben alle 16 Einsatzbohrungen der Grundplatten-Baugruppe (Akkuanschläge 10, Mittelstütze 6) Ø 4,1. `gp_ende_einsatz_d` bleibt fest 4 mm (Lochreihe X ±169,35).

**Gemessen in Version 16** (Prüfskript über die Zylinderflächen der Mittelstütze):
- 6 Einsatzbohrungen Ø 4,100 mm (vorher 4,000), Volumen 13 888,28 → 13 865,4 mm³ (−22,9 mm³ = 6 × π/4 × (4,1² − 4,0²) × 6 mm).
- Wand um die Einsätze min. **2,000 mm** (untere 4 Löcher), 2,950 mm (obere 2 Löcher); Soll ≥ 1,2 (MECH-CHA-013).
- Zeitleiste: 85 Elemente, ohne Fehler und Warnungen. Alle anderen Körper unverändert (der Parameter wirkt nur auf die 6 Bohrungen der Mittelstütze).
- STL: 0 offene Kanten, 13 869,1 mm³ (Tessellierung), 30 × 20 × 55,2 mm. STEP: 8 Körper, 16 Zylinder r 2,05.
- Masse PETG (100 % Füllung): 17,6 g wie bisher.

## Einsatzbohrung nach Passungsprobe ES (Version 15)

Nutzerentscheidung 2026-12-31: Die Probe ES (`docs/passungsproben.md`) mit dem Einsatz ruthex RX-M3x5.7 in PETG ergab: Ø 3,8 und 3,9 gehen nicht, 4,0 setzt bündig und gerade, gewählt wird **4,1 mm** (weniger Wulst und Druck auf die dünne Wand).

| Parameter | vorher | jetzt | betrifft |
|---|---|---|---|
| `akku_einsatz_d` | 4 mm | **4.1 mm** | Bohrung der 10 Einsätze in den vier Akkuanschlägen (senkrecht gedruckt, Probe ES) |
| `gp_ms_einsatz_d` (neu) | (`akku_einsatz_d`) | **4 mm**, vorläufig (seit Version 16: 4,1 mm) | 6 Einsätze der Mittelstütze. Sie liegt beim Druck auf der Seite, ihre Löcher liegen also waagerecht: Wert kommt aus der Probe **EW**, bis dahin 4,0 mm |
| `gp_ende_einsatz_d` (neu) | (`akku_einsatz_d`) | **4 mm**, fest | Einsatz im Rammschutz-Träger für den Mindestabstand der Lochreihe zur Dämpferbrücke (`gp_ende_db_abstand`). Fest, damit die Lochreihe bei X ±169,35 bleibt: mit 4,1 wäre sie um 0,025 mm gewandert, und die schon gedruckten Plattenhälften hätten nicht mehr dem Modell entsprochen. Der Träger selbst bekommt seinen Wert (`kr_einsatz_d`) im Folge-PR aus der Probe EW; dort `kr_gp_ende_db_abstand` an einen festen Wert 4 mm koppeln, sonst wandert die Kopie der Lochreihe im Karosseriehalter mit (Review 1) |

**Gemessen in Version 15** (Prüfskript über die Zylinderflächen):
- Akkuanschläge: alle 10 Einsatzbohrungen Ø 4,100 × 6,00 mm, Wand um den Einsatz min. **1,950 mm** (vorher 2,0; Soll ≥ 1,2). Volumen links/rechts je 4 479,63 mm³, vorne 1 160,37 mm³, hinten 1 397,48 mm³.
- Mittelstütze: 6 Einsatzbohrungen weiter Ø 4,000, Volumen 13 888,28 mm³ wie bisher.
- Grundplatte hinten 78 252,06 mm³, vorne 77 889,545 mm³, Alu 156 256,804 mm³, 107 Bohrungen Ø 3,2: **unverändert**. `gp_ende_loch_x` = 169,35 mm, `gp_ende_db_abstand` = 4,20 mm, Reserve 2,65 mm wie bisher.
- Zeitleiste: 85 Elemente, ohne Fehler und Warnungen.
- STL der Anschläge: 0 offene Kanten, STL-Volumen gleich dem Modell (vorne 1 160,3, hinten 1 397,4, links/rechts je 4 479,3 mm³).

Ergebnis der Probe MS (M3-Durchgang senkrecht, PETG): Stufe 3,1 passt. `gp_bohrung` bleibt trotzdem **3,2 mm** (Nutzerentscheidung 2026-12-31): Die Senkung zentriert die Schraube, das zusätzliche Spiel schadet bei Durchgangslöchern nicht, und Druck- und Aluvariante behalten dasselbe Lochbild. Die Plattenhälften sind mit 3,2 schon gedruckt.

## Fassung 3: Abgleich mit Skelett v21

Nutzerentscheidungen 2026-12-28 (siehe Anforderungsdokument): Der Servo kommt an die Lage aus Skelett v21 (X 38,6…78,9 / Y −27,9…−7,8), die Lochbilder der fertigen Baugruppen bleiben, wo sie sind. Ausnahmen: das Servohalter-Lochbild (folgt dem Servo) und der vordere Akkuanschlag (rechts neben das XT60, weil das XT60 am alten Ort liegt).

**Ableitung (MECH-CHA-023):** Die Referenz der Ableitung zeigt jetzt auf Skelett **v21**. Dafür hat `Document.updateAllReferences()` gereicht: Die 151 weiter vorhandenen abgeleiteten Parameter bleiben verknüpft, 43 neue Favoriten des Skeletts sind dazugekommen und 4 entfallen (jetzt 194 `*_Ref`, alle Werte = v21). Kein Parameter heißt `*_Ref1`, kein Ausdruck musste umgeschrieben werden. Das Zeitleisten-Element heißt jetzt „Abgeleitet von open-rc-car-skelett“, `DeriveFeature.documentReference` zeigt Version 21. Zeitleiste: 85 Elemente, **ohne Fehler und Warnungen**. Gespeichert als Version 13. Entfallen sind im Skelett `daempfer_augen`, `rk_serie_luft`, `daempfer_feder_h` und `daempfer_feder_v`; die Grundplatte nutzte keinen davon.

Geänderte abgeleitete Parameter v12 → v21 (58, Werte in mm, wenn nicht anders angegeben):

`rad_durchmesser` 82,00 → 83,00; `rad_breite` 41,00 → 39,00; `rad_z` 41,00 → 41,50; `getriebe_b` 49,72 → 37,20; `getriebe_eingang` 49,00 → 68,40; `getriebe_l` 48,00 → 51,90; `diff_abtrieb_y` 31,86 → 27,44; `rk_l` 25,00 → 13,00; `antriebswelle_h_l` 60,00 → 58,50; `antriebswelle_v_l` 60,00 → 58,50; `antriebswelle_d` 14,00 → 9,00; `radachse_d` 20,60 → 17,00; `daempfer_d` 20,50 → 18,00; `daempfer_l` 88,50 → 102,00; `servo_x` 77,35 → 58,75; `servo_y` −22,10 → −17,85; `regler_x` 5,25 → −7,85; `ubec_x` 58,00 → 44,90; `empf_x` −51,00 → −64,10; `xt60_y` 29,00 → 36,60; `platte_mitte_hinten` −109,00 → −105,10; `platte_schmal_rechts` 32,20 → 27,95; `antrieb_dz` 15,60 → 15,10; `antriebswelle_h_y` 89,80 → 83,96; `antriebswelle_v_y` 89,80 → 83,96; `antriebswelle_h_winkel` 15,07 → 14,96°; `antriebswelle_v_winkel` 15,07 → 14,96°; `antriebswelle_h_winkel_aus` 27,03 → 29,45°; `antriebswelle_h_winkel_ein` −7,41 → −12,07°; `antriebswelle_v_winkel_aus` 27,03 → 27,23°; `antriebswelle_v_winkel_ein` −7,41 → −8,09°; `lenkgelenk_versatz` 1,30 → −4,54; `antriebswelle_v_gier` 2,00 → 2,22°; `radachse_h_spiel` −0,0035 → 0,00; `radachse_v_spiel` −0,0035 → −1,50; `hz_ebene` 20,00 → 6,00; `ritzel_x` −89,00 → −99,10; `motor_welle_reserve` −3,00 → 0,00; `abdeckung_x_hinten` −109,00 → −105,10; `abdeckung_x_vorne` −79,00 → −90,10; `rad_masse` 100 → 53 g; `rad_breite_v` 32,00 → 31,00; `gelenk_becher` 9,00 → 6,56; `gelenk_becher_d` 20,60 → 17,00; `getriebe_vor_achse` 24,00 → 27,90; `kardan_l` 168,00 → 140,00; `kardan_d` 14,00 → 8,80; `kardan_becher_l` 15,00 → 15,80; `kardan_becher_d` 20,00 → 11,50; `kardan_hinten_x` −84,00 → −64,60; `kardan_vorne_x` 84,00 → 64,60; `getriebe_v_l` 58,00 → 76,60; `diff_becher_l` 85,72 → 68,00; `rk_x_hinten` −109,00 → −105,10; `e2_frei` 10,00 → 18,70; `motor_flansch_x` −75,00 → −88,10; `daempfer_l_v` 63,60 → 76,00; `e2_mitnehmer_l` 8,00 → 11,60

**Was sich in der Grundplatte dadurch verschoben hätte und wie es gehalten ist (MECH-CHA-024):** Ausgewertet sind alle Benutzerparameter und alle Skizzenmaße mit Bezug auf einen geänderten Skelett-Parameter.

| Parameter | mit v21 ohne Gegenmaßnahme | Fassung 3 | Maßnahme |
|---|---|---|---|
| `gp_rechts_vorne_x` (volle Breite rechts, `raster_nx`) | 71,9 mm, Raster 14 statt 16 Spalten | **85,00 mm**, 16 Spalten | fest `85 mm` mit Kommentar (vorher `ubec_x + ubec_l/2 + 2,5 mm`) |
| `gp_mh_x` (Motorhalter) | −84,1 mm | **−71,00 mm** | `gp_mh_dx` 4 → **17,1 mm** (Lochreihe vor dem Motorflansch −88,1); bleibt an `motor_flansch_x` gebunden |
| `ms_y_innen` / `ms_y_mitte` (Mittelstütze) | −6,75 / −18,875 mm | **−11,00 / −21,00 mm** | `ms_y_innen` fest `-11 mm` (vorher aus `kardan_becher_d`, Becher jetzt Ø 11,5 statt 20) |
| `lk_x_rechts` / `gp_lk_ende_x` (Lagerbock Lenkhebel rechts) | 94,00 / 101,00 mm | **92,75 / 99,75 mm** | `lk_x_rechts` fest `92.75 mm` (vorher an der Dämpfer-Hülle) |
| `akku_anschlag_vorne_y` | 66,1 mm (Loch 70,6 außerhalb der Platte) | **10,10 mm** | Nutzerentscheidung: rechts neben dem XT60, `xt60_y − xt60_l/2 − 1 mm − akku_anschlag_vorne_l/2`, neuer Parameter `akku_anschlag_vorne_l` = 17 mm |
| `gp_sh_x_hinten`, `gp_sh_x_vorne`, `gp_sh_y_aussen`, Skizzenmaße `servo_y ± gp_sh_dy` | folgen dem Servo | 34,6 / 76,4 / **−32,7** mm | gewollt (MECH-CHA-025); `gp_sh_y_aussen` = `max(servo_y − servo_b/2 − 5 mm; ubec_y + ubec_b/2 + gp_rand)` (Nutzerentscheidung) |

Alle übrigen Lagen (Getriebe, Querlenkerböcke, Oberdeck, Akkuanschläge links/rechts/hinten, Bügelpfosten hinten, Rammschutz/Karosseriehalter, Fußflächen) hängen an Parametern, die sich von v12 nach v21 nicht geändert haben (`achse_x`, `platte_*`, `akku_*`, `xt60_x`/`xt60_b`, `teilung_*`, `antrieb_z`, `abdeckung_r`, `regler_y`/`regler_b`).

**Lochmitten Fassung 2 ↔ Fassung 3** (Prüfskript über alle senkrechten Zylinderflächen Ø 3,2 mm von `grundplatte-alu`, vorher an Version 12 und nachher an Version 13 ausgelesen, Rundung 0,001 mm):

| Lochbild | Anzahl | Fassung 2 (X / Y) | Fassung 3 (X / Y) | Abweichung |
|---|---|---|---|---|
| alle übrigen Lochbilder (Getriebe hinten/vorne, Querlenkerböcke 8 × 2, Lenkhebel 2 × 2, Motorhalter, Mittelstütze, Akkuanschläge links/rechts/hinten, Bügelpfosten hinten, Rammschutz, Karosseriehalter, Raster 48) | 101 | wie Schnittstellenblatt | identisch | **0,000 mm** |
| Servohalter | 4 | (53,2 / −27,1); (53,2 / −17,1); (85,0 / −37,2); (95,0 / −37,2) | (34,6 / −22,85); (34,6 / −12,85); (66,4 / −32,7); (76,4 / −32,7) | verlegt (MECH-CHA-025) |
| Akkuanschlag vorne | 2 | (74 / 54); (74 / 63) | (74 / 5,6); (74 / 14,6) | verlegt (Nutzerentscheidung) |
| **Summe** | **107** | | **107** | |

Ebenso unverändert (0,000 mm): die Einsatzlöcher in Oberdeck (6), Mittelstütze (6), Akkuanschlägen links/rechts/hinten, die Hüllquader und Volumen von Oberdeck, Mittelstütze, diesen Anschlägen und allen 10 Fußflächen sowie Hüllquader und Volumen beider Plattenhälften und der Aluvariante (156 256,804 mm³; die Löcher wandern nur).

<details><summary>Die 101 unveränderten Lochmitten (X / Y in mm)</summary>

(−169,35 / −22,00); (−169,35 / −8,00); (−169,35 / 8,00); (−169,35 / 22,00); (−152,00 / −18,00); (−152,00 / 18,00); (−151,00 / −39,50); (−151,00 / −30,50); (−151,00 / 30,50); (−151,00 / 39,50); (−115,00 / −39,50); (−115,00 / −30,50); (−115,00 / 30,50); (−115,00 / 39,50); (−114,00 / −18,00); (−114,00 / 18,00); (−84,00 / 30,50); (−84,00 / 39,50); (−74,00 / 30,50); (−74,00 / 39,50); (−71,00 / −40,50); (−71,00 / −28,50); (−71,00 / −16,50); (−70,00 / −69,00); (−70,00 / −59,00); (−70,00 / −49,00); (−60,00 / −69,00); (−60,00 / −59,00); (−60,00 / −49,00); (−50,00 / −69,00); (−50,00 / −59,00); (−50,00 / −49,00); (−40,00 / −69,00); (−40,00 / −59,00); (−40,00 / −49,00); (−30,00 / −69,00); (−30,00 / −59,00); (−30,00 / −49,00); (−20,00 / −69,00); (−20,00 / −59,00); (−20,00 / −49,00); (−20,00 / 7,00); (−20,00 / 63,00); (−10,00 / −69,00); (−10,00 / −59,00); (−10,00 / −49,00); (−10,00 / −26,00); (−10,00 / −16,00); (0,00 / −69,00); (0,00 / −59,00); (0,00 / −49,00); (0,00 / 7,00); (0,00 / 63,00); (10,00 / −69,00); (10,00 / −59,00); (10,00 / −49,00); (10,00 / −26,00); (10,00 / −16,00); (20,00 / −69,00); (20,00 / −59,00); (20,00 / −49,00); (20,00 / 7,00); (20,00 / 63,00); (30,00 / −69,00); (30,00 / −59,00); (30,00 / −49,00); (40,00 / −69,00); (40,00 / −59,00); (40,00 / −49,00); (50,00 / −69,00); (50,00 / −59,00); (50,00 / −49,00); (60,00 / −69,00); (60,00 / −59,00); (60,00 / −49,00); (70,00 / −69,00); (70,00 / −59,00); (70,00 / −49,00); (80,00 / −69,00); (80,00 / −59,00); (80,00 / −49,00); (92,75 / −55,50); (92,75 / −46,50); (94,50 / 30,50); (94,50 / 39,50); (114,00 / −18,00); (114,00 / 18,00); (115,00 / −39,50); (115,00 / −30,50); (115,00 / 30,50); (115,00 / 39,50); (151,00 / −39,50); (151,00 / −30,50); (151,00 / 30,50); (151,00 / 39,50); (152,00 / −18,00); (152,00 / 18,00); (169,35 / −22,00); (169,35 / −8,00); (169,35 / 8,00); (169,35 / 22,00)

</details>

**Druckteile (MECH-CHA-027):**

| Teil | Fassung 2 (Version 12) | Fassung 3 (Version 13) | STL |
|---|---|---|---|
| Grundplatte hinten | 78 252,06 mm³, 58 Bohrungen | gleich (Löcher, Hüllquader, Volumen identisch) | unverändert, bytegleich aus Version 12 |
| Grundplatte vorne | 77 889,545 mm³ | 77 889,545 mm³, 6 Löcher verlegt | **neu** (13 660 Dreiecke, STL-Volumen 77 905,1 mm³, 0 offene Kanten) |
| Akkuanschlag vorne | 8 × 20 × 10 mm, 1 405,11 mm³ (1,8 g) | 8 × 17 × 10 mm, 1 168,01 mm³ (1,5 g) | **neu** (2 100 Dreiecke, 1 167,9 mm³, 0 offene Kanten) |
| Oberdeck, Mittelstütze, Akkuanschläge links/rechts/hinten | | gleich | unverändert, bytegleich |

Die Prüfung „0 offene Kanten“ heißt: jede Dreieckskante kommt genau einmal in jeder Richtung vor (geschlossene, mannigfaltige Hülle). Die Aluvariante (`cad/step/chassis-grundplatte-alu.step`, 1 Körper) ist neu exportiert, weil die Löcher wandern.

## Ergebnis

| Teil | Komponente / Körper | Hüllquader X × Y × Z (mm) | Masse PETG, 100 % | Datei |
|---|---|---|---|---|
| Grundplatte hinten (Druck) | `chassis-grundplatte` / `grundplatte-hinten` | 191,8 × 144,0 × 4,0 (X −177…14,8) | 99,4 g | `print/stl/chassis-grundplatte-hinten.stl` |
| Grundplatte vorne (Druck) | `chassis-grundplatte` / `grundplatte-vorne` | 191,8 × 144,0 × 4,0 (X −14,8…177) | 98,9 g | `print/stl/chassis-grundplatte-vorne.stl` |
| Grundplatte Alu (einteilig) | `chassis-grundplatte` / `grundplatte-alu` | 354,0 × 144,0 × 4,0 | 421,9 g in Alu 6061 | `cad/step/chassis-grundplatte-alu.step` |
| Oberdeck | `chassis-oberdeck` / `oberdeck` | 244,0 × 41,0 × 3,0 | 20,7 g | `print/stl/chassis-oberdeck.stl` |
| Mittelstütze | `chassis-mittelstuetze` / `mittelstuetze` | 30,0 × 20,0 × 55,2 | 17,6 g | `print/stl/chassis-mittelstuetze.stl` |
| Akkuanschlag links | `chassis-akkuanschlag-links` | 60 × 8 × 10 | 5,7 g | `print/stl/chassis-akkuanschlag-links.stl` |
| Akkuanschlag rechts | `chassis-akkuanschlag-rechts` | 60 × 8 × 10 | 5,7 g | `print/stl/chassis-akkuanschlag-rechts.stl` |
| Akkuanschlag vorne (rechts neben dem XT60, seit Fassung 3) | `chassis-akkuanschlag-vorne` | 8 × 17 × 10 | 1,5 g | `print/stl/chassis-akkuanschlag-vorne.stl` |
| Akkuanschlag hinten | `chassis-akkuanschlag-hinten` | 8 × 20 × 10 | 1,8 g | `print/stl/chassis-akkuanschlag-hinten.stl` |
| **Summe Druck** | | | **251,3 g** (Soll ≤ 255 g, angehoben 2026-11-13; Fassung 2: 251,6 g) | |
| Reservierte Fußflächen (kein Bauteil) | `chassis-fussflaechen` (10 Quader) | siehe Schnittstellenblatt | – | nur im f3d |

Masse = Volumen aus Fusion × 1,27 g/cm³ (PETG). Das ist eine obere Grenze, weil mit 100 % Füllung gerechnet ist. In Prusament PC (ca. 1,20 g/cm³) sind es 237,5 g. Ohne die vier Erleichterungstaschen (MECH-CHA-019) wären es rund 258 g: **Die Taschen bleiben nötig.**

**MECH-CHA-017 (SOLL):** Die 2 × 5 mm längeren Plattenenden (je 5 × 92 × 4 mm) wiegen zusammen 4,7 g (vorher 247,0 g). Damit wäre das alte Soll ≤ 250 g um 1,6 g überschritten; nach Nutzerentscheidung 2026-11-13 gilt ≤ 255 g.

## Aufbau in Fusion

- **Ableitung:** Das Design übernimmt aus „open-rc-car-skelett“ (seit Fassung 3 **v21**, vorher v10/v12) alle Benutzerparameter (Favoriten, seit v21 194), die 8 Bezugsebenen und die 38 Hüllkörper- und Bewegungsraum-Komponenten. Der Skelett-Körper `chassis-grundplatte` wird nicht übernommen, die Grundplatte entsteht hier neu. Die alte Ableitung (Skelett v6, Layout der Fassung 1, siehe [Historie](#historie)) und alle Features und Parameter der Fassung 1 sind entfernt; die Ableitung wurde neu angelegt. Nach dem Parametertest zeigt die Referenz auf Skelett **v12** (maßgleich mit v10, `Document.documentReferences`: Version 12, aktuell). Der Name des Zeitleisten-Elements hieß bis Version 12 „Abgeleitet von open-rc-car-skelett v10“; seit dem Abgleich auf v21 (Fassung 3, `Document.updateAllReferences()`) heißt es „Abgeleitet von open-rc-car-skelett“.
- **Namen:** Abgeleitete Parameter heißen in Fusion `<name>_Ref`, z. B. `radstand_Ref`. In dieser Doku stehen sie ohne `_Ref`.
- **Ableitung aktualisieren (Erfahrung aus Fassung 1):** Nach einer Änderung das Skelett speichern und hier „Ableitung aktualisieren“ ausführen. Über die API aktualisiert `Document.updateAllReferences()` nur die Körper; erst `DeriveFeature.setSourceEntities(f.sourceEntities, [])` übernimmt auch die abgeleiteten Parameter, danach `Design.computeAll()`. Abgeleitete Parameter sind in diesem Design schreibgeschützt. In Fassung 3 (Skelett v12 → v21) hat `updateAllReferences()` dagegen auch die abgeleiteten Parameter übernommen (194 `*_Ref`, Werte geprüft); danach die Werte trotzdem kontrollieren.
- **Komponenten:** `chassis-grundplatte` (Körper `grundplatte-alu`, `grundplatte-hinten`, `grundplatte-vorne`), `chassis-oberdeck`, `chassis-mittelstuetze`, `chassis-akkuanschlag-links`, `-rechts`, `-vorne`, `-hinten` und `chassis-fussflaechen` (10 Quader, nur für die Kollisionsprüfung). Jede Komponente hat eine Beschreibung mit Druckausrichtung.
- **Druck- und Aluvariante aus einer Kontur:** Die Umrissskizze `umriss` wird zweimal extrudiert (`grundplatte-alu`, `grundplatte-druck`). Der Druckkörper wird an den Ebenen „Stoss hinten“ (X = `stoss_x1`), „Stoss vorne“ (X = `stoss_x2`) und „Stoss Mitte“ (Z = `stoss_z`) geteilt und zu `grundplatte-hinten` und `grundplatte-vorne` vereint. Danach setzen zwei Features „Fläche versetzen“ (`stoss-spiel-hinten`, `stoss-spiel-vorne`, Abstand `-stoss_spiel`) die Zungenenden der beiden Druckteile um das Fügespiel zurück; der Alu-Körper ist davon nicht betroffen. Bohrungen, Senkungen, Raster und Taschen schneiden mit **demselben** Feature alle drei Körper. Deshalb sind die Lochbilder von Druck und Alu identisch; reine Stoßbohrungen gibt es nicht mehr.
- **Parametrik:** Alle 27 Skizzen sind voll bestimmt, alle Maße in Skizzen und Features sind Ausdrücke aus Parametern. Koordinaten sind als Abstand zum Skizzenursprung mit `abs(…)` bemaßt; Löcher auf derselben Flucht sind mit „vertikal/horizontal ausrichten“ gekoppelt. Feste Werte sind nur die Verjüngung der Senkung (−45°, aus 90° Senkwinkel ISO 10642).
- **Elektronik-Raster:** eine Bohrung mit Senkung an (`raster_x0`, `raster_y0`), dazu ein Rechteckmuster `raster_nx` × `raster_ny` mit Abstand `raster_teilung`.
- **CAM:** Setup „grundplatte-alu von unten“ mit der 2D-Kontur „Kontur aussen Fraeser 3 mm“ (siehe [Fräsbarkeit](#fräsbarkeit-mech-cha-004-mech-cha-005)). Die nicht funktionierende Bohroperation der Fassung 1 ist entfernt (Phase 3).

## Umriss (MECH-CHA-002)

Der Umriss ist achsparallel mit Radius `gp_kantenradius` = 2 mm an allen senkrechten Kanten:

| Bereich | X (mm) | Y (mm) | Parameter |
|---|---|---|---|
| Ende hinten mit Verlängerung, Hinterachse | −177 … −90 | ±46 | `platte_x_hinten − gp_ueberstand`, `gp_mitte_hinten_x`, `gp_achse_y` |
| Mitte links (Akkuschacht verbreitert) | −90 … 82 | bis 70 | `gp_links_breit` = `platte_links + gp_zugabe_links`, `gp_links_vorne_x` |
| Mitte rechts (Elektronik) | −90 … 85 | bis −74 | `platte_rechts`, `gp_rechts_vorne_x` (seit Fassung 3 fest) |
| Absatz rechts (Lenkhebel-Lagerbock rechts) | 85 … 99,75 | bis −62 | `gp_rechts_lk`, `gp_lk_ende_x` (an `lk_x_rechts`) |
| Vorderachse und Ende vorne mit Verlängerung | 82 bzw. 99,75 … 177 | ±46 | `gp_ende_x` = `platte_x_vorne + gp_ueberstand` |

- **Verlängerung:** `gp_ueberstand` = **20 mm** (Nutzerentscheidung 2026-11-13, vorher 15 mm) vorne und hinten über die Getriebe-Hüllen (X ±157) hinaus. Gemessen: Hüllquader **354,00 × 144,00 × 4,00 mm** = 314 + 2 × 20 mm lang, Unterkante Z 25,00 mm.
- **Querlenkerböcke:** Die Plattenenden sind ±46 mm breit (Fußflächen bis ±43 mm + `gp_fuss_rand` 3 mm), statt ±24,9 mm wie die Getriebe-Hülle im Skelett.
- **Akkuschacht:** links bis Y 70 mm (Akku bis 58 + 1 mm Spiel + 8 mm Anschlag + 3 mm Rand), von X −90 bis 82 mm. Die linke Kante springt bei X 82 (`gp_links_vorne_x`, 4 mm vor dem Bereich des vorderen Anschlags X 70…78) auf Y 46 zurück, damit die Platte den Lenk-Bewegungsraum vorne links nicht erreicht; der Anschlag selbst steht seit Fassung 3 rechts neben dem XT60, die Kante ist unverändert. Die XT60-Hülle (X 69,5…89,5 / Y 19,6…53,6) ragt bei X 82…89,5 / Y 46…53,6 über diese Kante hinaus: keine Kollision, aber dort keine Auflage (Hinweis an „Elektronikhalter“, Review 1). Rechts endet die volle Breite (Y −74) bei X 85 mm; das war in Fassung 2 die Lage vor dem UBEC (Skelett v12). Seit Skelett v19 liegt der UBEC bei X 20,4…69,4, die Kante ist auf 85 mm festgehalten (MECH-CHA-024, Raster bleibt). Der Skelett-Umriss reichte dort bis X 89,5 mm und hielt nur 3,92 mm Abstand zum Radraum vorne rechts.
- **Abstand zu den Bewegungsräumen** (alle drei Körper, `measureMinimumDistance`, Version 13 gegen Skelett v21): Radräume min. **8,06 mm** (vorne rechts, am Absatz bei X 85; Soll ≥ 5; Fassung 2: 8,55 mm, das Rad ist jetzt Ø 83 statt 82), Radraum hinten rechts 10,98 mm, Wellenräume min. **10,41 mm** (hinten; Soll ≥ 3), vorne 11,54 mm. 0 Überschneidungen. Die Radräume des Skeletts enthalten vorne den Lenkeinschlag ±30°.
- **Verlängerung gegen die echten Achsen** (Version 12, in Fassung 3 geometrisch unverändert, Prüfkörper X ±172…±177, Y ±46, Z 25…29 in den Designs der Achsen, ohne Speichern): Vorderachse v8 in allen 9 Stellungen (ausgefedert/Konstruktionslage/eingefedert × voll links/geradeaus/voll rechts): Räder min. **26,13 mm**, Dämpfer 4,60 mm (ausgefedert), Querlenker 6,05 mm, Dämpferbrücke 9,71 mm. Hinterachse v14 in 3 Stellungen: Räder min. **33,90 mm**, Dämpferbrücke 9,71 mm, Dämpfer 10,12 mm, Querlenker 18,50 mm. 0 Überschneidungen.

## Stoß (MECH-CHA-003)

- Halbüberlappung von X = −15 bis +15 mm (`teilung_x` ± `teilung_ueberlappung`/2). Der hintere Teil hat im Stoß die untere Lage (Z 25…27), der vordere die obere (Z 27…29). Die Unterseite ist im Stoß flach.
- **Keine eigenen Stoßschrauben mit Muttern mehr:** Den Stoß klemmen die Schrauben, die ohnehin durch die Überlappung gehen, alle M3-Senkkopf × 8 von unten in Gewindeeinsätze. Nichts steht oben über, es gibt keine Mutter und kein freies Schraubenende (LiPo-Schutz unter dem Akku, Regler):
  - Mittelstütze: 4 × (±10 / −16 und −26)
  - Akkuanschlag links: mittleres Loch (0 / 63)
  - Akkuanschlag rechts: mittleres Loch (0 / 7)
  - **Summe 6 Schrauben durch beide Lagen** (Soll ≥ 6). Dazu kommen 9 Rasterbohrungen (X −10 / 0 / 10, Y −69 / −59 / −49), die mit den Adapterplatten der Elektronik ebenfalls klemmen.
- Querverteilung der Klemmpunkte (Y): Raster −69…−49, Mittelstütze −26/−16, Anschlag rechts 7, Anschlag links 63. Größte Lücke ohne Schraube: Y 7…63 mm (unter dem Akku, an beiden Enden geklemmt).
- **Die Akkuanschläge links und rechts sind tragend für den Stoß.** Ohne sie bleibt zwischen Mittelstütze (Y −16) und dem linken Plattenrand (Y 70) eine Lücke von über 80 mm ohne Schraube, und die 9 Rasterbohrungen im Stoß klemmen erst, wenn die Adapterplatten der Elektronik verschraubt sind. Die Anschläge deshalb immer montieren, auch wenn der Akku nicht eingesetzt ist (Prüfpunkt in der [Probemontage](#probemontage-mech-cha-015-vom-nutzer-auszufüllen)).
- **Fügespiel an den Stufen** (Review 1, Nutzerentscheidung 2026-10-31): `stoss_spiel` = **0,2 mm** an den beiden senkrechten Stufenflächen. Die Zungen sind um das Spiel kürzer: Die untere Zunge des hinteren Teils endet bei X 14,8 (Stufe des vorderen Teils bei 15,0), die obere Zunge des vorderen Teils bei X −14,8 (Stufe des hinteren Teils bei −15,0). Gemessen (`measureMinimumDistance` Zungenende ↔ Stufenfläche): **0,200 mm** je Stufe. Die waagerechte Anlagefläche bei Z 27 hat kein Spiel (Abstand 0,000 mm), Interferenz zwischen den Teilen 0. Die Aluvariante hat keinen Stoß und bleibt unverändert.
  - Weil das Raster (Takt 10 mm auf `teilung_x`), die Mittelstütze und die Anschläge Löcher genau 5 mm vor bzw. hinter den Stufen haben, sinkt der Randabstand der Löcher in den Zungen (X ±10) auf **4,80 mm** zum Zungenende. Das ist die Ausnahme in MECH-CHA-008 (≥ 4,8 mm an den Stoßstufen). Die Löcher neben den Stufen (X ±20) behalten 5,00 mm. Die Wand zwischen Senkung (Ø 6,9 mm, hinterer Teil) und Zungenende ist **1,35 mm** (≥ 1,2 mm). Das Raster bleibt durchgehend.
  - Bei 0,2 mm Spiel je Stufe kann der vordere Teil gegenüber dem hinteren höchstens 0,2 mm in X wandern; die Bohrungen Ø 3,2 mm für M3 haben selbst 0,2 mm Spiel, die Schrauben richten den Stoß also aus. Der Spalt (0,2 mm) bleibt an den Stufen auf Ober- und Unterseite sichtbar.

  ![Stoß von rechts mit Fügespiel](images/grundplatte-stoss-spiel.png)

  *Stoß von rechts (X nach rechts, Z nach oben), Ausschnitt X ≈ −19…19: blau hinterer Teil mit unterer Zunge, orange vorderer Teil mit oberer Zunge, links und rechts je 0,2 mm Spalt an den Stufen.*
- Druckteile mit Überlappung: je **191,8 × 144,0 mm** (≤ 250 × 250).
- Schraubenenden: Platte 4 mm + 4 mm im Einsatz, Ende bei Z 33 mm im Sackloch (Ø 4 × 6 mm, bis Z 35). Interferenz der Anschläge und der Mittelstütze mit allen Skelett-Körpern: 0.

## Befestigung an der Grundplatte (MECH-CHA-008)

- Jede Bohrung hat Ø 3,2 mm (`gp_bohrung`) und unten eine 90°-Senkung Ø 6,9 mm (`gp_senkung_d`, Tiefe 1,85 mm) für M3-Senkkopf ISO 10642 (dk max. 6,72 mm, Kopf bündig).
- Schraube von unten, Gewinde im aufgesetzten Teil (Druck: Gewindeeinsatz M3 kurz, Stückliste Pos. 30; Alu: geschnitten). Schraubenlänge für Einsätze M3 × 8. Die Unterseite hat keine vorstehenden Teile.
- Zweierlochbilder haben den Abstand `gp_paar_d` = 9 mm (Steg zwischen den Senkungen 2,1 mm).
- **Prüfskript** (Flächen der Körper ausgewertet):
  - `grundplatte-alu`: **107 Bohrungen** Ø 3,2 mm, 107 Kegel mit Halbwinkel 45,0°, Ø 6,9 mm an der Unterseite, Z 25,00…26,85, Achse senkrecht. Keine Bohrung ohne Senkung.
  - `grundplatte-hinten` 58, `grundplatte-vorne` 64 Bohrungen, vereint 107 = Alu; 15 davon in beiden Druckteilen (Stoß). Kegel: hinten 58, vorne 49, also jede Senkung genau einmal, im Stoß in der unteren Lage.
  - Randabstand Lochmitte ↔ Umriss und Taschen min. **5,00 mm** (Raster am rechten Rand); Lochreihe Rammschutz/Karosseriehalter ↔ Plattenende 7,65 mm (Version 12). Lochmitte ↔ Stoßstufe in den Druckteilen min. **4,80 mm** (Löcher X ±10 ↔ Zungenenden X ±14,8, Ausnahme MECH-CHA-008, Soll ≥ 4,8), Löcher X ±20 ↔ Stufen X ±15 5,00 mm. Wand Senkung ↔ Zungenende **1,35 mm** (Soll ≥ 1,2). Gerechnet in der Ebene über alle Kanten der Ober- und Unterseiten und der Stufenflächen (Version 11). **Fassung 3, neue Löcher** (Servohalter 4, Anschlag vorne 2; gemessen in Review 1 auf dieselbe Art): zum Umriss min. **27,61 mm** (Servohalter (76,4 / −32,7) ↔ Ecke des Absatzes rechts bei X 99,75 / Y −46), zur Stoßstufe X 15 im Druckteil vorne **19,60 mm** (Servohalter X 34,6); Anschlag vorne zum Umriss 32,87 mm (Kante vorne links bei Y 46).
  - Lochabstand Mitte–Mitte min. **8,56 mm** (Motorhalter (−71 / −40,5) ↔ Raster (−70 / −49)), Soll ≥ 8 mm.

## Schnittstellenblatt: Lochbilder (MECH-CHA-007)

Koordinaten im Fahrzeugsystem des Skeletts: X längs nach vorne, Y quer nach links, Ursprung Fahrzeugmitte zwischen den Achsen, Z vom Boden. Alle Bohrungen Ø 3,2 mm mit Senkung unten (MECH-CHA-008), alle von unten zugänglich. Alle Lochbilder gelten für Druck- und Aluvariante. Werte im Startzustand des Skeletts v21 (`radstand` 266 mm, `achse_x` 133 mm), Fassung 3. **Alle Lochbilder außer dem Raster sind vorläufig**; eine Änderung bedeutet einen Neudruck der betroffenen Plattenhälfte.

| Lochbild | Anzahl | Koordinaten X / Y (mm) | Parameter (X; Y) |
|---|---|---|---|
| Hinterachsgetriebe | 4 × M3 | (−152 / ±18); (−114 / ±18) | `-achse_x ∓ gp_getriebe_dx`; `±gp_getriebe_y` |
| Vorderachsgetriebe 4WD | 4 × M3 | (114 / ±18); (152 / ±18) | `achse_x ∓ gp_getriebe_dx`; `±gp_getriebe_y` |
| Querlenkerbock hinten, hinter der Achse | 2 × 2 × M3 | (−151 / 30,5; 39,5) und (−151 / −30,5; −39,5) | `-achse_x - ql_dx`; `±(ql_y ∓ gp_paar_d / 2)` |
| Querlenkerbock hinten, vor der Achse | 2 × 2 × M3 | (−115 / ±30,5; ±39,5) | `-achse_x + ql_dx`; wie oben |
| Querlenkerbock vorne, hinter der Achse | 2 × 2 × M3 | (115 / ±30,5; ±39,5) | `achse_x - ql_dx`; wie oben |
| Querlenkerbock vorne, vor der Achse | 2 × 2 × M3 | (151 / ±30,5; ±39,5) | `achse_x + ql_dx`; wie oben |
| Lagerbock Lenkhebel links | 2 × M3 | (94,5 / 30,5; 39,5) | `lk_x`; `lk_y_links ∓ gp_paar_d / 2` |
| Lagerbock Lenkhebel rechts | 2 × M3 | (92,75 / −46,5; −55,5) | `lk_x_rechts` (seit Fassung 3 fest); `-(lk_y_rechts ∓ gp_paar_d / 2)` |
| Servohalter (**Fassung 3**, Servo X 38,6…78,9 / Y −27,9…−7,8) | 4 × M3 | (34,6 / −22,85); (34,6 / −12,85); (66,4 / −32,7); (76,4 / −32,7) | `gp_sh_x_hinten`, `gp_sh_x_vorne - gp_sh_dx`, `gp_sh_x_vorne`; `servo_y ∓ gp_sh_dy`, `gp_sh_y_aussen` (max aus Servo + 5 mm und UBEC + `gp_rand`) |
| Motorhalter (trägt die Zahnradabdeckung) | 3 × M3 | (−71 / −40,5; −28,5; −16,5) | `gp_mh_x` = `motor_flansch_x + gp_mh_dx` (17,1); `motor_y`, `motor_y ± gp_mh_dy` |
| Rammschutz hinten / vorne | je 2 × M3 | (−169,35 / ±8); (169,35 / ±8) | `∓gp_ende_loch_x`; `±gp_ramm_y` |
| Karosseriehalter hinten / vorne | je 2 × M3 | (−169,35 / ±22); (169,35 / ±22) | wie Rammschutz; `±gp_karo_y` |
| Akkuanschlag links | 3 × M3 | (−20; 0; 20 / 63), mittleres im Stoß | `akku_anschlag_x ± akku_anschlag_dx`; `akku_anschlag_links_y` |
| Akkuanschlag rechts | 3 × M3 | (−20; 0; 20 / 7), mittleres im Stoß | wie links; `akku_anschlag_rechts_y` |
| Akkuanschlag vorne (**Fassung 3**: rechts neben dem XT60), später vorderer Akkubügel-Pfosten | 2 × M3 | (74 / 5,6; 14,6) | `akku_anschlag_vorne_x`; `akku_anschlag_vorne_y ∓ akku_anschlag_vh_dy` |
| Akkuanschlag hinten | 2 × M3 | (−74 / 30,5; 39,5) | `akku_anschlag_hinten_x`; `akku_anschlag_hinten_y ∓ akku_anschlag_vh_dy` |
| Akkubügel-Pfosten hinten | 2 × M3 | (−84 / 30,5; 39,5) | `akku_pfosten_x`; wie Anschlag hinten |
| Mittelstütze | 4 × M3 | (−10 / −16; −26); (10 / −16; −26), alle im Stoß | `ms_x ∓ ms_loch_dx`; `ms_y_mitte ∓ ms_loch_dy` |
| Elektronik-Raster | 48 × M3 | X −70…80 (16 Spalten), Y −69 / −59 / −49, Teilung 10 | `raster_x0`, `raster_nx` (abgeleitet aus `gp_rechts_vorne_x`), `raster_y0`, `raster_ny`, `raster_teilung` |
| **Summe** | **107** | | |

### Lochreihe Rammschutz und Karosseriehalter (Änderung 2026-11-13)

Die Umsetzung „Karosseriehalter und Rammschutz“ hat gemessen, dass die Lochachsen bei X ±164,5 nur 2,0 mm vor bzw. hinter den Dämpferbrücken liegen (Außenseite X ±162,5; vorne reicht das Mittelteil der Brücke bis Y ±22,36, hinten bis ±58,7). Ein Träger braucht um die Lochachse einen Gewindeeinsatz Ø 4 mm mit 1,2 mm Wand und 1 mm Luft zur Brücke, also **≥ 4,2 mm**. Nutzerentscheidung 2026-11-13: Überstand 20 mm und Lochreihe nach außen verlegen.

| Grenze | X (mm) | Parameter |
|---|---|---|
| Außenseite Dämpferbrücke | ±162,50 | `gp_db_x` (Kopie aus Vorder- und Hinterachse) |
| frühestens (Brücke + 4,2 mm) | ±166,70 | `gp_db_x + gp_ende_db_abstand` |
| **Lochreihe** | **±169,35** | `gp_ende_loch_x` |
| spätestens (Plattenende − 5 mm) | ±172,00 | `gp_ende_x − gp_rand` |
| Plattenende | ±177,00 | `gp_ende_x` |

- **Wahl der Lage:** genau in der Mitte des erlaubten Bereichs. Beide Grenzen haben dann dieselbe Reserve von **2,65 mm** (`gp_ende_loch_reserve`). Damit bleibt die Lochreihe gültig, wenn der Gewindeeinsatz nach dem Messen dicker ausfällt (seit Version 15 über den festen Wert `gp_ende_einsatz_d`, nicht mehr über `akku_einsatz_d`) oder eine Dämpferbrücke dicker wird. Ein Träger um den Einsatz (Ø 4 + 2 × 1,2 = 6,4 mm) reicht von X ±166,15 bis ±172,55: 3,65 mm Luft zur Brücke, 4,45 mm bis zum Plattenende. Verworfen wurde, die Lochreihe so weit wie möglich nach außen zu legen (X ±172, Randabstand genau 5 mm). Das gäbe mehr Platz zur Brücke, aber keine Reserve am Rand. Ebenfalls verworfen: die Mitte zwischen Brücke + 1 mm und Plattenende (X ±170,25), weil sie nur 1,75 mm Reserve zum Randabstand lässt.
- **Gemessen in Fusion** (Version 12; Lochachse als Linie Z 25…120 gegen den Brückenkörper, in den Designs „open-rc-car-vorderachse“ v8 und „open-rc-car-hinterachse“ v14, ohne Speichern): alle 8 Lochachsen **6,85 mm** von der Brücke (Soll ≥ 4,2). Randabstand Lochmitte ↔ Plattenende **7,65 mm** (Soll ≥ 5), Lochabstand ±8 ↔ ±22 14 mm.
- **Folgt dem Skelett:** `gp_db_x` hängt wie beide Brücken an `achse_x`, `gp_ende_x` an `platte_x_vorne`. Bei einer Radstandänderung wandern Brücke, Plattenende und Lochreihe gemeinsam.

### Reservierte Fußflächen (MECH-CHA-020, MECH-CHA-022)

Quader in `chassis-fussflaechen`, von der Plattenoberkante (Z 29) bis Z 44 (15 mm, `ql_h`, `lk_h`; die Diff-Becher beginnen bei Z 46,3). Die Anlenkachse der Querlenker ist parallel zu X angenommen; je Seite und Achse ein Bock vor und einer hinter der Achse, beide **neben** dem Getriebe (Getriebe-Hülle Y ±24,86).

| Fußfläche | X (mm) | Y (mm) | Lage begründet durch | engster Abstand (gemessen) |
|---|---|---|---|---|
| Querlenkerbock hinten, hinter der Achse, links/rechts | −156…−146 | ±27…±43 | hinter dem Wellenraum, neben dem Getriebe | Getriebe 8,40; Wellenraum 8,92 |
| Querlenkerbock hinten, vor der Achse, links/rechts | −120…−110 | ±27…±43 | Fenster zwischen Wellenraum (bis X −122,7 bzw. Welle −126) und Zahnradabdeckung (ab X −109) bzw. Dämpfer (ab Y 44,75) | Dämpfer 3,04; Zahnradabdeckung 4,90 (rechts); Wellenraum 8,92 |
| Querlenkerbock vorne, hinter der Achse, links/rechts | 110…120 | ±27…±43 | zwischen Dämpfer (Y ab 46,5) und Wellenraum | Dämpfer 3,54; Getriebe 8,40; Wellenraum 8,47 |
| Querlenkerbock vorne, vor der Achse, links/rechts | 146…156 | ±27…±43 | vor dem Wellenraum, neben dem Getriebe | Getriebe 8,40; Wellenraum 8,47 |
| Lagerbock Lenkhebel links | 90,5…98,5 | 27…43 | zwischen XT60 (bis X 89,5), Vorderachsgetriebe (Y bis 18,6) und Dämpfer | XT60 1,00; Dämpfer 7,45; Getriebe 8,40; Radraum 28,65; Wellenraum 29,55 |
| Lagerbock Lenkhebel rechts | 88,75…96,75 | −59…−43 | rechts außerhalb von Servo und Servohalter-Lochbild, vor dem Dämpfer vorne rechts; seit Fassung 3 festgehalten (Dämpfer-Hülle v21 ab X 100,5) | Dämpfer vorne rechts **3,75**; Radraum 12,65; Servo 17,99; UBEC 19,35; Wellenraum 30,50 |

- **Querlenkerböcke:** Mitte der Fußflächen 18 mm (`ql_dx`) vor bzw. hinter der Achse, Stützweite der Querlenkerachse also 36 mm. Ein größerer Abstand geht vor der Hinterachse nicht: Zwischen Wellenraum und Zahnradabdeckung bleibt nur das Fenster X −122,7…−109. Die Lage ist vorläufig, bis „Hinterachse“ bzw. „Vorderachse“ die Aufhängungsgeometrie festlegen.
- **Lenkhebelsystem:** Die Lagerböcke sitzen wie beim TT-02B zwischen Servo und Vorderachsgetriebe. In Fassung 2 blieb so die Verbindung zum Servo-Saver (Servo damals X 57,2…97,5) kurz; seit Fassung 3 liegt der Servo bei X 38,6…78,9, die Böcke bleiben (Nutzerentscheidung), die längere Anlenkung löst „Vorderachse Fassung 2“. Die Anlenkung muss so nicht über das Vorderachsgetriebe (bis Z 80,6) und unter dem Oberdeck hindurch. Die Alternative auf der Verlängerung vor dem Getriebe wurde verworfen, weil die Anlenkung vom Servo dann um das Getriebe herum führen müsste. Spurstangen und Ackermann-Geometrie legt „Vorderachse und Lenkung“ fest. Links bindet das XT60 die Lage (`lk_x`, 1,00 mm), rechts die Dämpfer-Hülle vorne rechts: Der rechte Bock hat deshalb eine eigene Lage `lk_x_rechts` = `achse_x − daempfer_dx − daempfer_d/2 − 2 mm − lk_l/2` (92,75 mm), 1,75 mm hinter dem linken (Review 1: vorher 0,25 mm zur Dämpfer-Hülle). **Seit Fassung 3** ist `lk_x_rechts` fest 92,75 mm (MECH-CHA-024): Mit der gemessenen, schlankeren Dämpfer-Hülle (v21 ab X 100,5) wäre der Bock sonst um 1,25 mm nach vorne gewandert; jetzt 3,75 mm Abstand. Bei einer Radstandänderung folgt er dem Dämpfer deshalb nicht mehr von selbst (Prüfpunkt für den Radstand-Test in „Vorderachse Fassung 2“).
- Interferenz aller 10 Fußflächen mit allen 38 Skelett-Körpern (v21): **0**. Abstand zu den Wellenräumen ≥ 8,47 mm (Soll ≥ 3), zu den Radräumen ≥ 12,65 mm (Soll ≥ 5), zu allen anderen Hüllkörpern ≥ 1,00 mm (XT60 am Lenkhebel-Lagerbock links).

### Elektronik-Raster (MECH-CHA-009)

| Größe | Wert | Parameter |
|---|---|---|
| Teilung | 10 mm in X und Y | `raster_teilung` |
| Spalten | X = −70, −60 … 80 mm (16) | `raster_x0` = `teilung_x − 7 · raster_teilung`, `raster_nx` = `floor((gp_rechts_vorne_x − gp_rand − raster_x0) / raster_teilung) + 1` |
| Reihen | Y = −69, −59, −49 mm (3) | `raster_y0` = `−platte_rechts + gp_rand`, `raster_ny` |
| Bohrungen | 48 × M3, Senkung unten | |

- Der Takt hängt an `teilung_x`, deshalb läuft das Raster über den Stoß im gleichen Takt; die Spalten −10, 0 und 10 gehen durch beide Lagen, die Spalten ±20 liegen je 5 mm neben den Stoßstufen.
- Rasterbohrungen unter den Hüllkörpern (Skelett v21): Empfänger (X −87,1…−41,1, Y −74…−48) 9, Regler (X −34,1…18,4) 15, UBEC (X 20,4…69,4, Y bis −37,7) 12; je ≥ 4. (Fassung 2 mit Skelett v12: 15 / 18 / 15.)
- Die Spaltenzahl folgt dem Umriss: Die volle Breite rechts endet bei `gp_rechts_vorne_x` (seit Fassung 3 fest 85 mm, damit das Raster bleibt), die letzte Spalte hält davon `gp_rand` Abstand. Wandert die Elektronik mit dem Skelett (z. B. `radstand` 280 mm: UBEC 7 mm weiter hinten), fällt eine Spalte weg, statt ins Leere zu bohren (Befund aus dem Parametertest).
- Eine vierte Reihe bei Y −39 entfällt: Sie läge unter dem Motor (Y bis −46,5) bzw. am Servohalter (Y −32,7). Kein Rasterloch liegt unter Motor, Motorhalter-Lochbild oder Servohalter (kleinster Abstand Raster ↔ Motorhalter-Loch 8,56 mm, ↔ Servohalter 16,69 mm).

### Oberdeck-Befestigung und Auflagehöhe (MECH-CHA-011)

| Verbindung | Löcher im Oberdeck (X / Y mm) | Parameter | Auflagehöhe (Unterkante Oberdeck) |
|---|---|---|---|
| Hinterachsgetriebe | (−115 / ±5) | `-(achse_x - od_getriebe_dx)`; `±od_loch_y` | **Z = 84,2 mm** |
| Mittelstütze | (0 / −16; −26) | `ms_x`; `ms_y_mitte ∓ ms_loch_dy` | **Z = 84,2 mm** |
| Vorderachsgetriebe | (115 / ±5) | `achse_x - od_getriebe_dx`; `±od_loch_y` | **Z = 84,2 mm** |

- `od_z` = `antrieb_z` + `abdeckung_r` + `od_luft` = 56,6 + 26,6 + 1 = **84,2 mm**: 1 mm über der Zahnradabdeckung (Oberkante 83,2). Das ist die **Vorgabe für die Getriebegehäuse**: Die Getriebe-Hülle endet bei Z 80,6, die Gehäuse brauchen an den Löchern (∓115 / ±5) Auflagen bis Z 84,2 (+3,6 mm) mit Gewindeeinsätzen. Die Mittelstütze reicht genau bis 84,2.
- Befestigung: M3-Zylinderkopf × 8 von oben in Gewindeeinsätze. Bohrung Ø 3,2 mm.
- Form: Streifen X −122…122, Y ±10 (`od_halb_b` = `akku_y_innen` − 2 mm) über der Kardanwelle, dazu eine Lasche X −15…15 bis Y −31 zur Mittelstütze. Eckradien außen 5 mm, an der Lasche 3 mm. 244 × 41 × 3 mm, einteilig.
- Frei bleiben: Akku-Entnahmeweg (2,00 mm daneben), Motor (Y bis −10,5, 9,6 mm darunter), Regler, Servo und Zahnradabdeckung (1,00 mm darunter). Seit Skelett v21 reicht der Servo bis Y −7,75 und liegt damit in der Draufsicht 2,25 mm unter dem Oberdeck, aber 18,0 mm tiefer (Servo bis Z 66,2); Abstand Oberdeck ↔ Servo **18,00 mm**. Engster Abstand zu allen 38 Skelett-Körpern **1,00 mm** (Zahnradabdeckung), Getriebe-Hüllen 3,60 mm.
- Steifigkeit: Das Oberdeck ist mit 20 mm schmaler als in Fassung 1 (30 mm), weil links der Akku-Entnahmeweg ab Y 12 beginnt. Die Breite ist der Parameter `od_halb_b`.

### Mittelstütze (MECH-CHA-021)

- Neues Druckteil anstelle des Mittelschotts: I-Profil in der XZ-Ebene, 20 mm tief (Y −31…−11), rechts neben der Kardanwelle am Stoß.
  - Fuß X −15…15 (`ms_l` = Überlappung), Z 29…37 (`ms_fuss_h`); Steg 8 mm (`ms_steg_b`); Kopf X −10…10, Z 76,2…84,2 (`ms_kopf_l`, `ms_kopf_h`); Innenecken R 2 mm (`ms_r`).
  - Unten 4 Gewindeeinsätze (±10 / −16; −26), Ø 4 × 6 mm: **4 × M3 × 8 Senkkopf von unten durch beide Lagen der Überlappung** (klemmt den Stoß).
  - Oben 2 Gewindeeinsätze (0 / −16; −26) für das Oberdeck.
- Lage: außen 1 mm neben dem Regler (`ms_y_aussen` = `regler_y + regler_b/2 + 1 mm`), innen bei Y −11 (`ms_y_innen`; bis Fassung 2 = −(`kardan_becher_d`/2 + 1 mm) mit dem vorläufigen Becher Ø 20; seit Fassung 3 fest, weil der gemessene Becher Ø 11,5 die Stütze sonst verschieben würde).
- Gemessen (Skelett v21): Regler 1,00 mm, Kardanwelle 6,60 mm, UBEC 8,61 mm, Motor 21,16 mm, Akku-Entnahmeweg 23,0 mm. 0 Überschneidungen. (Fassung 2 mit v12: Kardanwelle 4,00, Motor 8,16 mm.)

### Zahnradabdeckung (MECH-CHA-012)

Befestigungspunkt ist das **Lochbild Motorhalter** (3 × M3): Die Zahnradabdeckung wird am Motorhalter befestigt. Grundplatte und Oberdeck lassen den Bauraum `mittelantrieb-zahnradabdeckung` frei: 0 Überschneidungen, Abstand 1,00 mm (Grundplatte, Luft unter der Abdeckung aus dem Skelett) und 1,00 mm (Oberdeck). Die Abdeckung muss den Ritzelwechsel ohne Abnehmen des Oberdecks erlauben (z. B. seitlicher Deckel); das ist eine Vorgabe an „Mittelantrieb“.

## Akkuschacht (MECH-CHA-010)

- Vier verschraubte Anschläge (Druckteile), 8 mm breit, 10 mm hoch (Z 29…39), Gewindeeinsätze M3 (ruthex RX-M3x5.7, Bohrung Ø 4,1 × 6 mm nach Passungsprobe ES), M3-Senkkopf × 8 von unten.
  - links (außen): X −30…30, Y 59…67, 3 Einsätze, das mittlere Loch klemmt den Stoß
  - rechts (innen): X −30…30, Y 3…11, 3 Einsätze, unter der Kardanwelle (Z 39 < 46,6, Abstand 11,12 mm), das mittlere Loch klemmt den Stoß
  - vorne (**Fassung 3**): X 70…78, Y 1,6…18,6 (8 × 17 × 10 mm, `akku_anschlag_vorne_l`), **rechts neben dem XT60** (1,00 mm Luft), Lochbild (74 / 5,6; 14,6), liegt an 6,6 mm der Akku-Stirnseite (Y 12…18,6) an; seitlich führen die Anschläge links und rechts. Abstand zum Vorderachsgetriebe 2,40 mm, zum Servo 9,35 mm, unter der Kardanwelle (ab Z 50,9) frei. Wand um die Einsätze 2,0 mm. Bis Fassung 2 lag er links neben dem XT60 (Y 48,5…68,5); mit Skelett v21 (XT60 Y 19,6…53,6) hätte er sich dort mit dem XT60 überschnitten (362,5 mm³, Nutzerentscheidung 2026-12-28). Der vordere Bügelpfosten nutzt dieses Lochbild und ersetzt den Anschlag später (Nutzerentscheidung 2026-12-28 nach Review 1, Vorgabe an „Elektronikhalter“).
  - hinten: X −78…−70, Y 25…45
- **Spiel gemessen** (`measureMinimumDistance` Anschlag ↔ Akku-Hülle): links, rechts, vorne und hinten je **1,00 mm**. 0 Überschneidungen mit Akku, XT60 und allen anderen Skelett-Körpern (Version 13 gegen Skelett v21; Anschlag vorne ↔ XT60 1,00 mm).
- **Entnahmeweg** nach oben: kein Anschlag und kein Oberdeck darin; Abstand Anschläge 15,19 mm, Oberdeck 2,00 mm.
- **LiPo-Schutz:** Alle Kanten der Anschläge außer der Auflagefläche R 1,5 mm (`akku_anschlag_r`). Schraubenenden enden im Sackloch der Einsätze (Z 33 < 35). Unter dem Akku steht auf der Oberseite nichts über.
- Lochbild für den hinteren Bügelpfosten 10 mm hinter dem hinteren Anschlag (−84 / 30,5; 39,5). Der vordere Pfosten sitzt auf dem Lochbild des vorderen Anschlags (74 / 5,6; 14,6) und ersetzt ihn (Nutzerentscheidung 2026-12-28 nach Review 1). Der Bügel mit Schnellverschluss kommt mit „Elektronikhalter“.

## Fräsbarkeit (MECH-CHA-004, MECH-CHA-005)

- **Aluvariante:** Körper `grundplatte-alu`, einteilig, aus derselben Umrissskizze und denselben Bohr-, Senk-, Raster- und Taschen-Features. Prüfskript: 107 Lochpositionen Alu = 107 Lochpositionen Druck (vereint), identisch. Reine Stoßbohrungen gibt es in Fassung 2 nicht. STEP `cad/step/chassis-grundplatte-alu.step` mit genau einem Körper (`MANIFOLD_SOLID_BREP('grundplatte-alu')`).
- **Prüfskript 2,5D** (Alu, beide Druckteile, Oberdeck): nur Ebenen parallel oder senkrecht zur Plattenebene, nur senkrechte Zylinder, Kegel nur an den Senkungen (Halbwinkel 45°, Achse senkrecht, alle an der Unterseite), keine anderen Flächentypen. Radien: Bohrungen 1,6, Umriss und Taschen 2,0, Oberdeck 3,0 und 5,0 mm (alle ≥ 1,5). Keine Hinterschnitte.
- **CAM über die API** (Version 13: Konturauswahl nach dem Abgleich erneut verloren, Unterseite von `grundplatte-alu` neu zugewiesen, nur Außenkontur, Werkzeugweg ohne Fehler und Warnung; Version 12: Modell und Konturauswahl gingen durch die längere Platte verloren und sind neu zugewiesen; Werkzeugweg danach ohne Fehler und Warnung): Setup „grundplatte-alu von unten“ (WCS Z gespiegelt, Rohteil +3 mm seitlich, +1 mm oben), Operation „Kontur aussen Fraeser 3 mm“ (2D-Kontur, Schaftfräser Ø 3 mm, Flächenkontur der Unterseite, nur Außenkontur). Werkzeugweg **ohne Fehler und ohne Warnung** berechnet. Die Bohroperation der Fassung 1 (Post gab nur 1 von 105 Bohrungen aus) ist entfernt.
- **⏳ Phase 3** (Entscheidungen 2026-10-28): Bohr-NC für 107 Bohrungen, Senk-Operation (90°-Senker oder Fasenfräser ≥ Ø 7 mm), Taschen-Operation für die 4 Erleichterungstaschen und Fräs-Simulation mit Kollisionsprüfung (in der API nicht verfügbar). Lösungsansatz aus Fassung 1 für das Bohren: Löcher über ihre Mittelpunkte auswählen oder ein Setup von oben anlegen.

## Druckhinweise (MECH-CHA-013)

| Teil | Lage auf dem Bett | Größe auf dem Bett | Stützen | Hinweis |
|---|---|---|---|---|
| Grundplatte hinten | Unterseite (Z 25) auf dem Bett | 191,8 × 144 mm | keine | Senkungen öffnen sich zum Bett, Kegelwand 45°. Die Stufe im Stoß zeigt nach oben. |
| Grundplatte vorne | **kopfüber**, Oberseite (Z 29) auf dem Bett | 191,8 × 144 mm | keine | Nur so liegt die obere Lage im Stoß auf dem Bett. STL liegt in Fahrzeuglage: im Slicer um 180° um X oder Y drehen. |
| Oberdeck | flach | 244 × 41 mm | keine | |
| Mittelstütze | auf einer Seitenfläche (Y-Fläche) | 30 × 55,2 mm, 20 hoch | keine | Profil liegt flach, die 6 Einsatzlöcher Ø 4,1 × 6 mm liegen waagerecht und werden überbrückt (Scheitel hängt leicht durch; Maß aus der Probe EW). Nach dem Druck die Löcher prüfen und bei Bedarf mit 4,1-mm-Bohrer (oder 4,0) nachziehen, Einsätze gerade einsetzen. Eine Tropfenform der Löcher ist nicht umgesetzt (Review 1, Hinweis). STL im Slicer um 90° um X drehen. |
| Akkuanschläge | Auflagefläche auf dem Bett | | keine | Sacklöcher Ø 4 mm offen zum Bett. Einsätze von unten einschmelzen und danach die Planlage prüfen. |

- Druckbett 256 × 256 mm: Das längste Teil ist das Oberdeck mit 244 mm, die Plattenhälften haben 191,8 × 144 mm. Geprüft an den STL-Dateien (Hüllquader wie in der Tabelle [Ergebnis](#ergebnis)). Ein Slicer ist auf diesem Rechner nicht installiert; die Slicer-Prüfung (im Bauraum, keine Stützen) macht der Nutzer bei der Probemontage.
- **Wandstärken** (Soll ≥ 1,2 mm):
  - Senkung ↔ Zungenende am Stoß (mit Fügespiel): 4,80 − 3,45 = **1,35 mm**
  - Senkung ↔ Plattenrand, Taschenrand und Stufe: min. 5,00 − 3,45 = **1,55 mm**
  - Steg zwischen Senkungen: min. 8,56 − 6,9 = **1,66 mm**, in Zweierlochbildern 9 − 6,9 = 2,1 mm
  - Tasche ↔ Plattenrand: 3,0 mm, Tasche ↔ Fußfläche 3,0 mm
  - Anschläge um den Einsatz: 2,0 mm; Mittelstütze um die Einsätze: ≥ 2,0 mm (Steg), 3,0 mm (Fuß, Seiten)
  - Oberdeck Loch ↔ Rand: ≥ 3,4 mm
  - Lagen im Stoß: je 2,0 mm. Die Senkung (1,85 mm) liegt im Stoß ganz in der 2-mm-Lage des hinteren Teils; der Rand unter dem Kegel zählt nicht als Wand (Entscheidung 2026-10-28).
- Bohrungen Ø 3,2 mm, das sind +0,2 mm auf M3.
- Fügespiel am Stoß: 0,2 mm je Stufe (`stoss_spiel`), nur in X. Elefantenfuß an der Bettseite trotzdem klein halten (erste Lage nicht zu stark gequetscht), sonst die Unterkante der Zungen leicht entgraten. Bei einem anderen Drucker oder Material lässt sich das Spiel über `stoss_spiel` anpassen; jedes 0,1 mm mehr verringert den Randabstand an den Stufen um 0,1 mm (Grenze 4,8 mm laut MECH-CHA-008, also ohne Rückfrage nicht über 0,2 mm).
- Material: PETG für die Probemontage, Prusament PC für das fertige Modell. Die Geometrie gilt für beide.
- Gewindeeinsätze M3 (Pos. 30, ruthex RX-M3x5.7): Bohrung der Akkuanschläge **Ø 4,1 × 6 mm** nach der Passungsprobe ES (PETG, 2026-12-31). Mittelstütze ebenfalls **Ø 4,1 × 6 mm** nach der Probe EW (`gp_ms_einsatz_d`, Version 16). Außendurchmesser und Länge des Einsatzes noch nachmessen; die Tiefe 6 mm prüft die Probe ET.

## Interferenz und Abstände

**Fassung 3 (Version 13 gegen Skelett v21, MECH-CHA-026):** Prüfskript über alle 18 neuen Körper (beide Plattenhälften, Oberdeck, Mittelstütze, 4 Anschläge, 10 Fußflächen) gegen alle 38 abgeleiteten Skelett-Körper: Schnittkörper per `TemporaryBRepManager` (Boolesche Schnittmenge) und `measureMinimumDistance` je Paar. **0 Überschneidungen.** Abstand 0,00 haben nur die gewollten Auflagen auf der Platte (Getriebe, Akku, Regler, UBEC, Empfänger, XT60, Servo). Zusätzlich vor der Änderung dieselbe Prüfung mit der Geometrie der Fassung 2 gegen v21: einzige Überschneidung Akkuanschlag vorne ↔ XT60 362,5 mm³ (deshalb verlegt).

| Prüfung (Version 13, Skelett v21) | Überschneidungen | kleinster Abstand | Fassung 2 (v12) |
|---|---|---|---|
| Grundplatte (Alu, hinten, vorne) ↔ Radräume / Wellenräume | 0 | 8,06 mm (Radraum vorne rechts) / 10,41 mm (Wellenraum hinten) | 8,55 / 11,15 |
| Verlängerung (X ±172…±177) ↔ Vorderachse v8 / Hinterachse v14 | 0 | geometrisch unverändert, Werte aus Fassung 2: Räder 26,13 / 33,90 mm; Dämpfer 4,60 / 10,12 mm | gleich |
| Grundplatte ↔ alle Skelett-Körper | 0 | 0,00 mm (Auflagen), sonst Zahnradabdeckung 1,00 mm, Rutschkupplung 4,00 mm | gleich |
| Oberdeck ↔ alle Skelett-Körper | 0 | 1,00 mm (Zahnradabdeckung); Entnahmeweg 2,00; Getriebe 3,60; Motor 15,23; Regler 16,93; **Servo 18,00**; Kardanwelle 21,85 | 1,00 |
| Mittelstütze ↔ alle Skelett-Körper | 0 | 1,00 mm (Regler); Kardanwelle 6,60; UBEC 8,61 | 1,00 |
| Akkuanschläge ↔ alle Skelett-Körper | 0 | 1,00 mm (Akku; vorne auch XT60 1,00); vorne ↔ Getriebe vorne 2,40, ↔ Servo 9,35; rechts ↔ Kardanwelle 13,72; Entnahmeweg 15,19 | 1,00 (vorne ↔ XT60 2,50) |
| Fußflächen Querlenkerböcke ↔ alle Skelett-Körper | 0 | 3,04 mm (Dämpfer hinten); Zahnradabdeckung 4,90; Wellenraum 8,47 | 1,00 (Zahnradabdeckung); Wellenraum 6,94 |
| Fußflächen Lenkhebel ↔ alle Skelett-Körper | 0 | 1,00 mm (XT60, links), rechts 3,75 mm (Dämpfer vorne rechts); Radraum 12,65 mm | 1,00 / 2,00; 12,46 |
| Servohalter-Lochbild (Ersatzkörper Ø 6,4 × 15 mm je Loch, Z 29…44) ↔ alle Skelett-Körper | 0 | Lochmitte ↔ UBEC 5,00 mm, ↔ Servo 4,0 (hinten) / 4,75 (rechts), Raster 16,69, Lagerbock rechts 16,07 | – |
| Grundplatte, Oberdeck ↔ Zahnradabdeckung | 0 | 1,00 mm / 1,00 mm | gleich |

Die kleinsten Abstände sind gegenüber Fassung 2 gleich oder größer, weil die gemessenen Hüllkörper (Getriebe ±18,6 statt ±24,86, Dämpfer, Kardanwelle) schlanker sind. Kleiner geworden ist nur der Abstand Platte ↔ Radraum vorne rechts (8,55 → 8,06 mm, Rad Ø 83 statt 82; Soll ≥ 5).

Fassung 2 (Version 11/12 gegen Skelett v12): Fusion `analyzeInterference` über alle 19 neuen Körper und alle 38 abgeleiteten Skelett-Körper: 0 Überschneidungen; die Werte stehen in der rechten Spalte.

## Parametertest (MECH-CHA-001)

**Test mit dem Skelett, bestanden** (Review 1, 2026-10-31, Nutzerentscheidung 2026-10-31: Skelett darf dafür als v11 und v12 gespeichert werden):

1. Skelett `radstand` = 280 mm: Zeitleiste des Skeletts (327 Elemente) ohne Fehler, `achse_x` 140 mm. Gespeichert als **v11**.
2. Hier Ableitung aktualisiert (`Document.updateAllReferences()`, dann `DeriveFeature.setSourceEntities(…)` und `Design.computeAll()`): `radstand_Ref` 280 mm, Zeitleiste (83 Elemente) **ohne Fehler und Warnungen**.
3. Geprüft bei 280 mm (Bild unten):
   - Grundplatte 358 × 144 mm (X ±179), Druckteile X −179…15 und −15…179 (je 194 × 144 mm, ≤ 250), Oberdeck X ±129, Mittelstütze und Akkuanschläge unverändert (hängen an `teilung_x` und am Akku, nicht an der Achse).
   - Lochbilder folgen: Getriebe (∓159 / ∓121), Querlenkerböcke (∓158 / ∓122), Rammschutz und Karosseriehalter (±171,5, damals mit Überstand 15 mm), Motorhalter (−78), Servohalter (60,2; 92; 102), Lenkhebel rechts (99,75, folgt dem Dämpfer), Lenkhebel links (94,5, folgt dem XT60 und bleibt).
   - Fußflächen folgen: Querlenkerböcke X ∓163…∓153 und ∓127…∓117, Lenkhebel rechts X 95,75…103,75.
   - Interferenz aller neuen Körper mit allen 38 Skelett-Körpern: **0**. Mindestabstände: Radräume 9,46 mm, Wellenräume 11,15 mm (Platte); Querlenkerbock hinten vor der Achse ↔ Wellenraum **7,39 mm**, ↔ Zahnradabdeckung **1,00 mm** (rechts), ↔ Dämpfer **1,79 mm** (links), also gleich wie bei 266 mm, weil Bock, Wellenraum, Zahnradabdeckung und Dämpfer alle an `achse_x` hängen. Lenkhebel rechts ↔ Dämpfer 2,00 mm, ↔ UBEC 20,25 mm; links ↔ XT60 1,00 mm, ↔ Vorderachsgetriebe 7,80 mm. Oberdeck ↔ Zahnradabdeckung 1,00 mm, Mittelstütze ↔ Regler 1,00 mm.
   - **Befund und Korrektur:** Motor, Regler und UBEC wandern mit der Hinterachse um 7 mm nach hinten; die volle Plattenbreite rechts (`gp_rechts_vorne_x`, vor dem UBEC) endet dann bei X 78. Mit fest 16 Rasterspalten lag die Spalte X 80 außerhalb: Bohrung (80 / −69) ging ins Leere, (80 / −59) hatte nur 3,0 mm Randabstand. `raster_nx` ist jetzt aus dem Umriss abgeleitet (siehe [Elektronik-Raster](#elektronik-raster-mech-cha-009)). Danach bei 280 mm: 104 Bohrungen (15 Spalten), Randabstand min. **5,00 mm**, Lochabstand min. 9,00 mm, Rasterlöcher unter Empfänger 12, Regler 15, UBEC 15.
4. Skelett zurück auf `radstand` = 266 mm, Zeitleiste ohne Fehler, gespeichert als **v12** (Maße gleich v10). Ableitung erneut aktualisiert: Referenz auf v12, Zeitleiste ohne Fehler, wieder 107 Bohrungen, 344 × 144 mm, alle Werte wie im Startzustand. Die Skelett-Exporte bleiben aus v10 (Geometrie unverändert).

![Parametertest mit radstand 280 mm](images/grundplatte-parametertest-280.png)

*Parametertest bei `radstand` 280 mm, von oben (vorne ist unten). Platte, Oberdeck, Fußflächen (magenta) und Lochbilder folgen den Achsen.*

**Ersatztest der Lochreihe** (Version 12, vor dem Speichern, danach zurückgesetzt): `gp_ueberstand` 25 mm und `akku_einsatz_d` 4,6 mm gleichzeitig → `gp_ende_loch_x` 172,0 mm, Reserve 5,0 mm, Platte 364 × 144 mm, Druckteile 196,8 mm lang, 107 Bohrungen, Randabstand der Lochreihe 10,0 mm, Zeitleiste (85 Elemente) ohne Fehler. Zurück auf 20 / 4,0 mm: wieder 169,35 mm, 354 × 144 mm, ohne Fehler. Der Test mit dem Skelett (`radstand` 280 mm) ist für Version 12 nicht wiederholt, weil sich an den Skelett-Bezügen nichts geändert hat; der neue Parameter `gp_db_x` hängt an `achse_x` wie die Brücken (Hinterachse bei 280 mm: Brücke X −169,5…−163,5).

**Ersatztest mit den eigenen Parametern** (Durchlauf 1, vor Version 9, danach zurückgesetzt): `gp_ueberstand` 12, `ql_dx` 20, `od_getriebe_dx` 15, `raster_nx` 15, `akku_anschlag_l` 50, `gp_getriebe_y` 16, `ms_loch_dy` 4,5 mm gleichzeitig gesetzt: Zeitleiste ohne Fehler, alle Teile und Löcher folgen. (`raster_nx` ist inzwischen abgeleitet.)

**Fassung 3:** Der Radstand-Test wird nicht eigens wiederholt (Annahme im Anforderungsdokument); er folgt mit Skelett v22/v23 in „Vorderachse Fassung 2“. Dabei beachten: `gp_rechts_vorne_x`, `ms_y_innen` und `lk_x_rechts` sind seit Fassung 3 fest (MECH-CHA-024) und folgen dem Skelett nicht mehr; `gp_mh_x` folgt weiter dem Motorflansch.

Alle Lagen hängen über Ausdrücke an den abgeleiteten Skelett-Parametern (`achse_x`, `platte_x_*`, `platte_links`, `platte_rechts`, `servo_*`, `motor_*`, `xt60_*`, `ubec_*`, `regler_*`, `akku_*`, `teilung_*`, `antrieb_z`, `abdeckung_r`), siehe Parameterliste. Ausnahmen sind die vier in Fassung 3 festgehaltenen Werte (MECH-CHA-024): die festen Lagen `gp_rechts_vorne_x` (85), `ms_y_innen` (−11) und `lk_x_rechts` (92,75) sowie der feste Abstand `gp_mh_dx` (17,1), mit dem `gp_mh_x` weiter am Motorflansch hängt.

## Steifigkeit (MECH-CHA-016)

Wird am Prototyp gemessen: Grundplatte, Oberdeck und Mittelstütze verschraubt, an beiden Achsen aufgelegt, 20 N in der Mitte, Durchbiegung ≤ 2 mm. Eine statische Simulation lässt sich über den Fusion-MCP-Server bzw. die API nicht aufsetzen und auswerten.

**Handabschätzung** (Balken auf zwei Stützen, Stützweite 266 mm, Last 20 N in der Mitte, δ = F·L³ / (48·E·I), PETG E ≈ 2000 MPa, 100 % Füllung):

| Annahme | Flächenmoment I | Durchbiegung |
|---|---|---|
| Grundplatte allein (144 × 4 mm) | 768 mm⁴ | ≈ 5,1 mm |
| Grundplatte und Oberdeck (20 × 3 mm, 45 mm⁴) biegen getrennt, ohne Kopplung | 813 mm⁴ | ≈ 4,8 mm |
| Grundplatte und Oberdeck starr gekoppelt (Abstand der Mittelebenen 58,7 mm) | ≈ 188 000 mm⁴ | ≈ 0,02 mm |

Das Oberdeck allein ist schwach (45 mm⁴), die Steifigkeit entsteht nur, wenn Getriebegehäuse und Mittelstütze Platte und Oberdeck schubsteif verbinden (Rahmenwirkung). Die echte Durchbiegung liegt zwischen den beiden Grenzen und hängt vor allem an den Verbindungen; deshalb gezielt messen. Ist sie zu groß, sind die Hebel: Oberdeck dicker (`od_staerke`) oder rechts über Motor und Regler breiter (`od_halb_b`; berührt die Entscheidung „Elektronik von oben frei“ und braucht eine Rückfrage beim Nutzer) und steife Auflagen an den Getriebegehäusen.

## Erleichterungstaschen (MECH-CHA-019, KANN)

Vier durchgehende Taschen an den Achsen zwischen den Querlenkerböcken jeder Seite: X −143…−123 bzw. 123…143, Y ±27…±43, Eckradius 2 mm (`gp_tasche_rand`, `gp_tasche_r`). Dort sitzt kein Lochbild und keine Auflage; darüber liegen nur Querlenker und Antriebswellen. Sie sparen 6,4 g und bringen die Masse unter 250 g (MECH-CHA-017); **ohne sie wäre MECH-CHA-017 nicht erfüllt** (ca. 254 g). Weitere Taschen (z. B. unter dem Akku oder der Zahnradabdeckung) sind bewusst nicht vorgesehen: unter dem Akku wegen des LiPo-Schutzes, unter der Abdeckung wegen des Schutzes vor drehenden Teilen.

## Vorgaben an die nächsten Baugruppen

- **Hinterachse:**
  - Getriebegehäuse auf das Lochbild 4 × M3 (−152 / −114, Y ±18), Gewindeeinsätze im Gehäuse.
  - Auflagen für das Oberdeck bis **Z 84,2 mm** an (−115 / ±5), je ein Gewindeeinsatz.
  - Querlenkerböcke auf die Fußflächen X −156…−146 und −120…−110, Y ±27…±43, je 2 × M3 von unten. Das Gehäuse bleibt bis Z 44 innerhalb Y ±24,86 (keine Überdeckung der Fußflächen), damit jeder Bock von unten lösbar ist, ohne Gehäuse oder Oberdeck abzunehmen (MECH-CHA-018). Die Stützweite der Querlenkerachse ist 36 mm; mehr erlaubt das Fenster vor der Achse nicht (Wellenraum bis X −122,7, Zahnradabdeckung ab −109).
  - Dämpferbrücke auf dem Getriebegehäuse, kein Lochbild in der Grundplatte.
- **Vorderachse und Lenkung:**
  - Getriebegehäuse auf (114 / 152, Y ±18), Oberdeck-Auflage bis Z 84,2 an (115 / ±5).
  - Querlenkerböcke auf X 110…120 und 146…156, Y ±27…±43.
  - **Servohalter (Fassung 3)** auf 4 × M3 (34,6 / −22,85 und −12,85; 66,4 und 76,4 / −32,7), Servo nach Skelett v21 bei X 38,6…78,9 / Y −27,9…−7,8 / Z 29…66,2. Die hintere Reihe liegt 4,0 mm hinter dem Servo, die rechte 4,75 mm neben ihm und 5,00 mm neben dem UBEC (Y ab −37,7): Halterfüße dort nicht breiter als ±3,2 mm um die Lochmitte (Einsatz Ø 4 + 1,2 mm Wand), sonst Kollision mit dem UBEC. Das alte Lochbild (53,2 / … ; 85 und 95 / −37,2) entfällt.
  - **Servo-Anlenkung:** Der Servo liegt 18,6 mm weiter hinten als in Fassung 2, die Lenkhebel-Lagerböcke bleiben (Abstand Servo-Vorderkante X 78,9 ↔ Fußfläche Lagerbock links X 90,5 bzw. rechts 88,75). Die Anlenkung wird länger; Servo-Saver und Anlenkung legt „Vorderachse Fassung 2“ fest. Über dem Servo liegt das Oberdeck (Unterkante Z 84,2, Y bis −10; Servo bis Y −7,75): Servohorn und Saver bleiben unter Z 83,2 (1 mm Luft) oder rechts von Y −11.
  - Lagerböcke des Lenkhebelsystems links auf (94,5 / 30,5; 39,5), Fußfläche X 90,5…98,5, rechts auf (92,75 / −46,5; −55,5), Fußfläche X 88,75…96,75 (seit Fassung 3 fest, 3,75 mm vor der Dämpfer-Hülle v21). Die echte Dämpferlage (schräg, Kugelköpfe) klärt die Vorderachse; der Bock darf nicht über X 97,75 hinaus nach vorne wachsen.
  - **Kopien in „open-rc-car-vorderachse“ beim Umstellen auf Skelett v21 (Review 1):** Zwei Kopien laufen auseinander, wenn ihre Ausdrücke bleiben. `va_lk_x_rechts` (= `achse_x − daempfer_dx − daempfer_d/2 − 2 mm − lk_l/2`, mit v21 und `daempfer_d` 18 mm → 94,0) wird **fest 92,75 mm** wie `lk_x_rechts`, sonst steht der Lagerbock 1,25 mm neben den Löchern. `va_sh_y_aussen` (= `servo_y − servo_b/2 − 5 mm`, mit v21 → −32,95) bekommt **denselben max-Ausdruck** wie `gp_sh_y_aussen` (max(`servo_y − servo_b/2 − 5 mm`; `ubec_y + ubec_b/2 + gp_rand`) = −32,7), sonst 0,25 mm Versatz (mehr als das Bohrungsspiel 0,2 mm). Außerdem ändert sich `va_fs_y` mit v21 von 22,36 auf ≈ 20,38 mm (Schienen des Frontschotts, außerhalb der Getriebelöcher Y ±18); dafür gibt es kein Loch in der Grundplatte, nur zur Kenntnis.
- **Mittelantrieb:**
  - Motorhalter auf 3 × M3 (−71 / −40,5; −28,5; −16,5), mit Zahnspiel-Einstellung im Halter (das Lochbild ist fest). Bei Ritzel 16Z wandert `motor_y` auf −25,8 mm und das Lochbild mit (Abstand zum Raster dann 11,2 mm).
  - Die Zahnradabdeckung wird am Motorhalter befestigt (MECH-CHA-012), Ritzelwechsel ohne Abnehmen des Oberdecks (z. B. seitlicher Deckel).
  - **Platz für den Querlenkerbock hinten rechts vor der Achse:** Die Zahnradabdeckung reicht im Bereich Y −43…−27 unterhalb Z 44 nicht weiter nach hinten als X −109 (die Fußfläche endet bei X −110; mit Skelett v21 4,90 mm Luft zur Abdeckungs-Hülle, Fassung 2: 1,00 mm).
  - Es gibt **kein Mittelschott** (Stückliste Pos. 47 entfällt); die Mittelstütze gehört zur Grundplatte.
- **Elektronikhalter:**
  - Adapterplatten auf dem Raster 10 mm (Senkkopf von unten in Gewindeeinsätze der Platten). **Befestigen lassen sie sich nur auf den drei Reihen Y −69 / −59 / −49** (Spalten X −70…80); weiter zur Mitte gibt es kein Raster (Motor, Servohalter, Mittelstütze). Platten, die nach innen über Y −49 hinausreichen, kragen frei aus und müssen das selbst tragen. Adapterplatten im Stoßbereich (X −15…15) dürfen nicht über Y −31 hinaus zur Mitte reichen (Mittelstütze).
  - Die Adapterplatten im Stoßbereich (Spalten X −10 / 0 / 10) klemmen zusätzlich den Stoß.
  - **Vorderer Bügelpfosten (Fassung 3):** Der vordere Anschlag sitzt jetzt rechts neben dem XT60 auf (74 / 5,6; 14,6). Der vordere Pfosten des Akkubügels **nutzt dieses Lochbild** und ersetzt den Anschlag später wie bisher vorgesehen, mit dessen Anschlagfunktion (1 mm Spiel zur Akku-Stirnseite, Anlage Y 12…18,6); es gibt kein zusätzliches Lochbild und keinen Neudruck der vorderen Plattenhälfte (Nutzerentscheidung 2026-12-28 nach Review 1). Oberhalb Z 50,9 bleibt der Pfosten bei **Y ≥ 6,75** (≥ 1 mm zur Kardanwelle, Hülle Y ±5,75, Z 50,85…62,35) und aus dem Akku-Entnahmeweg (Y 12…58 über Z 54). Der hintere Pfosten sitzt auf (−84 / 30,5; 39,5).
  - **XT60 vorne links (Review 1):** Die XT60-Hülle (X 69,5…89,5 / Y 19,6…53,6) ragt bei X 82…89,5 / Y 46…53,6 über den Plattenrand (dort springt die Kante auf Y 46 zurück). Keine Kollision, aber keine Auflage: Halter und Kabelführung des XT60 so legen, dass der Stecker auf der Platte (X < 82 oder Y < 46) gehalten wird und das Kabel nicht über die freie Ecke in Richtung Radraum vorne links hängt.
  - **UBEC und Raster (Skelett v21):** UBEC bei X 20,4…69,4 / Y −74…−37,7 (12 Rasterlöcher darunter, Spalten X 30…60), Regler X −34,1…18,4 (15), Empfänger X −87,1…−41,1 (9). Das Raster selbst ist unverändert (48 Löcher, X −70…80). Zwischen UBEC und Servo liegt die rechte Reihe des Servohalters (Y −32,7); Adapterplatten für den UBEC reichen nicht über Y −37,7 nach innen.
- **Karosseriehalter und Rammschutz:** auf der Verlängerung vorne und hinten (Plattenende X ±177), Rammschutz (∓169,35 / ±8), Karosseriehalter (∓169,35 / ±22), je 2 × M3 von unten. Die Lochachsen liegen **6,85 mm** vor bzw. hinter den Dämpferbrücken (X ±162,5) und 7,65 mm vor dem Plattenende. Ein Träger mit Gewindeeinsatz Ø 4 + Wand 1,2 mm reicht von X ±166,15 bis ±172,55 und hält 3,65 mm Luft zur Brücke. Dämpfer und Querlenkerlaschen liegen außerhalb Y ±30 (vorne Dämpfer Y ±37…±59 ab Z 36).
- **Prüfliste der Kopien in anderen Baugruppen (Fassung 3, MECH-CHA-028):**

  | Kopie | Wert in der Baugruppe | Grundplatte Fassung 3 | Ergebnis |
  |---|---|---|---|
  | Hinterachse `ha_ql_y`, `ha_ql_dx`, `ha_ql_fuss_l`, `ha_ql_fuss_b` | 35 / 18 / 10 / 16 mm | `ql_y`, `ql_dx`, `ql_l`, `ql_b` = 35 / 18 / 10 / 16 mm | gleich |
  | Hinterachse `ha_gp_paar_d`, `ha_gp_getriebe_dx`, `ha_gp_getriebe_y` | 9 / 19 / 18 mm | `gp_paar_d`, `gp_getriebe_dx`, `gp_getriebe_y` = 9 / 19 / 18 mm | gleich |
  | Hinterachse `ha_od_luft`, `ha_od_z`, `ha_od_dx`, `ha_od_y` | 1 / 84,2 / 18 / 5 mm | `od_luft`, `od_z`, `od_getriebe_dx`, `od_loch_y` = 1 / 84,2 / 18 / 5 mm | gleich |
  | Mittelantrieb `ma_gp_mh_x`, `ma_gp_mh_dy` | −71 / 12 mm | `gp_mh_x`, `gp_mh_dy` = −71 / 12 mm (über `gp_mh_dx` 17,1 gehalten) | gleich |
  | Karosseriehalter/Rammschutz: Lochreihe | ∓169,35 / ±8, ±22 | unverändert | gleich |
  | Karosseriehalter `kr_gp_ende_db_abstand` (seit Version 15) | `kr_einsatz_d / 2 + kr_wand_min + 1 mm` | `gp_ende_db_abstand` über `gp_ende_einsatz_d` fest 4 mm | **läuft auseinander, sobald `kr_einsatz_d` ≠ 4 wird** (Probe EW): im Folge-PR an einen festen Wert 4 mm koppeln wie `gp_ende_einsatz_d`, nicht an `kr_einsatz_d` |
  | Vorderachse (Design v9, vor „Vorderachse Fassung 2“): Servohalter-Lochbild | alte Lage | neue Lage, siehe oben | **nachziehen in „Vorderachse Fassung 2“** |
  | Vorderachse `va_lk_x_rechts` (Review 1) | Ausdruck `achse_x − daempfer_dx − daempfer_d/2 − 2 mm − lk_l/2`: mit Skelett v12 92,75, mit v21 **94,0 mm** | `lk_x_rechts` fest 92,75 mm | **läuft beim Umstellen auf v21 auseinander** (1,25 mm): in „Vorderachse Fassung 2“ fest 92,75 setzen |
  | Vorderachse `va_sh_y_aussen` (Review 1) | Ausdruck `servo_y − servo_b/2 − 5 mm`: mit v21 **−32,87 mm** | `gp_sh_y_aussen` = max(…; UBEC + `gp_rand`) = −32,7 mm | **läuft auseinander** (0,25 mm > Bohrungsspiel 0,2): denselben max-Ausdruck übernehmen |
  | Vorderachse `va_fs_y` (Review 1) | 22,36 → ≈ 20,38 mm mit v21 | kein Loch in der Grundplatte | nur Hinweis |

  Die Kommentare der Kopien nennen noch „Grundplatte v11/v12“, auch in den aktuellen Ständen Hinterachse v17 und Mittelantrieb v21 („Grundplatte v12“); die Werte gelten unverändert für Version 13/14. Beim nächsten Bearbeiten dieser Baugruppen nachziehen.
- **Messpunkte:** Gewindeeinsatz ruthex RX-M3x5.7 (Außen-Ø, Länge); Bohrung der Akkuanschläge 4,1 aus Probe ES, Mittelstütze 4,1 aus Probe EW, Tiefe aus Probe ET.
- **Phase 3:** Bohr-NC, Senk- und Taschen-Operation, CAM-Simulation der Aluvariante (siehe [Fräsbarkeit](#fräsbarkeit-mech-cha-004-mech-cha-005)).

## Parameterliste (neue Benutzerparameter)

Alle Skelett-Parameter sind abgeleitet (siehe `docs/skelett.md`). Neu in diesem Design sind 99 Benutzerparameter (seit Version 12 mit `gp_db_x`, `gp_ende_db_abstand`, `gp_ende_loch_reserve`, seit Version 13 mit `akku_anschlag_vorne_l`) mit Präfix `gp_`, `od_`, `ms_`, `raster_`, `akku_`, `stoss_`, `ql_` oder `lk_`, jeder mit Kommentar (Prüfskript: 0 ohne Kommentar, 0 ohne Präfix). Die Parameter der Fassung 1, die nur zum alten Layout gehörten (z. B. `gp_ms_*` Mittelschott, `stoss_schraube_*`, `stoss_mutter_*`, `gp_qlb_*`), sind entfernt. Werte im Startzustand (Version 13, Skelett v21), direkt aus Fusion ausgelesen (in den Ausdrücken ohne `_Ref`):

| Parameter | Ausdruck | Wert | Kommentar |
|---|---|---|---|
| `gp_bohrung` | `3.2 mm` | 3,20 mm | Bohrung M3 mit Spiel für Druck (+0,2) und Alu (MECH-CHA-008, -013) |
| `gp_senkung_d` | `6.9 mm` | 6,90 mm | Senkung 90° für M3 ISO 10642 (dk max. 6,72 mm), Kopf bündig (MECH-CHA-008) |
| `gp_senkung_t` | `( gp_senkung_d - gp_bohrung ) / 2` | 1,85 mm | abgeleitet: Tiefe der 90°-Senkung |
| `gp_rand` | `5 mm` | 5,00 mm | Randabstand Lochmitte min. (MECH-CHA-008) |
| `gp_lochabstand` | `8 mm` | 8,00 mm | Lochabstand Mitte-Mitte min. (MECH-CHA-008); Prüfgrenze |
| `gp_wand_min` | `1.2 mm` | 1,20 mm | Mindestwand seitliche Stege und Wände (MECH-CHA-013); Prüfgrenze |
| `gp_paar_d` | `gp_senkung_d + 2.1 mm` | 9,00 mm | abgeleitet: Lochabstand in Zweierlochbildern (Steg zwischen den Senkungen 2,1 mm >= gp_wand_min) |
| `gp_kantenradius` | `2 mm` | 2,00 mm | Grundplatte: Radius aller senkrechten Kanten, fräsgerecht >= 1,5 mm (MECH-CHA-005) |
| `gp_fuss_rand` | `3 mm` | 3,00 mm | Grundplatte: Plattenrand außerhalb der reservierten Fußflächen, vorläufig |
| `gp_ueberstand` | `20 mm` | 20,00 mm | Grundplatte: Verlängerung vorne und hinten über die Getriebe hinaus (Rammschutz, Karosseriehalter), 20 mm (Nutzerentscheidung 2026-11-13, vorher 15) (MECH-CHA-002) |
| `gp_ende_x` | `platte_x_vorne + gp_ueberstand` | 177,00 mm | abgeleitet: Plattenende vorne (hinten gespiegelt, platte_x_hinten symmetrisch) |
| `gp_rechts_vorne_x` | `85 mm` | 85,00 mm | Fassung 3: festgehalten auf der Lage der Fassung 2 (MECH-CHA-024, Raster 16 Spalten); vorher `ubec_x + ubec_l/2 + 2,5 mm`, der UBEC liegt seit Skelett v19 weiter hinten; Abstand Radraum vorne rechts ≥ 5 mm |
| `stoss_x1` | `teilung_x - teilung_ueberlappung / 2` | −15,00 mm | Stoß: abgeleitet, hintere Stufe |
| `stoss_x2` | `teilung_x + teilung_ueberlappung / 2` | 15,00 mm | Stoß: abgeleitet, vordere Stufe |
| `stoss_z` | `bodenfreiheit + plattenstaerke / 2` | 27,00 mm | Stoß: abgeleitet, Höhe der Halbüberlappung |
| `stoss_spiel` | `0.2 mm` | 0,20 mm | Stoß: Fügespiel an den senkrechten Stufenflächen der Druckteile, nur Druck (Review 1 Befund 2, Nutzerentscheidung 2026-10-31; Randabstand dort >= 4,8 mm) |
| `raster_teilung` | `10 mm` | 10,00 mm | Elektronik-Raster: Teilung (MECH-FZG-009, MECH-CHA-009) |
| `raster_x0` | `teilung_x - 7 * raster_teilung` | −70,00 mm | Elektronik-Raster: erste Spalte unter dem Empfänger; Takt auf teilung_x, damit die Stoßstufen 5 mm Abstand haben |
| `raster_nx` | `floor(( gp_rechts_vorne_x - gp_rand - raster_x0 ) / raster_teilung) + 1` | 16 | abgeleitet: Spalten ab X -70 bis zur vollen Breite rechts (gp_rechts_vorne_x) mit gp_rand (Startzustand 16, X -70...80); seit Fassung 3 mit festem gp_rechts_vorne_x, folgt dem Skelett nicht mehr (MECH-CHA-024) |
| `raster_y0` | `-platte_rechts + gp_rand` | −69,00 mm | Elektronik-Raster: erste Reihe am rechten Rand |
| `raster_ny` | `3` | 3 | Elektronik-Raster: Reihen Y -69/-59/-49; Reihe -39 entfällt (Motor bis Y -46,5, Servohalter) |
| `gp_getriebe_dx` | `19 mm` | 19,00 mm | Lochbild Achsgetriebe: Löcher vor und hinter der Achse, Abstand zur Achse, vorläufig (5 mm innerhalb der Getriebe-Hülle) |
| `gp_getriebe_y` | `18 mm` | 18,00 mm | Lochbild Achsgetriebe: quer +-, vorläufig (Hülle +-24,86 mm) |
| `ql_dx` | `18 mm` | 18,00 mm | Querlenkerbock: Mitte Fußfläche vor bzw. hinter der Achse, vorläufig (Fenster zwischen Wellenraum und Zahnradabdeckung/Dämpfer); Anlenkachse parallel X angenommen |
| `ql_y` | `35 mm` | 35,00 mm | Querlenkerbock: Mitte Fußfläche quer, vorläufig, neben dem Getriebe (Hülle +-24,86) |
| `ql_l` | `10 mm` | 10,00 mm | Querlenkerbock: Fußfläche längs, vorläufig |
| `ql_b` | `16 mm` | 16,00 mm | Querlenkerbock: Fußfläche quer, vorläufig |
| `ql_h` | `15 mm` | 15,00 mm | Querlenkerbock: Höhe des reservierten Quaders (MECH-CHA-020: 15 mm, unter den Diff-Bechern ab Z 46,3) |
| `lk_l` | `8 mm` | 8,00 mm | Lagerbock Lenkhebelsystem: Fußfläche längs, vorläufig |
| `lk_b` | `16 mm` | 16,00 mm | Lagerbock Lenkhebelsystem: Fußfläche quer, vorläufig |
| `lk_h` | `15 mm` | 15,00 mm | Lagerbock Lenkhebelsystem: Höhe des reservierten Quaders, vorläufig |
| `lk_x` | `xt60_x + xt60_b / 2 + 1 mm + lk_l / 2` | 94,50 mm | Lagerbock Lenkhebel links: Mitte längs, vorläufig, 1 mm vor dem XT60 und hinter Vorderachsgetriebe/Dämpfer |
| `lk_x_rechts` | `92.75 mm` | 92,75 mm | Lagerbock Lenkhebel rechts: Mitte längs, vorläufig; Fassung 3: festgehalten auf Fassung 2 (MECH-CHA-024), vorher `achse_x - daempfer_dx - daempfer_d/2 - 2 mm - lk_l/2`; Dämpfer-Hülle seit Skelett v19 ab X 100,5; nicht über X 97,75 hinaus |
| `lk_y_links` | `35 mm` | 35,00 mm | Lagerbock Lenkhebel links: Mitte quer, vorläufig (zwischen Getriebe-Hülle 24,86 und Dämpfer 44,75) |
| `lk_y_rechts` | `51 mm` | 51,00 mm | Lagerbock Lenkhebel rechts: Mitte quer (Betrag, Y negativ), vorläufig, außerhalb Servo und Servohalter |
| `gp_sh_x_hinten` | `servo_x - servo_l / 2 - 4 mm` | 34,60 mm | Lochbild Servohalter: Reihe hinter dem Servo, vorläufig (Fassung 2: 53,20) |
| `gp_sh_dy` | `5 mm` | 5,00 mm | Lochbild Servohalter: hinten quer zur Servomitte +-, vorläufig |
| `gp_sh_y_aussen` | `max(servo_y - servo_b / 2 - 5 mm; ubec_y + ubec_b / 2 + gp_rand)` | −32,70 mm | Lochbild Servohalter: Reihe rechts neben dem Servo, vorläufig; Fassung 3: 5 mm neben dem Servo, aber mindestens gp_rand zum UBEC (Nutzerentscheidung 2026-12-28; Fassung 2: −37,20) |
| `gp_sh_x_vorne` | `servo_x + servo_l / 2 - 2.5 mm` | 76,40 mm | Lochbild Servohalter: vorderes Loch rechts, vorläufig (Fassung 2: 95,00) |
| `gp_sh_dx` | `10 mm` | 10,00 mm | Lochbild Servohalter: Abstand der Löcher rechts längs, vorläufig |
| `gp_mh_dx` | `17.1 mm` | 17,10 mm | Lochbild Motorhalter: Lochreihe vor dem Motorflansch; Fassung 3: 17,1 mm, hält X −71 (MECH-CHA-024, Mittelantrieb Fassung 2 `ma_gp_mh_x`); Flansch seit Skelett v19 bei X −88,1 (vorher 4 mm bei Flansch −75) |
| `gp_mh_x` | `motor_flansch_x + gp_mh_dx` | −71,00 mm | abgeleitet: Lochreihe Motorhalter längs |
| `gp_mh_dy` | `12 mm` | 12,00 mm | Lochbild Motorhalter: quer zur Motorachse +-, vorläufig (3 Löcher) |
| `gp_db_x` | `achse_x + 29.5 mm` | 162,50 mm | Kopie Schnittstelle: Außenseite der Dämpferbrücken vorne/hinten (±), Vorderachse v8 `va_fs_x_v + va_db_dicke` = 162,5, Hinterachse v14 X −162,5; folgt `achse_x`, ändert sich eine Brücke, von Hand nachziehen (MECH-CHA-007) |
| `gp_ende_einsatz_d` | `4 mm` | 4,00 mm | Lochreihe Rammschutz/Karosseriehalter: Einsatzbohrung im Träger für den Mindestabstand zur Dämpferbrücke; fest, damit die Lochreihe X ±169,35 bleibt (Entscheidung 2026-12-31, Platten schon gedruckt) |
| `gp_ende_db_abstand` | `gp_ende_einsatz_d / 2 + gp_wand_min + 1 mm` | 4,20 mm | Lochreihe Rammschutz/Karosseriehalter: Mindestabstand Lochachse zur Dämpferbrücke = Gewindeeinsatz/2 + Wand + 1 mm Luft (Nutzerentscheidung 2026-11-13, MECH-CHA-007) |
| `gp_ende_loch_x` | `( gp_db_x + gp_ende_db_abstand + gp_ende_x - gp_rand ) / 2` | 169,35 mm | abgeleitet: Lochreihe Rammschutz und Karosseriehalter (±), mittig zwischen Brücke + `gp_ende_db_abstand` und Plattenende − `gp_rand` (gleiche Reserve zu beiden Grenzen, MECH-CHA-007) |
| `gp_ende_loch_reserve` | `( gp_ende_x - gp_rand - gp_db_x - gp_ende_db_abstand ) / 2` | 2,65 mm | Prüfmaß: Reserve der Lochreihe zu beiden Grenzen (Brücke + 4,2 und Rand 5), muss ≥ 0 sein |
| `gp_ramm_y` | `8 mm` | 8,00 mm | Lochbild Rammschutz vorne/hinten: quer +-, vorläufig |
| `gp_karo_y` | `22 mm` | 22,00 mm | Lochbild Karosseriehalter vorne/hinten: quer +-, vorläufig |
| `akku_spiel` | `1 mm` | 1,00 mm | Akkuschacht: Spiel je Seite (MECH-CHA-010) |
| `akku_anschlag_b` | `8 mm` | 8,00 mm | Akkuanschlag: Breite (Einsatz 4 mm + 2 x 2 mm Wand), vorläufig |
| `akku_anschlag_h` | `10 mm` | 10,00 mm | Akkuanschlag: Höhe über der Grundplatte, vorläufig |
| `akku_anschlag_r` | `1.5 mm` | 1,50 mm | Akkuanschlag: Kantenradius zum Akku (LiPo-Schutz, >= 1 mm) |
| `akku_einsatz_d` | `4.1 mm` | 4,10 mm | Akkuanschläge: Bohrung Gewindeeinsatz M3 (ruthex RX-M3x5.7), Löcher senkrecht; 4,1 mm nach Passungsprobe ES (PETG, 2026-12-31, Nutzerentscheidung) |
| `gp_ms_einsatz_d` | `4.1 mm` | 4,10 mm | Mittelstütze: Bohrung Gewindeeinsatz M3 (ruthex RX-M3x5.7); Löcher liegen im Druck waagerecht, 4,1 mm nach Passungsprobe EW (PETG, 2026-12-31) |
| `akku_einsatz_t` | `6 mm` | 6,00 mm | Gewindeeinsatz M3 kurz: Bohrtiefe, vorläufig (Einsatz ca. 3 mm + Platz für das Schraubenende), am Teil messen. **Kommentar im Modell veraltet:** der ruthex-Einsatz ist 5,7 mm lang; Tiefe aus Probe ET, Kommentar dann nachziehen |
| `akku_anschlag_l` | `60 mm` | 60,00 mm | Akkuanschlag links/rechts: Länge, vorläufig |
| `akku_anschlag_dx` | `20 mm` | 20,00 mm | Akkuanschlag links/rechts: Lochabstand längs (3 Löcher, mittleres bei teilung_x im Stoß) |
| `akku_anschlag_x` | `teilung_x` | 0,00 mm | Akkuanschlag links/rechts: Mitte längs = Stoß (mittleres Loch klemmt die Überlappung) |
| `akku_anschlag_links_y` | `akku_y_innen + akku_b + akku_spiel + akku_anschlag_b / 2` | 63,00 mm | abgeleitet: Akkuanschlag links (außen) Mitte quer |
| `akku_anschlag_rechts_y` | `akku_y_innen - akku_spiel - akku_anschlag_b / 2` | 7,00 mm | abgeleitet: Akkuanschlag rechts (innen) Mitte quer, unter der Kardanwelle (Z 29...39 < 46,6) |
| `akku_anschlag_vh_l` | `20 mm` | 20,00 mm | Akkuanschlag hinten: Länge quer, vorläufig (vorne seit Fassung 3 `akku_anschlag_vorne_l`) |
| `akku_anschlag_vorne_l` | `17 mm` | 17,00 mm | Akkuanschlag vorne: Länge quer, Fassung 3 rechts neben dem XT60 (Nutzerentscheidung 2026-12-28), 2 mm Wand um die Einsätze |
| `akku_anschlag_vh_dy` | `gp_paar_d / 2` | 4,50 mm | Akkuanschlag vorne/hinten: Löcher quer +- |
| `akku_anschlag_vorne_x` | `akku_x + akku_l / 2 + akku_spiel + akku_anschlag_b / 2` | 74,00 mm | abgeleitet: Akkuanschlag vorne Mitte längs; dasselbe Lochbild nutzt der vordere Akkubügel-Pfosten, der den Anschlag später ersetzt (Entscheidungen 2026-10-28 und 2026-12-28) |
| `akku_anschlag_vorne_y` | `xt60_y - xt60_l / 2 - 1 mm - akku_anschlag_vorne_l / 2` | 10,10 mm | abgeleitet: Akkuanschlag vorne Mitte quer, Fassung 3 rechts neben dem XT60 mit 1 mm Luft (Nutzerentscheidung 2026-12-28); dasselbe Lochbild nutzt der vordere Akkubügel-Pfosten (Nutzerentscheidung 2026-12-28, Review 1) |
| `akku_anschlag_hinten_x` | `akku_x - akku_l / 2 - akku_spiel - akku_anschlag_b / 2` | −74,00 mm | abgeleitet: Akkuanschlag hinten Mitte längs |
| `akku_anschlag_hinten_y` | `akku_y` | 35,00 mm | Akkuanschlag hinten: Mitte quer = Akkumitte |
| `akku_pfosten_dx` | `10 mm` | 10,00 mm | Lochbild Akkubügel-Pfosten hinten: hinter den Löchern des hinteren Anschlags; der vordere Pfosten nutzt das Lochbild des Anschlags vorne (Entscheidungen 2026-10-28 und 2026-12-28) |
| `akku_pfosten_x` | `akku_anschlag_hinten_x - akku_pfosten_dx` | −84,00 mm | abgeleitet: Lochbild Akkubügel-Pfosten hinten längs |
| `ms_x` | `teilung_x` | 0,00 mm | Mittelstütze: Mitte längs = Stoß (MECH-CHA-021) |
| `ms_l` | `teilung_ueberlappung` | 30,00 mm | Mittelstütze: Fuß längs = Überlappung des Stoßes |
| `ms_y_innen` | `-11 mm` | −11,00 mm | Mittelstütze: Seite zur Kardanwelle; Fassung 3: festgehalten auf Fassung 2 (MECH-CHA-024), vorher `-(kardan_becher_d/2 + 1 mm)`; Becher seit Skelett v19 Ø 11,5 statt 20 |
| `ms_y_aussen` | `regler_y + regler_b / 2 + 1 mm` | −31,00 mm | abgeleitet: Mittelstütze Seite zum Regler (1 mm Abstand) |
| `ms_y_mitte` | `( ms_y_innen + ms_y_aussen ) / 2` | −21,00 mm | abgeleitet: Mittelstütze Mitte quer |
| `ms_fuss_h` | `8 mm` | 8,00 mm | Mittelstütze: Höhe Fuß (Einsätze von unten), vorläufig |
| `ms_kopf_h` | `8 mm` | 8,00 mm | Mittelstütze: Höhe Kopf (Einsätze von oben), vorläufig |
| `ms_kopf_l` | `20 mm` | 20,00 mm | Mittelstütze: Kopf längs, vorläufig |
| `ms_steg_b` | `8 mm` | 8,00 mm | Mittelstütze: Steg längs, vorläufig |
| `ms_r` | `2 mm` | 2,00 mm | Mittelstütze: Radius der Innenecken des Profils |
| `ms_loch_dx` | `teilung_ueberlappung / 2 - gp_rand` | 10,00 mm | abgeleitet: Mittelstütze Löcher unten längs +- (im Stoß, gp_rand zur Stufe) |
| `ms_loch_dy` | `5 mm` | 5,00 mm | Mittelstütze: Löcher quer +- zur Mitte (unten und oben) |
| `od_staerke` | `3 mm` | 3,00 mm | Oberdeck: Dicke, vorläufig (wie 1:10-Oberdecks 2,5-3 mm) (MECH-CHA-006) |
| `od_luft` | `1 mm` | 1,00 mm | Oberdeck: Mindestabstand zu den Hüllkörpern (MECH-CHA-011) |
| `od_z` | `antrieb_z + abdeckung_r + od_luft` | 84,20 mm | abgeleitet: Unterkante Oberdeck = Oberkante Zahnradabdeckung + Luft; Vorgabe Auflagehöhe für Getriebegehäuse und Mittelstütze |
| `od_halb_b` | `akku_y_innen - 2 mm` | 10,00 mm | Oberdeck: halbe Breite, 2 mm Abstand zum Akku-Entnahmeweg |
| `od_getriebe_dx` | `18 mm` | 18,00 mm | Oberdeck: Befestigung auf den Achsgetrieben, Abstand zur Achse nach innen |
| `od_loch_y` | `5 mm` | 5,00 mm | Oberdeck: Befestigungslöcher auf den Getrieben quer +- |
| `od_ueberstand` | `7 mm` | 7,00 mm | Oberdeck: Überstand über die äußeren Löcher |
| `od_eckradius` | `5 mm` | 5,00 mm | Oberdeck: Eckradius außen |
| `od_lasche_r` | `3 mm` | 3,00 mm | Oberdeck: Radius an der Lasche zur Mittelstütze (fräsgerecht >= 1,5 mm) |
| `gp_achse_y` | `ql_y + ql_b / 2 + gp_fuss_rand` | 46,00 mm | abgeleitet: halbe Plattenbreite an den Achsen (Querlenkerböcke neben dem Getriebe) |
| `gp_mitte_hinten_x` | `akku_pfosten_x - gp_rand - 1 mm` | −90,00 mm | abgeleitet: Beginn breiter Mittelteil hinten (hinter dem Lochbild Bügelpfosten hinten) |
| `gp_zugabe_links` | `akku_spiel + akku_anschlag_b + 3 mm` | 12,00 mm | Grundplatte: Verbreiterung links neben dem Akku für Anschlag und Bügelpfosten (Entscheidung 2026-10-27) |
| `gp_links_breit` | `platte_links + gp_zugabe_links` | 70,00 mm | abgeleitet: Außenkante links im Akkubereich |
| `gp_links_vorne_x` | `akku_anschlag_vorne_x + akku_anschlag_b / 2 + 4 mm` | 82,00 mm | abgeleitet: Vorderkante der Verbreiterung links (vor dem vorderen Anschlag, Abstand Radraum vorne links >= 5 mm) |
| `gp_rechts_lk` | `lk_y_rechts + lk_b / 2 + gp_fuss_rand` | 62,00 mm | abgeleitet: Plattenkante rechts am Lagerbock Lenkhebel rechts (Betrag) |
| `gp_lk_ende_x` | `lk_x_rechts + lk_l / 2 + gp_fuss_rand` | 99,75 mm | abgeleitet: Ende des Absatzes rechts am Lagerbock Lenkhebel rechts |
| `gp_tasche_rand` | `3 mm` | 3,00 mm | Erleichterungstasche: Abstand zu den Fußflächen der Querlenkerböcke (MECH-CHA-019) |
| `gp_tasche_r` | `2 mm` | 2,00 mm | Erleichterungstasche: Eckradius, fräsgerecht >= 1,5 mm (MECH-CHA-019) |

## Probemontage (MECH-CHA-015, vom Nutzer auszufüllen)

Teile in PETG drucken, Einsätze in Anschläge und Mittelstütze einschmelzen und mit den vorhandenen Zukauf- und Bausatzteilen montieren.

| Prüfpunkt | Soll | Ergebnis |
|---|---|---|
| Zungen passen ohne Kraft in die Stufen des anderen Teils (Fügespiel 0,2 mm je Stufe, siehe [Stoß](#stoß-mech-cha-003)); 15 Stoßbohrungen fluchten | ja | |
| Spalt an den Stufen nach dem Verschrauben (Fühlerlehre, Ober- und Unterseite) | ≈ 0,2 mm, kein Klemmen | |
| Stoß verschraubt (Mittelstütze 4 × M3 × 8, Anschläge links/rechts je mittleres Loch), Versatz an den Stufen | ≤ 0,3 mm | |
| Stoß ohne Adapterplatten der Elektronik: klafft er unter dem Akku oder am linken Rand? (Anschläge links/rechts sind tragend) | kein Spalt | |
| Unterseite im Stoß flach, Schraubenköpfe bündig | ja | |
| Anschläge und Mittelstütze liegen nach dem Einschmelzen der Einsätze plan auf | ja | |
| Einsätze in der Mittelstütze (waagerecht gedruckte Löcher) sitzen gerade und halten beim Anziehen der M3-Schrauben | ja | |
| Akku sitzt im Schacht zwischen den vier Anschlägen | Spiel ≈ 1 mm je Seite | |
| Akku von hinten kräftig nach vorne gegen den vorderen Anschlag stoßen (Anlage nur 6,6 mm, Y 12…18,6, Fassung 3): verdreht er sich um den Anschlag oder rutscht er links am Anschlag vorbei? | kein Verdrehen, Akku bleibt zwischen den Anschlägen links/rechts | |
| Akku lässt sich nach oben entnehmen | ohne Werkzeug | |
| Oberdeck liegt auf der Mittelstütze auf (Getriebegehäuse folgen mit den Achsen) | ja | |
| Rasterbohrungen und Lochbilder treffen M3-Schrauben ohne Nacharbeit | ja | |
| Slicer: Teile liegen ohne Skalierung im Bauraum, keine Stützen nötig | ja | |
| Masse gewogen (Grundplatte + Oberdeck + Mittelstütze + Anschläge) | ≤ 255 g | |
| Durchbiegung unter 20 N in der Mitte, Auflage an beiden Achsen (MECH-CHA-016) | ≤ 2 mm | |

Fotos: in `docs/images/` ablegen und hier einbinden.

## Historie

- **Fassung 1** (2026-10-27/28, PR #6, Commit `0a0ae17`, Design-Version 7, Skelett v6): auf dem Skelett mit dem Layout des früheren Spenders TLR 22X-4. Grundplatte 335,5 × 166 mm, Stoß bei X 35…65 mm mit 6 Stoßschrauben und Stoppmuttern, Oberdeck 30 mm breit auf Hinterachsgetriebe, Mittelschott und Vorderachsgetriebe (Unterkante Z 84,17), Querlenkerböcke unter den Getriebe-Hüllen, 105 Bohrungen. Wurde nach dem Plattformwechsel auf den Tamiya TT-02B (2026-10-28) verworfen.
- **Fassung 2** (2026-10-31, Design-Versionen 8 und 9): Neuaufbau auf dem TT-02B-Skelett v10 (dieses Dokument). Neu: Verlängerung vorne und hinten, Querlenkerböcke neben den Getrieben, Mittelstütze statt Mittelschott, Lochbild Lenkhebelsystem, Stoß ohne Muttern, Erleichterungstaschen.
- **Review 1** (2026-10-31, Design-Version 10, Skelett v11/v12): Parametertest mit dem Skelett (`radstand` 280 mm) nachgeholt; dabei `raster_nx` aus dem Umriss abgeleitet. Lenkhebel-Lagerbock rechts mit eigener Lage `lk_x_rechts` 1,75 mm nach hinten (2 mm statt 0,25 mm zur Dämpfer-Hülle). Doku: Stoß (tragende Anschläge, offenes Fügespiel), Steifigkeitsabschätzung, Vorgaben Mittelantrieb und Elektronikhalter, Probemontage-Liste.
- **Fügespiel** (2026-10-31, Design-Version 11, Nutzerentscheidung nach Review 1): `stoss_spiel` 0,2 mm an den Stufenflächen der Druckteile, Randabstand dort ≥ 4,8 mm (Ausnahme MECH-CHA-008). Bild „Mit Skelett“ erneuert (Lenkhebel-Lagerbock rechts in neuer Lage), Detailbild Stoß ergänzt.
- **Überstand 20 mm** (2026-11-13, Design-Version 12, Nutzerentscheidung aus der Umsetzung „Karosseriehalter und Rammschutz“): `gp_ueberstand` 15 → 20 mm, Lochreihe Rammschutz/Karosseriehalter von X ±164,5 (2,0 mm vor den Dämpferbrücken) nach X ±169,35 (6,85 mm). Platte 354 × 144 mm, Druckteile 191,8 × 144 mm, Druckmasse 251,6 g. Bilder oben/unten/iso/mit Skelett erneuert; das Detailbild Stoß und das Bild zum Parametertest stammen aus Version 11 bzw. 10.
- **Fassung 3** (2026-12-28, Design-Version 13, Skelett v21, Nutzerentscheidungen 2026-12-28): Ableitung auf Skelett v21 (Messwerte des Bausatzes). Servohalter-Lochbild an die neue Servo-Lage (34,6 / −22,85; −12,85; 66,4 und 76,4 / −32,7), rechte Reihe mindestens 5 mm neben dem UBEC. Vorderer Akkuanschlag rechts neben das XT60 (74 / 5,6; 14,6), weil das XT60 jetzt am alten Ort liegt. Alle anderen 101 Lochmitten, die Fußflächen, Oberdeck, Mittelstütze und die hintere Plattenhälfte unverändert (`gp_rechts_vorne_x`, `ms_y_innen`, `lk_x_rechts` fest, `gp_mh_dx` 17,1 mm). Neue STL: Grundplatte vorne, Akkuanschlag vorne. Bilder oben/unten/iso/mit Skelett erneuert, Detailbild vorne neu.
- **Einsatzbohrung nach Passungsprobe ES** (2026-12-31, Design-Version 15, Nutzerentscheidung): `akku_einsatz_d` 4,0 → 4,1 mm (nur Akkuanschläge), neue Parameter `gp_ms_einsatz_d` (Mittelstütze, bis zur Probe EW 4,0) und `gp_ende_einsatz_d` (Lochreihe Rammschutz/Karosseriehalter bleibt X ±169,35). Neue STL: die vier Akkuanschläge. Grundplatte, Oberdeck und Mittelstütze unverändert.
- **Einsatzbohrung Mittelstütze nach Passungsprobe EW** (2026-12-31, Design-Version 16, Nutzerangabe): `gp_ms_einsatz_d` 4,0 → 4,1 mm. Neue STL: Mittelstütze. Grundplatte, Oberdeck und Akkuanschläge unverändert.
- **Fassung 3, Review 1** (2026-12-28, Design-Version 14, nur Parameterkommentare, Geometrie und STL unverändert): Nutzerentscheidung, dass der vordere Akkubügel-Pfosten das Lochbild des vorderen Anschlags nutzt. Vorgaben an „Vorderachse Fassung 2“ (Kopien `va_lk_x_rechts`, `va_sh_y_aussen`, `va_fs_y`) und „Elektronikhalter“ (Pfosten bei Y ≥ 6,75 über Z 50,9, XT60 über dem Plattenrand vorne links) ergänzt, Prüfpunkt „Akku verdreht sich am vorderen Anschlag“ in der Probemontage, Randabstand der neuen Löcher gemessen, veraltete Kommentare korrigiert.
