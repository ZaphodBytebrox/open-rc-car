# Vorderachse und Lenkung

- **Anforderungen:** `docs/anforderungen/vorderachse.md` (Kürzel VAC, Fassung 2)
- **Fusion:** Projekt „open-rc-car“, Design „open-rc-car-vorderachse“, **Version 16** (Fassung 2 mit den Messwerten des Bausatzes, nach Review 4), abgeleitet von „open-rc-car-skelett“ **v23** (maßgleich mit v21 und v19; v22 = Radstand-Test 280 mm) und „open-rc-car-grundplatte“ **v14** (Fassung 3). Verweise im Dokument geprüft: `documentReferences` = Skelett v23, Grundplatte v14. Version 16 unterscheidet sich von Version 15 nur in sechs Parameterkommentaren (Review 4); Ausdrücke, Werte, Zeitleiste (911 Elemente, ohne Fehler) und alle 95 Körper (Volumen, Hüllquader) sind gleich. Version 15 unterscheidet sich von Version 14 nur im Senkungsboden der Hornschrauben in der Saver-Nabe (Z 74,7 statt 75,0, `va_sv_senk_z`) und in zwei Parameterkommentaren; Versionsbeschreibung in Fusion gesetzt (die von Version 14 lautet nur „Wird auf open-rc-car-vorderachse aktualisiert“). Version 14 ist der Stand nach Review 2. Version 13 ist der Stand nach Review 1 (Saver-Arm in Ruhe bis Z 83,0, ausgerastet 0,2 mm unter dem Oberdeck); Version 14 unterscheidet sich nur darin (Saver-Kugel, -Arm und Nabenoberkante 1 mm tiefer, `va_sv_v_z`). Version 12 hat dieselbe Geometrie wie 13 (in 13 ist nur der Kommentar von `va_fs_y` angepasst). Version 11 ist der Stand vor Review 1 (Saver-Nocken unter den Hornschrauben, Wände an Gewindeeinsätzen < 1,2 mm); Version 10 ist derselbe Stand mit unterem Achsschenkelarm 10 statt 12 mm. Fassung 1 (vorläufige Maße) ist **Version 8**; ihre Dokumentation steht in der Git-Historie (PR #11, Nachträge PR #12).
- **Version 9** (2026-11-08, 20 Minuten nach Version 8): gleiche 400 Parameter (Ausdrücke identisch mit der Parameterliste von Fassung 1), gleiche Zeitleiste (911 Elemente), gleiche Verweise (Skelett v14, Grundplatte v11), Körpervolumen gleich den STL von Version 8. Nur die Sichtbarkeit ist anders (fast alle Komponenten ausgeblendet). Version 9 ist also geometrisch Version 8; Fassung 2 baut auf ihr auf.
- **Exporte:** `cad/fusion/vorderachse.f3d` aus **Version 16** (nach dem Speichern exportiert). `cad/step/vorderachse.step` (nur die 19 Druckteile) und die 19 STL in `print/stl/` stammen aus Version 15 und gelten unverändert für Version 16: nach dem Speichern von Version 16 neu in einen Prüfordner exportiert und verglichen, STEP im Datenteil byte-gleich (nur Dateiname und Zeitstempel im Kopf anders), 16 STL byte-gleich, bei 3 STL (`lenkung-servo-saver-arm`, `-saver-nabe`, `lenkung-umlenkhebel-rechts`) alle Eckpunkte identisch und nur einzelne Normalen um < 1e-14 verschieden. Deshalb nicht neu eingecheckt. Alle STL geschlossen (0 offene Kanten). (Version 15: gegenüber Version 14 hatte sich nur `lenkung-servo-saver-nabe.stl` geändert.)
- **Stand:** 2026-12-29 (Review 1 bis 6 eingearbeitet; Review 5 und 6 nur Doku und Stückliste, Design weiter Version 16)

> **Fassung 2 (2026-12-28):** Die vorläufigen Bausatzmaße sind durch die Messwerte ersetzt ([`messwerte-bausatz.md`](messwerte-bausatz.md), Runden 1–4), die Ableitungen zeigen auf Skelett v23 und Grundplatte v14. Geändert: Rad Ø 83 / 31 (Radmitte Z 41,5), Felge innen 52, Radachse N1 (Becher 18, M4, Anlage B4 11,7, Lage nach Skelett geschätzt), Dämpfer 69 / Hub 18 mit Auge 7/4, Kugelkopf MB8 (Kugelmitte 4,5), Pfanne nach Ersatzmaß C3 (Ø 8, 3,0 über der Kugelmitte). **Servo an der Lage aus Skelett v21** (X 38,6…78,9 / Y −27,95…−7,75) mit **Abtrieb hinten**, neuer Servohalter auf dem Lochbild der Grundplatte Fassung 3, **Servo-Anlenkung als Parallelogramm** mit dem rechten Umlenkhebel (Kugel hängend unter dem Hebel), Lenkgestänge-Arme um ca. 15° gedreht (die Getriebe-Hülle beginnt jetzt bei X 80,4), Dämpferbrücke höher (Dämpfer oben Z 101,5), Bodenfreiheit mit kurzem Einsatz im unteren Kingpin-Auge und 3,5 mm dünnem C-Hub-Ohr. Radstand-Test mit Skelett v22/v23 bestanden.

> **Nach Review 1 (2026-12-29, Version 13):** Rastnocken des Servo-Savers auf die Armachse gedreht (90° zum Schraubenbild des Horns, vorher lagen die Senkungen genau auf den Nocken), Nabe unter dem Arm Ø 24,6 mit den Hornschrauben auf r 8,1, Kerben im Arm mit 1,3 mm Wand zur Zapfenbohrung; Bodenschienen des Frontschotts **Y ±21,2** (Wand 1,2 mm an den Einsätzen Y ±18, Nutzerentscheidung 2026-12-29); Servohalter hinten bis X 30,8 und vorne bis X 86,7 verlängert (Wand 1,2 mm an den Laschen-Einsätzen); am C-Hub liegen Steg und Arm unten 0,6 mm über der Unterseite des gekippten Kingpin-Ohrs (Wand 1,95 mm statt 0,77 mm). Wände an allen 101 Bohrungen der 19 Druckteile neu gemessen (alle ≥ 1,2 mm, siehe [Druckhinweise](#druckhinweise-mech-vac-016)).

> **Nach Review 2 (2026-12-29, Version 14):** Der Saver-Arm hebt sich beim Ausrasten um die Nockenhöhe (1 mm). In Version 13 lag er in Ruhe bei Z 83,0 und kam ausgerastet bis Z 84,0, also 0,2 mm an das Oberdeck (Z 84,2) und über die Grenze Z 83,2. Jetzt ist der Hub in die Höhe eingerechnet: `va_sv_v_z = va_od_z − 1,2 − va_sv_rippe_h − va_sv_arm_h − va_kugel_h` = **73,5** (vorher 74,5). Arm in Ruhe Z 78,0…82,0 (2,20 mm zum Oberdeck), ausgerastet bis **Z 83,0 (1,20 mm)**; die Nabe ist oben 1 mm niedriger (Z 69,2…78), Senkungen, Nocken, Zapfen, Feder und Schraube wandern mit. Servo-Anlenkung, Parallelogramm, Lenkwinkel und Saver-Rechnung bleiben gleich (siehe [Servo-Saver](#servo-saver-mech-vac-010)).

> **Nach Review 3 (2026-12-29, Version 15):** Der Senkungsboden der Hornschrauben liegt jetzt als Parameter `va_sv_senk_z` = `va_sv_z0 − va_horn_arm_t + va_horn_schraube_l` = **Z 74,7** (vorher fest `va_sv_arm_z0 − 3 mm` = 75,0). Damit greift M3 × 8 die vollen 2,5 mm des Hornarms (Z 66,7…69,2) und endet bündig mit der Unterseite des Horns; bis zum Servogehäuse bleiben 0,5 mm (`va_horn_spalt`). Der Hinweis auf M3 × 10 entfällt (stünde 1,7 mm unter dem Horn vor). Wände an Senkung und Nabe neu gemessen, unverändert (1,20 / 1,30 / 1,50 mm), Senkungsboden ↔ Aussparung der Hornnabe 2,80 mm (Version 14: 3,10). Außerdem: Servo-Anlenkung überall mit der räumlichen Länge **57,71 mm Kugelmitte–Kugelmitte** (55,05 mm im Grundriss), Gewindestange neu gerechnet (ca. 39 mm), Montage- und Einstellschritt nachgezogen; Reste von Version 13 in Doku, Parameterkommentar und `docs/plan.md` angeglichen; Tabelle „Gewollte Überschneidungen“ für die Wellenräume mit Konstruktionslage und Maximum über alle 9 Stellungen.

> **Nach Review 4 (2026-12-29, Version 16):** Keine Geometrieänderung. Stückliste: Pos. 17 zählt jetzt die 2 Hornschrauben mit (Vorderachse 8 Stk, zusammen 25 von 30), die Vorspannschraube M3 × 12 des Savers hat eine eigene Position (Pos. 109), ebenso die Kingpin-Passscheiben 4 × 8 (Pos. 110); Pos. 29 zählt vorne 12 Scheiben (3 je Dämpferauge oben und unten) statt 4. Montageschritte 2–7 nennen die Stücklisten-Positionen, Schritt 7 auch die Oberdeck-Schrauben. Sechs veraltete Parameterkommentare berichtigt (`va_ulh_u_z`, `va_ulh_u_h`, `va_sh_x_hinten`, `va_sh_x_vorne`, `va_sa_l`, `va_fs_y`; alle 414 Kommentare skriptgesteuert auf Zahlen in Klammern und nach „=“ gegen den Wert geprüft). Messung in Einstellschritt 8 eindeutig beschrieben, *a* = 9,38 mm stimmig mit Fassung 1, Tabelle „Gewollte Überschneidungen“ um Knochen-Hülle ↔ Wellenraum vorne ergänzt.

> **Nach Review 5 (2026-12-29, Version 16):** Keine Geometrieänderung, nur Doku und Stückliste. Kingpins ohne flüssige Schraubensicherung (Achsschenkel PC, Pos. 67): Passschraube auf Anschlag des Bundes am Messingeinsatz anziehen, nach den ersten Fahrten nachziehen. Kontermuttern der Gewindestangen (Stoppmutter M3, Pos. 28, zusammen 11), Abtriebsschraube des Horns in Schritt 7 vor der Nabe, Pfannen von 54539 bei Lieferung zählen (gebraucht 12, angegeben 7).

> **Nach Review 6 (2026-12-29, Version 16):** Keine Geometrieänderung, nur Doku und Stückliste. **Kingpin-Passscheiben neu ausgelegt:** Die Luft 0,2 mm zwischen Ohr und Auge liegt im Modell schon innen auf beiden Seiten, die Scheiben kommen deshalb **unter den Kopf**. Axialspiel = Σ (Bund − Scheibe − Ohr) − 0,4 mm; mit den Scheiben aus Review 4/5 (0,8 / 0,3 bzw. 1,3 mm) war es 0, das C-Hub wurde eingeklemmt. Jetzt ca. 0,2 mm: oben Scheibe **0,7** (Bund 5), unten **0,2** (Bund 4) bzw. **1,2** (Bund 5), aus den Stärken 0,1/0,2/0,3/0,5/1,0 von DIN 988 4 × 8 stapelbar. Einsätze bündig zur Ohrseite einpressen. **Gewindelänge** der Kingpins begrenzt: unten ≤ 4 mm, oben ≤ 6 mm (Becher der Radachse 0,50 bzw. 1,79 mm hinter den Augen). **Abtriebsschraube des Horns:** höchstens 0,2 mm über der Hornnabe, sonst Aussparung über `va_horn_h` vertiefen. **Bodenfreiheit** mit Scheibe unter dem Kopf: Z 20,96 (Bund 4) bzw. 19,96 (Bund 5, Restabweichung 0,04 mm). Kontermutter beim Zusammenschrauben der Gewindestangen (Schritt 6), fehlende Pfannen aus Pos. 11 oder nachkaufen.

Die gelenkte, in v1 nicht angetriebene Vorderachse des 2WD-Prototyps: Frontschott als Platzhalter für das spätere Vorderachsgetriebe, vier Querlenkerböcke, zwei untere Querlenker, zwei C-Hubs mit festem Nachlauf, zwei Achsschenkel auf Kingpin-Passschrauben M3, Dämpferbrücke vor dem Schott mit den CVA-Dämpfern davor, einstellbare Sturzstangen (Spannschloss 54539). Die Lenkung besteht aus zwei Umlenkhebeln auf den Lagerböcken der Grundplatte (je 2 Lager 5x8x2,5), dem Lenkgestänge zwischen den Umlenkhebeln, zwei Spurstangen (54539), der Servo-Anlenkung und einem gedruckten Servo-Saver mit Rastnocken und Druckfeder auf einem Alu-Servohorn 25Z. Die Bausatzmaße sind gemessen; vorläufig bleiben die Zukaufteile (Servo-Laschen und Abtrieb, Alu-Horn, Kingpin, Saver-Feder, Pfannen 54539, Einsätze) und die geschätzte Lage der Radachse im Rad (Messpunkte unten).

![Vorderachse isometrisch](images/vorderachse-iso.png)

*Von vorne rechts oben, Konstruktionslage, ohne Oberdeck. Durchscheinend: Bauraum des Vorderachsgetriebes (Skelett-Hülle, 4WD); darin das Frontschott. Vorne die Dämpferbrücke mit den Dämpfern, hinten (links im Bild) Servo mit Abtrieb hinten, Servohalter, Servo-Saver, Umlenkhebel und Lenkgestänge.*

![Von vorne](images/vorderachse-vorne.png)

*Von vorne, ohne Räder: Querlenker, C-Hubs, Achsschenkel, Sturzstangen zur Dämpferbrücke, Dämpfer (oben 11,8° nach innen geneigt).*

![Von oben](images/vorderachse-oben.png)

*Von oben, Konstruktionslage (vorne ist oben, links im Bild ist die linke Fahrzeugseite mit dem XT60, rechts der UBEC).*

![Lenkung von oben](images/vorderachse-lenkung-oben.png)

*Lenkhebelsystem von oben: Umlenkhebel links (Y 35) und rechts (Y −51) auf den Lagerböcken, Lenkgestänge hinter der Getriebe-Hülle quer über das Servo, Servo-Saver auf dem Abtrieb hinten am Servo, Servo-Anlenkung vom Saver-Arm (nach hinten rechts) zum rechten Umlenkhebel (Parallelogramm), Spurstangen nach außen.*

## Ergebnis

| Teil | Komponente | Hüllquader X × Y × Z (mm) | Lage X / Y / Z (mm) | Masse PETG 100 % | Masse PC | Datei |
|---|---|---|---|---|---|---|
| Frontschott | `vorderachse-frontschott` | 47,0 × 42,4 × 55,2 | 109,5…156,5 / ±21,2 (über den Bodenschienen ±18,6) / 29,0…84,2 | 28,6 g | 27,1 g | `print/stl/vorderachse-frontschott.stl` |
| Querlenkerbock (4 ×) | `vorderachse-querlenkerbock-links-hinten`, `-links-vorne`, `-rechts-hinten`, `-rechts-vorne` | 10 × 16 × 17,5 | 110…120 bzw. 146…156 / ±27…±43 / 29…46,5 | je 2,9 g | je 2,8 g | `print/stl/vorderachse-querlenkerbock-*.stl` |
| Querlenker links/rechts | `vorderachse-querlenker-links`, `-rechts` | 48,0 × 48,5 × 21,3 | 120,5…168,5 / ±31,5…±80,0 / 23,5…44,8 | je 8,3 g | je 7,8 g | `print/stl/vorderachse-querlenker-links.stl`, `-rechts.stl` |
| C-Hub links/rechts | `vorderachse-c-hub-links`, `-rechts` | 24,4 × 20,5 × 44,1 | 127,6…152,0 / ±72,0…±92,5 / 23,5…67,6 | je 3,6 g | je 3,4 g | `print/stl/vorderachse-c-hub-links.stl`, `-rechts.stl` |
| Achsschenkel links | `lenkung-achsschenkel-links` | 34,2 × 28,4 × 29,9 | 106,9…141,1 / 79,8…108,2 / 27,8…57,7 | 5,7 g | 5,4 g | `print/stl/lenkung-achsschenkel-links.stl` |
| Achsschenkel rechts | `lenkung-achsschenkel-rechts` | 33,0 × 24,6 × 29,9 | 108,0…141,1 / −108,2…−83,6 / 27,8…57,7 | 5,6 g | 5,3 g | `print/stl/lenkung-achsschenkel-rechts.stl` |
| Dämpferbrücke | `vorderachse-daempferbruecke` | 6,0 × 102,0 × 77,5 | 156,5…162,5 / ±51,0 / 31,0…108,5 | 33,3 g | 31,5 g | `print/stl/vorderachse-daempferbruecke.stl` |
| Umlenkhebel links | `lenkung-umlenkhebel-links` | 46,3 × 16,7 × 8,0 | 71,7…117,9 / 29,0…45,7 / 59,7…67,7 | 2,7 g | 2,6 g | `print/stl/lenkung-umlenkhebel-links.stl` |
| Umlenkhebel rechts | `lenkung-umlenkhebel-rechts` | 47,4 × 25,4 × 8,0 | 67,9…115,3 / −67,0…−41,6 / 59,7…67,7 | 3,4 g | 3,2 g | `print/stl/lenkung-umlenkhebel-rechts.stl` |
| Lagerbock links/rechts | `lenkung-lagerbock-links`, `-rechts` | 8,0 × 16,0 × 30,2 | 90,5…98,5 / 27…43 bzw. 88,75…96,75 / −59…−43 / 29…59,2 | je 4,6 g | je 4,3 g | `print/stl/lenkung-lagerbock-links.stl`, `-rechts.stl` |
| Servohalter | `lenkung-servohalter` | 55,9 × 28,2 × 26,0 | 30,8…86,7 / −35,9…−7,75 / 29,0…55,0 | 12,5 g | 11,8 g | `print/stl/lenkung-servohalter.stl` |
| Servo-Saver Nabe | `lenkung-servo-saver-nabe` | 24,6 × 24,6 × 17,8 | Achse 48,8 / −17,85, Z 69,2…87,0 | 5,0 g | 4,7 g | `print/stl/lenkung-servo-saver-nabe.stl` |
| Servo-Saver Arm | `lenkung-servo-saver-arm` | 34,7 × 25,5 × 4,0 | 23,2…57,8 / −34,4…−8,9 / 78,0…82,0 (ausgerastet bis 83,0) | 1,8 g | 1,7 g | `print/stl/lenkung-servo-saver-arm.stl` |
| **Summe Druckteile (19)** | | | | **143,4 g** (≤ 150 g) | 135,5 g | |

Masse = Volumen aus Fusion × 1,27 g/cm³ (PETG, 100 % Füllung, obere Grenze) bzw. × 1,20 g/cm³ (Prusament PC). Volumen gesamt 112,91 cm³ (Version 14: 112,92 cm³, Version 13: 113,38 cm³, Version 11: 110,72 cm³, Fassung 1: 109,69 cm³).

Hüllkörper (kein Druckteil, nur für Kollisions- und Bewegungsprüfung): `vorderachse-rad-*` (Rad 83 × 31 mit Felgeninnenraum Ø 52 bis zur Anlage des Sechskants B4), `vorderachse-radachse-*` (Radachse N1 mit Becher Ø 17 × 18 und Sechskant B4 SW 12 × 5,9), `vorderachse-antriebswelle-*` (Knochen N3 für 4WD, Ø 9 nach Skelett v21), `vorderachse-daempfer-*` (69 / Hub 18, Körper Ø 17, Auge 7 × 4), `vorderachse-sturzstange-*`, `lenkung-spurstange-*`, `lenkung-lenkgestaenge`, `lenkung-servoanlenkung` (Stange Ø 3 mit Kugelpfannen als Zylinder Ø 8 × 6), `lenkung-servo-laschen` (Servolaschen und Abtrieb, das Gehäuse steht im Skelett), `lenkung-servo-horn` (Alu-Horn), `lenkung-servo-saver-feder` (Feder mit Scheibe und Schraube in Einbaulänge). Alle Hüllkörper bewegen sich mit den Stellungsparametern.

## Aufbau in Fusion

- **Ableitungen:** vom Skelett alle 194 Favoriten-Parameter (`<name>_Ref`, hier ohne `_Ref`), die 8 Bezugsebenen und alle 38 Hüllkörper außer `chassis-grundplatte`; von der Grundplatte die Komponenten `chassis-grundplatte`, `chassis-oberdeck`, `chassis-mittelstuetze`, die vier Akkuanschläge und `chassis-fussflaechen`.
- **Umstellen der Ableitungen (Fassung 2):** Die Verknüpfungen zu Skelett v14 und Grundplatte v11 waren nicht mehr auflösbar (`DocumentReference.version`: „InternalValidationError“). `Document.updateAllReferences()` hat beide trotzdem sauber auf die neuesten Versionen gehoben (Skelett v21, Grundplatte v14); anders als bei der Hinterachse musste die Ableitung nicht neu angelegt werden, die Parameter heißen weiter `<name>_Ref` (die neuen Favoriten von v21 kamen dazu, z. B. `daempfer_aus_v`, `radachse_v_ende_y`). Zeitleiste danach 911 Elemente ohne Fehler. Nach dem Radstand-Test zeigt die Skelett-Ableitung auf v23.
- **Grundplatten-Schnittstellen als Kopie** (wie Hinterachse, Nutzerentscheidung 2026-11-01): Die Grundplatte hat keine Favoriten-Parameter. Die Lochbilder und Fußflächen sind als `va_ql_*`, `va_gp_*`, `va_od_*`, `va_lk_*`, `va_sh_*` angelegt (Kommentar „Schnittstelle Grundplatte v14 … von Hand nachziehen“). **Fassung 2:** `va_lk_x_rechts` ist fest 92,75 mm wie `lk_x_rechts` der Grundplatte Fassung 3 (der alte Ausdruck hätte mit Skelett v21 94,0 ergeben), `va_sh_y_aussen` hat denselben max-Ausdruck wie `gp_sh_y_aussen` (mit neuem `va_gp_rand` 5 mm, Ergebnis −32,7 statt −32,95). Übereinstimmung gemessen, siehe [Schnittstellen](#schnittstellen-zur-grundplatte).
- **Körper** wie in Skelett und Hinterachse: voll bestimmte Skizzen im Komponentenursprung, symmetrische Extrusion, Verschieben/Drehen mit Ausdrücken, Bohrungen und Einsätze als Werkzeugkörper. Eine Komponente je Teil, Druckausrichtung in der Komponentenbeschreibung.
- **Prüfskripte:** 239 Skizzen in den eigenen Komponenten, alle voll bestimmt (die einzige nicht voll bestimmte Skizze `servo-skizze` gehört zur abgeleiteten Skelett-Komponente `lenkung-servo`). Zeitleiste 911 Elemente ohne Fehler und Warnungen, auch in allen 9 Prüfstellungen. 414 Benutzerparameter, alle mit Präfix `va_` und Kommentar (8 neue in Fassung 2, 4 neue nach Review 1, 2 neue nach Review 3).
- **Kinematik vollständig in Parametern** (unverändert aus Fassung 1): `va_ql_dphi` (Querlenkerdrehung = Federweg), `va_lk_phi` (Drehwinkel des linken Umlenkhebels = Lenkung) und `va_sl_dl` (Sturzverstellung) bewegen alles; Viergelenk Querlenker/Sturzstange (`va_k_*`, `va_kappa`), Gelenkvierecke Lenkgestänge (`va_lk_phi_r`), Spurstangen (`va_ll_*`, `va_rl_*` → `va_lenk_l`, `va_lenk_r`) und Servo-Anlenkung (`va_servo_phi`) in geschlossener Form. **Prüfmaße** `va_pruef_spst_l`, `va_pruef_spst_r`, `va_pruef_lg`, `va_pruef_sa`, `va_pruef_sl`: in allen 9 Prüfstellungen ≤ 2·10⁻¹⁴ mm.
- **Entwurf der Geometrie (Fassung 2):** Die Ausdrücke aller damals 408 Parameter sind außerhalb von Fusion nachgebaut (Auswerter für die Fusion-Ausdrücke mit den abgeleiteten Skelett-Werten; Gegenprobe: alle 400 Werte der Ausgangslage auf 10⁻⁶ genau). Damit sind Prüfstellungen, Bump-Steer, Ackermann, Dämpferlage und die neue Servo-Anlenkung gerechnet und anschließend in Fusion nachgemessen.

## Parameter alt → neu (Fassung 2)

| Parameter | Fassung 1 | Fassung 2 | Quelle / Grund |
|---|---|---|---|
| Skelett (abgeleitet): `rad_durchmesser`, `rad_z`, `rad_breite_v` | 82 / 41 / 32 | 83 / 41,5 / 31 | Messwerte § 6 (Skelett v19) |
| Skelett: Radachse vorne `radachse_v_ende_y`, `radachse_v_spiel` | Gewindeende bündig, −0,00 | 122,6 (geschätzte Lage), **−1,50** | § 5/6, `radachse_lage_schaetzung` |
| Skelett: Servo `servo_x` / `servo_y` | 77,35 / −22,1 | 58,75 / −17,85 | Skelett v19, Nutzerentscheidung 2026-12-28 |
| Skelett: Getriebe-Hülle vorne | ±24,86, ab X ca. 82 | ±18,6, X 80,4…157 | Skelett v19 |
| `va_kugel_h` | 6 | **4,5** | gemessen MB8, § 8 |
| `va_pfanne_d` / `va_pfanne_ueber` | 9 / 4,5 | **8 / 3,0** | Ersatzmaß Lenkstange C3, § 8 |
| `va_n1_becher_l`, `va_n1_gewinde_d`, `va_n1_welle_l` | 18,3 / 3 / 14,1 | 18 / 4 / 14 | gemessen § 5 |
| `va_n1_innen` | `va_versatz + rad_breite_v/2 − radachse_v_l` (−7,7) | `va_versatz + radachse_v_ende_y − rad_y_v − radachse_v_l` (**−9,6**) | Lage der Radachse nach Skelett v21 |
| `va_radlager_abstand` (→ `va_u_nabe`) | 6 (10) | **7,7 (11,7)** | Anlage B4 gemessen 11,7 (wie Hinterachse) |
| `va_mitnehmer_l` | 6 | 5,9 | B4 gemessen |
| `va_felge_innen_d` | 50 | **52** | § 6 |
| `va_daempfer_l_aus` / `va_daempfer_hub` | 56 / 14 | **`daempfer_aus_v` 69 / `daempfer_hub_v` 18** | § 7 |
| `va_d_auge_d` / `va_d_auge_b` / `va_d_koerper_d` | 9 / 6 / 16,5 | 7 / 4 / 17 | § 7 |
| `va_d_spalt` | 0,5 | **1,5** | Auge nur 4 mm breit, sonst Stiel an der Lasche (2,97 mm³), wie `ha_d_spalt` |
| `va_ql_dl` | 15,769 | **20,77** | Dämpfer begrenzt den Federweg (Reserve 0,10 mm), Hebel 1,96 |
| `va_ql_z`, `va_sl_c_z` | 38 / 82,291 | 38,5 / 82,791 | +0,5 mit der Radmitte, Geometrie wie Fassung 1 |
| `va_ulh_g_z` | 54,226 | **56,18** | Radmitte +0,5, Spurhebelkugel +1,5 (Kugelkopf 4,5), Bump-Steer neu minimiert |
| `va_lk_x_rechts` | Ausdruck (92,75) | **fest 92,75** | Grundplatte Fassung 3 (MECH-CHA-024) |
| `va_sh_y_aussen` | `servo_y − servo_b/2 − 5` (−37,2) | max(…; `ubec_y + ubec_b/2 + va_gp_rand`) (**−32,7**) | Grundplatte Fassung 3 |
| `va_servo_ab_x` | Abtrieb vorne (87,3) | **Abtrieb hinten**: `servo_x − servo_l/2 + va_servo_ab_dx` (48,8) | Saver sonst im Lenkgestänge |
| `va_sv_vx` / `va_sv_vy` | −27,37 / 12,28 (30,0 mm) | `va_sv_r · cos/sin(va_sv_w)` = −21,65 / −12,50 (**25 mm unter 210°**) | Parallelogramm, Mittelstütze, Rad |
| `va_ulh_r_ux` / `va_ulh_r_uy` | −29,36 / 1,97 | `va_sv_vx` / `va_sv_vy` | Parallelogramm |
| `va_ulh_u_h` / `va_ulh_u_z` | 7,8 / 80,03 (stehend) | **0 / `va_ulh_g_z` = 56,18 (hängend)** | Anlenkung läuft unter dem Lenkgestänge |
| `va_sv_v_z` | `va_ulh_d_z + 0,8` (73,03) | `va_od_z − 1,2 − va_sv_rippe_h − va_sv_arm_h − va_kugel_h` (**73,5**; nach Review 1: ohne `va_sv_rippe_h`, 74,5) | Saver-Arm auch ausgerastet (Hub 1 mm) 1,2 mm unter dem Oberdeck (Review 2) |
| `va_ulh_l_dx` / `_dy` | −18,58 / 10,72 (21,45 mm, 150°) | 19,5 mm unter 165° (−18,84 / 5,05) | Lenkgestänge hinter der Getriebe-Hülle |
| `va_ulh_r_dx` / `_dy` | −19,78 / 0 (180°) | 21,5 mm unter 195° (−20,77 / −5,57) | Ackermann 98 % trotz gedrehtem linken Arm |
| `va_lk_phi_l30` / `va_lk_phi_r30` | −28,332° / 28,298° | **−28,361° / 29,099°** | Prüfskript |
| `va_dphi_aus` / `va_dphi_ein` | −16,437° / 31,782° | **gleich** (Radhub −11,667 / +23,333) | Prüfskript, Geometrie um 0,5 mm verschoben |
| neu: `va_gp_rand`, `va_sv_r`, `va_sv_w`, `va_as_auge_h_unten`, `va_ch_ohr_h_unten`, `va_einsatz_t_kurz`, `va_fs_y_oben`, `va_as_arm_b_unten` | – | 5 / 25 / 210° / 4 / 3,5 / 4 / 18,6 / 12 | siehe Abschnitte unten |
| **nach Review 1:** `va_sv_rippe_r0` / `va_sv_rippe_r1` (→ `va_sv_rm`) | 4 / 8,5 (6,25) | **5,1 / 8,9 (7,0)** | Wand 1,3 mm zwischen Zapfenbohrung und Kerbe im Arm, Kerbe läuft am Rand offen aus |
| **nach Review 1:** `va_horn_loch_r` | 7,5 | **8,1** | Wand 1,3 mm zur Aussparung der Hornnabe (vorläufig, Horn ggf. nachbohren) |
| **nach Review 1:** Rastnocken und Kerben | quer zum Arm (unter den Hornschrauben) | **auf der Armachse** (Lage `±va_sv_rm` in X, Flanke um X) | Senkungen lagen auf den Nocken (Befund 1) |
| **nach Review 1:** C-Hub Steg und Arm unten | Unterkante = Unterkante Ohr | **+ `va_ch_kipp` (0,6 mm)** | ragten unter das gekippte Ohr, Wand 0,77 mm (Befund 3) |
| neu nach Review 1: `va_sv_nabe_d_unten`, `va_fs_schiene_y`, `va_sh_x0`, `va_sh_vorne_x1` | – (Nabe 18; Schienen `va_fs_y` 20,38; 31,4; 86,0) | 24,6 / 21,2 / 30,8 / 86,7 | Wand ≥ 1,2 mm an Senkungen und Einsätzen (MECH-VAC-016) |
| **nach Review 3:** Senkungsboden Hornschrauben (neu `va_sv_senk_z`, `va_horn_schraube_l`) | `va_sv_arm_z0 − 3 mm` (75,0) | `va_sv_z0 − va_horn_arm_t + va_horn_schraube_l` = **74,7** (Schraube 8 mm) | M3 × 8 greift die vollen 2,5 mm des Hornarms und endet bündig mit dem Horn (Hinweis Review 3) |

## Frontschott (MECH-VAC-002)

- Rahmen aus zwei Bodenschienen (8 × 8 mm) mit den Gewindeeinsätzen auf dem Getriebe-Lochbild (114 / ±18) und (152 / ±18), zwei Pfosten an der Oberdeck-Auflage, einem Querriegel X 110,5…119,5, Z 76…84,2 mit den Einsätzen (115 / ±5), zwei oberen Längsschienen und der Vorderwand (6 mm, X 150,5…156,5) mit Fenster und 4 Einsätzen für die Dämpferbrücke (Y ±10 / Z 36 und 73).
- **Fassung 2, nach Review 1:** Die Bodenschienen folgen **`va_fs_schiene_y` = max(`va_fs_y`; 18 + 2 + 1,2) = ±21,2** (Einsatz Ø 4 an Y ±18 plus Mindestwand 1,2 mm, Nutzerentscheidung 2026-12-29). Vorher reichten sie nur bis `va_fs_y` = ±20,38, die Wand außen an den Einsätzen war damit nur 0,38 mm (Review 1). Weil die Getriebe-Hülle in v21 nur noch ±18,6 breit ist, sind Pfosten, Querriegel, Längsschienen und Vorderwand auf **`va_fs_y_oben` = min(`va_fs_y`; `getriebe_b`/2) = ±18,6** begrenzt. Die Dämpferbrücke bleibt bei `va_fs_y` (Mittelteil ±20,38).
- **Gemessen:** Einsätze unten (114,0 / ±18,0) und (152,0 / ±18,0), Oberdeck-Einsätze (115,0 / ±5,0), Auflagefläche **Z 84,200** (= `va_od_z`). Breite ±21,2 < ±24,86, also bis Z 44 außerhalb der Fußflächen der Böcke (Abstand Schott ↔ Böcke und Fußflächen **5,80 mm**, Version 11: 6,62). Wand an den Bodeneinsätzen außen und innen **1,20 / 2,80 mm**.
- **Interferenz:** Schott ↔ Grundplatte, Fußflächen, Oberdeck, Wellenräume und Knochen-Hüllen: 0 (Grundplatte und Oberdeck nur Berührung an den Auflageflächen). Kleinste Abstände über alle 9 Stellungen: Wellenräume vorne **13,03 mm**, Knochen-Hüllen **13,21 mm**, Böcke 5,80 mm.
- **In der Getriebehülle:** Schott 22 542,6 mm³, davon in der Hülle 19 566,7 mm³ und außerhalb der Hülle `antrieb-getriebe-vorne` **2 976,0 mm³**: die von MECH-VAC-002 verlangte Oberdeck-Auflage über Z 80,6 (1 114,8 mm³, wie Fassung 1) und **die beiden Bodenschienen Y ±18,6…±21,2, Z 29…37 (je 930,6 mm³**, Version 11: je 623,1 mm³ bis ±20,38). Diese Schienen liegen in der Zone, in der auch das echte Hinterachsgetriebe Füße hat (`ha_gh_fuss_y` 22,5 > Hülle 18,6); die Hülle des Skeletts kennt keine Füße. Vom Nutzer als gewollt entschieden (2026-12-29), siehe [Abweichungen](#abweichungen-und-offene-punkte).
- **4WD:** Lochbild, Auflagehöhe und Anlage der Dämpferbrücke (X 156,5) entsprechen dem gespiegelten Hinterachsgetriebe; das Getriebe ersetzt das Schott ohne Änderung an Grundplatte, Oberdeck, Böcken oder Brücke.

## Aufhängung (MECH-VAC-003, -004, -005, -006)

### Querlenkerböcke und Querlenker

- Böcke wie hinten: Fußfläche 10 × 16 mm genau auf X 110…120 bzw. 146…156, Y ±27…±43, oben rund (Ø 16). Querlenkerachse **Z 38,5** (Fassung 1: 38; mit der Radmitte 0,5 mm höher, damit die Geometrie gleich bleibt). Höhe bis Z 46,5 (2,5 mm über der reservierten Höhe 44, erlaubt, keine Kollision). 2 × M3 × 8 Senkkopf von unten in Einsätze. Zylinderstift ISO 2338 3 m6 × 40, Sacklöcher Ø 3,1 × 7,25.
- Querlenker: Rohr Ø 7, Platte 5 mm, außen Gabel 18,4 mm mit Schlitz für die C-Hub-Lasche, Bolzen M3 × 25 parallel zu X bei **B = (133 / ±76,0 / 27,5)**, Länge 42,45 mm, Winkel −15,0°. Nach vorne die Dämpferlasche 8 × 8 mm bis X 168,5 mit Einsatz für M3 × 14; das untere Dämpferauge sitzt jetzt **20,77 mm** von der Querlenkerachse (Fassung 1: 15,77).
- Lösbar von unten: über den Böcken liegen weder Schott noch Brücke noch Oberdeck (Abstände 5,80 / 6,64 / > 30 mm).

### C-Hub und Achsschenkel

- **C-Hub** (Nachlauf fest 4°): wie Fassung 1, aber das **untere Kingpin-Ohr nur 3,5 mm** (`va_ch_ohr_h_unten`, Bodenfreiheit). Kugelkopf der Sturzstange stehend, Kugelmitte E = (139,0 / ±81,60 / 72,12). **Nach Review 1:** Steg und schräger Arm unten beginnen 0,6 mm (`va_ch_kipp`) über der Unterseite des Ohrs (vorher bündig). Das Ohr ist um den Nachlauf gekippt, Steg und Arm nicht; bündig ragten sie neben der Bohrung unter die Auflage des Kingpin-Kopfes (Wand 0,77 mm, im Schnitt Z 24,6 ca. 0,45 mm). Jetzt Wand 1,95 mm rundum (= Ohr r 4 − Bohrung r 2,05), Steg/Arm 2,3 mm hoch; der Steg ist zudem 0,05 mm schmaler und auf die Lasche zentriert (vorher stand er 0,02 mm über die Laschenfläche). Tiefster Punkt des Ohrs unverändert Z 24,21.
- **Achsschenkel:** Lagernabe Ø 16,1 (2 Lager 5x11x4 in Sitzen Ø 11,1, **Lagerabstand 7,7 mm**, Steg 3,7 mm mit Bohrung Ø 8), um `va_eps` = 1° gegen die Lenkachse geneigt. Kingpin-Augen Ø 8: oben 6 mm (Einsatz 6 mm), **unten 4 mm mit kurzem Einsatz 4 mm** (`va_as_auge_h_unten`, `va_einsatz_t_kurz`, Stückliste Pos. 108). Der untere Arm zur Nabe ist **12 mm breit** (`va_as_arm_b_unten`, oben 8 mm), damit er trotz geringerer Höhe fester bleibt als der Querlenker (siehe Lasten). Spurhebel 8 × 6 mm nach hinten mit hängendem Kugelkopf (Kugelmitte jetzt 4,5 mm unter dem Spurhebel).
- **Kingpin:** Passschraube ISO 7379 Bund Ø 4, Gewinde M3, oben von oben, unten von unten. Maße vorläufig. Bund oben 5, unten 4 (oder 5) mm, Passscheiben unter dem Kopf, Gewinde unten ≤ 4 / oben ≤ 6 mm (nach Review 6, siehe [Montage Schritt 3](#montagefolge-einstellen-und-wartung-mech-vac-020)).
- **Radachse** N1 (Pos. 8): Gewindeende nach Skelett v21 bei Y 122,6 (geschätzt, `radachse_lage_schaetzung`), offenes Becherende **9,6 mm** innerhalb der Lenkachse, Becherboden 8,4 mm außerhalb.
- **Axiale Sicherung in v1 (ohne Antriebswelle):** Innenringe zwischen Becherschulter (innen) und Sechskant B4 (außen, Stift, Radmutter M4), Außenringe beidseitig am Steg. Zug nach außen: Becher → inneres Lager → Steg; Druck nach innen: B4 → äußeres Lager → Steg. Die Lager stehen 0,5 mm über die Nabe vor (wie hinten). Mit dem gemessenen Abstand Becherende ↔ B4 11,7 mm = Lagerabstand 7,7 + Lagerbreite 4 ist der Stapel spielfrei (wie `ha_radlager_abstand`).

![Schnitt Achsschenkel](images/vorderachse-achsschenkel-schnitt.png)

*Schnitt in der Ebene X = 133 (Vorderachse), Blick von vorne, linke Radseite. Gelbgrün: Radachse mit Becher (im „C“ des Achsschenkels) und Welle durch die beiden Lagersitze mit dem Steg dazwischen (Lager selbst nicht dargestellt); lila: Achsschenkel mit Kingpin-Augen oben (6 mm) und unten (4 mm) und den Einsatzbohrungen; mint: C-Hub-Ohren (unten 3,5 mm) und Lasche; orange: Querlenker; rot: Rad mit Felgeninnenraum Ø 52.*

![Achsschenkel](images/vorderachse-achsschenkel.png)

*Linke Radseite von außen hinten (Rad ausgeblendet): Achsschenkel mit Lagernabe und Spurhebel, C-Hub mit Säule und Kingpin-Ohren, Radachse, Querlenker, Spurstange und Sturzstange.*

### Geometrie in Konstruktionslage (MECH-VAC-005, -006)

| Maß | Wert gemessen | Soll |
|---|---|---|
| Radmitte | Y **±108,50** / Z **41,50** (`va_w_y`, `va_w_z`) | ±108,5 / 41,5 |
| `radachse_v_spiel` (Skelett v21/v23) | **−1,50 mm** (Skelett-Wert, hängt nur an Skelett-Parametern) | nur Information; Kriterium ist seit 2026-12-29 die Knochen-Prüfung (siehe [Federweg](#federweg-und-kinematik-mech-vac-013--014)) |
| Lenkachse in Radmittenhöhe | Y **±88,50** (K0 = 133,02 / ±88,50 / 41,15) | ±88,5 ± 0,5 |
| Nachlauf | **4,00°** (`va_nachlauf`), Nachlaufstrecke am Boden 2,88 mm | 4° |
| Spreizung | **0,00°** | 0° |
| Sturz | **−1,00°** | −1° |
| Vorspur | **0,07° Nachspur** je Rad (Radachse 1° geneigt und um den Nachlauf gekippt; über die Spurstange auf 0 einstellbar: 0,03 mm) | 0° |
| Lenkrollradius | 20 mm | – |

**Sturz einstellen:** Sturzstange Kugelmitte–Kugelmitte **49,83 mm** (Spannschloss 3 × 32). Längenänderung `va_sl_dl` für den Sturz in Konstruktionslage (gerechnet und in Fusion gegengeprüft): −3° → **−1,41 mm**, −2° → −0,71 mm, −1° → 0, 0° → **+0,71 mm**, +1° → +1,42 mm. Gefordert −3° bis 0°: −1,41 bis +0,71 mm; Verstellweg des Spannschlosses ca. ±3 mm (wie hinten) → reicht für ca. −5° bis +3°.

**Vorspur einstellen:** Spurstange links 43,54 mm, rechts 43,37 mm (Spannschloss 3 × 23, 41,95 ± 3 mm). Spurhebel 21,6 mm: 1 mm Spurstange ≈ 2,65° Vorspur; −2° bis +2° braucht ±0,75 mm ✓.

## Lenkung (MECH-VAC-007 bis -012)

### Aufbau

| Gelenkpunkt | Lage in Konstruktionslage (mm) | Höhe Z |
|---|---|---|
| Umlenkhebel links, Drehpunkt | (94,50 / 35,00), Lagerbock X 90,5…98,5 | Nabe 59,7…67,7 |
| Umlenkhebel rechts, Drehpunkt | (92,75 / −51,00), Lagerbock X 88,75…96,75 (vorne ≤ 97,75 ✓, fest) | Nabe 59,7…67,7 |
| Spurstange innen links / rechts | (113,92 / 41,66) / (111,31 / −45,57), Kugelkopf hängend | 56,18 |
| Lenkgestänge links / rechts | (75,66 / 40,05) / (71,98 / −56,57), stehend | 71,18 |
| Servo-Anlenkung am rechten Umlenkhebel | (71,10 / −63,50), **hängend** | 56,18 |
| Servo-Anlenkung am Saver-Arm | (27,15 / −30,35), hängend | 73,50 (Version 13: 74,50) |
| Servoabtrieb (Achse) | (48,80 / −17,85), **Abtrieb hinten** (`va_servo_ab_dx` 10,2 mm von der hinteren Gehäusestirn, vorläufig) | Gehäuse bis 66,2 |
| Spurhebelkugel links | (111,58 / 83,80) | 45,45 |
| Kugel Sturzstange C-Hub / Brücke | (139,0 / 81,60) / (152,0 / 34,70) | 72,12 / 82,79 |

- **Servo mit Abtrieb hinten (Entscheidung in der Umsetzung):** Mit dem Abtrieb vorne (X 68,7) läge die Saver-Nabe (Ø 18, X 59,7…77,7) genau dort, wo das Lenkgestänge über das Servo läuft (X ca. 73, Z 71); vor dem Servo beginnt die Getriebe-Hülle (X 80,4), über dem Saver das Oberdeck. Gedreht sitzt der Saver bei X 39,8…57,8 (Armscheibe; die Nabe darunter ist nach Review 1 Ø 24,6, X 36,5…61,1), 16 mm (Nabe ca. 12 mm) hinter dem Lenkgestänge. Das Servokabel kommt dann vorne aus dem Gehäuse.
- **Servo-Anlenkung als Parallelogramm:** Saver-Arm und Servo-Arm des rechten Umlenkhebels sind gleich lang und gleich gerichtet (25 mm unter 210°, `va_ulh_r_ux = va_sv_vx`, `va_ulh_r_uy = va_sv_vy`). Damit ist der Servowinkel immer gleich dem Drehwinkel des rechten Umlenkhebels, die Anlenkung (Kugelmitte–Kugelmitte 57,71 mm, 55,05 mm im Grundriss) verschiebt sich parallel. Die Richtung 210° (nach hinten rechts) ist aus einer Suche über Armwinkel und -längen gewählt: Übertragungswinkel |sin| ≥ 0,69 über den ganzen Weg, Saver-Kugel bleibt vor der Mittelstütze (X ≤ 15; Servo-Anlenkung ↔ Mittelstütze gemessen ≥ 9,44 mm), Hebel bleibt vom Rad weg (voll eingefedert und voll rechts 7,3 mm), Abstand zum Lenkgestänge. Die Kugel am Umlenkhebel hängt unter der Hebelplatte (wie die Spurstangenkugeln), die Anlenkung steigt zur Saver-Kugel (Z 56,2 → 73,5, nach Review 2; vorher 74,5) und läuft unter dem Lenkgestänge durch (≥ 6,76 mm). Die Länge `va_sa_l` und alle Gelenkgleichungen gelten im Grundriss; da beide Kugeln in waagerechten Ebenen kreisen, bleibt der Höhenunterschied (17,3 mm) konstant und die Höhe der Saver-Kugel geht nicht in die Kinematik ein. Räumlich ist die Anlenkung **57,71 mm** lang (Version 13: 58,02), 17,5° geneigt (vorher 18,4°); die Kugel am Umlenkhebel bleibt bei Z 56,18. **Eingestellt wird die räumliche Länge 57,71 mm:** Mit 55,05 mm Kugelmitte–Kugelmitte stünde der Saver um ca. 9° schief und die Lenkungsmitte (MECH-VAC-012) wäre verschoben.
- **Lenkgestänge-Arme gedreht:** Mit den Armen der Fassung 1 kam die linke Kugel bei vollem Linkseinschlag bis X 83,2 nach vorne, das Gestänge schnitt die Ecke der Getriebe-Hülle (16 mm³). Links ist der Arm jetzt 19,5 mm unter 165°, rechts 21,5 mm unter 195°; das Gestänge bleibt in allen Stellungen hinter X 80,4 (kleinster Abstand zur Hülle **1,30 mm**), der Ackermann-Anteil bei 30° bleibt 98 %.
- Die Umlenkhebel drehen nur in den Lagern 5x8x2,5 (Innenringe auf Messinghülse 5 × 0,9, M3 × 14 in den Einsatz des Lagerbocks); alle Gelenke der Stangen sind Kugelköpfe 5 mm mit Kugelpfannen. Keine Kunststoffgleitlager ✓.
- Stangen (alle Längen Kugelmitte–Kugelmitte, räumlich): Spurstangen 2 × 54539 3 × 23 (43,54 / 43,37 mm), Sturzstangen 2 × 54539 3 × 32 (49,83 mm), **Lenkgestänge 96,68 mm** (beide Kugeln stehend auf Z 71,18, also räumlich = Grundriss, in allen Stellungen) und **Servo-Anlenkung 57,71 mm** (55,05 mm im Grundriss, 17,32 mm Höhenunterschied). Beide sind für 54539 zu lang: Ersatz Gewindestange M3 mit Kugelpfannen (Stückliste Pos. 78, 2 Satz); ein 3 × 23 aus 54539 bleibt übrig.
- **Länge der Gewindestangen:** Stange = Kugelmitte–Kugelmitte − 2 × *a*, *a* = Kugelmitte bis Stangenende in der Pfanne. Vorläufig *a* = 9,38 mm (Annahme wie in Fassung 1 für das Lenkgestänge: 96,76 → 78 mm, also *a* = (96,76 − 78) / 2; die Pfannen sind noch nicht geliefert, Messpunkt 4). Lenkgestänge 96,68 − 18,76 = 77,92, **ca. 78 mm**, Servo-Anlenkung 57,71 − 18,76 = 38,95, **ca. 39 mm** (vorher fälschlich ca. 37 mm aus der Länge im Grundriss). Nach Lieferung *a* aus Pfannenlänge und Gewindetiefe messen und die Stangen so ablängen, dass die Stange in beiden Pfannen gleich tief greift und nach beiden Seiten Verstellweg bleibt.

### Lenkeinschlag, Ackermann, Servoweg (MECH-VAC-007, -008)

Prüfstellungen `va_lk_phi_l30` = −28,361° und `va_lk_phi_r30` = +29,099° (Umlenkhebel links), bestimmt so, dass das kurveninnere Rad in Konstruktionslage 30,00° um die Lenkachse einschlägt (in Fusion nachgemessen: `va_lenk_l` 30,0001°, `va_lenk_r` −29,9999°). Ackermann-Soll (100 %) bei Radstand 266 mm und Lenkachsabstand 177,0 mm:

| innen | Ackermann ideal außen | Linkskurve: außen | Anteil | Servo | Rechtskurve: außen | Anteil | Servo |
|---|---|---|---|---|---|---|---|
| 10° | 8,97° | 8,84° | 113 % | −9,3° | 9,75° | 24 % | +10,7° |
| 20° | 16,33° | 16,51° | 95 % | −17,1° | 17,50° | 68 % | +21,3° |
| 25° | 19,59° | 19,84° | 95 % | −20,4° | 20,46° | 84 % | +26,2° |
| **30°** | **22,64°** | **22,78°** | **98 %** | **−23,3°** | **22,81°** | **98 %** | **+30,8°** |

Ackermann-Anteil = (innen − außen)/(innen − außen ideal). Bei vollem Einschlag 98 % nach beiden Seiten (gefordert 80–120 %). Bei kleinen Einschlägen in der Rechtskurve ist der Anteil klein (10°: 24 %, absolut 0,2° Unterschied zum Ideal); MECH-VAC-008 bewertet den vollen Einschlag. `va_ackermann` (1 = 100 %) verstellt weiter den Spurhebelwinkel linear (`va_ack_steig` 12° je 100 %).

- **Servoweg:** −23,3° / +30,8° für 30° innen, also innerhalb ±40° ✓. Servo-Endpunkte im Sender so einstellen (ca. 52 % / 68 % von ±45°). Die Gelenke haben bis 15 % Überweg keinen Totpunkt (Übertragung an der Servo-Anlenkung |sin| ≥ 0,69 im Lenkbereich, ≥ 0,64 bei 15 % Überweg).
- **Begrenzung des Einschlags:** über den Servoweg; bis zum vollen Einschlag schlägt kein Teil an (Bewegungsprüfung).

![Voller Einschlag links](images/vorderachse-einschlag-links.png)

*Voller Einschlag links (linkes Rad 30°, rechtes 22,8°), von oben.*

![Voller Einschlag rechts](images/vorderachse-einschlag-rechts.png)

*Voller Einschlag rechts (rechtes Rad 30°, linkes 22,8°), von oben.*

### Failsafe-Mitte (MECH-VAC-012)

Servomitte (1500 µs, Failsafe Kanal 1) ↔ `va_servo_phi` = 0 ↔ beide Räder 0,00° (Konstruktionslage). Die mechanische Mitte wird ohne Servo-Trimmung am **Lenkgestänge** eingestellt: 1 mm Längenänderung dreht die Umlenkhebel (Arme ca. 20 mm) gegeneinander um ca. 2,8°, also ca. 3° Radeinschlag; ±2° brauchen ±0,7 mm (Gewindestange, Verstellweg mehrere Millimeter) ✓. Die Spurstangen stellen die Vorspur je Rad ein (±0,75 mm für ±2°), die Servo-Anlenkung (Gewindestange, Kugelmitte–Kugelmitte **57,71 mm** räumlich, nicht 55,05 mm aus dem Grundriss) die Saver-Stellung. Einstellmaße siehe [Montage](#montagefolge-einstellen-und-wartung-mech-vac-020), Schritt 8.

### Servo-Saver (MECH-VAC-010)

![Servo und Saver](images/vorderachse-servo-saver.png)

*Servo-Bereich von hinten rechts (Version 14): Servo (blau) mit Abtrieb hinten, Servohalter, Saver (Nabe Ø 24,6 auf dem Alu-Horn, Arm nach hinten rechts, Feder), Servo-Anlenkung zum rechten Umlenkhebel (Kugel hängend), Lenkgestänge über dem Servo, UBEC (rot), Mittelstütze (lila), Oberdeck, Grundplatte.*

![Saver-Nabe](images/vorderachse-servo-saver-nabe.png)

*Saver-Nabe ohne Arm und Feder (Version 14, Oberkante Z 78): Zapfen mit Einsatz, zwei Rastnocken auf der Armachse (30° / 210°) und um 90° dazu die beiden Senkungen der Hornschrauben (r 8,1).*

- **Aufbau:** Alu-Servohorn 25Z (Pos. 74), darauf die gedruckte Nabe (unter dem Arm **Ø 24,6**, `va_sv_nabe_d_unten`; 2 × M3 × 8 auf **r 8,1** in die Löcher des Horns, Senkung Ø 6 mit Boden auf **Z 74,7** (`va_sv_senk_z`, nach Review 3), die Schraube greift die vollen 2,5 mm des Hornarms und endet bündig mit dem Horn) mit Zapfen Ø 7, darauf der Arm (Scheibe Ø 18 × 4, **Hebel 25 mm** zur Kugel, Kugelkopf hängend), zwei radiale Rastnocken (45°, Höhe 1 mm, **r 5,1…8,9**) **auf der Armachse** (30° / 210°, also 90° zum Schraubenbild), Druckfeder (Pos. 79) mit Scheibe DIN 9021 und Vorspannschraube M3 × 12.
- **Nach Review 1:** In Version 11 lagen Nocken und Hornschrauben auf derselben Achse; die Senkungen Ø 6 schnitten die Nocken bis auf einen Streifen weg (2 × 0,53 mm³ statt 2 × 4,5 mm³). Jetzt sind die Nocken (und die Kerben im Arm) um 90° gedreht: Nocken vollständig, **2 × 3,80 mm³** in Z 78…79 (Version 13: 79…80), Flanken 4 × 5,37 mm², kleinster Abstand Senkung ↔ Nockenflanke **5,74 mm**, Nocke ↔ Kerbe Flächenkontakt. Damit die Senkungen 1,2 mm Wand nach außen haben und die Schraubenbohrungen 1,3 mm zur Aussparung der Hornnabe (Ø 10,4), liegen die Hornschrauben auf r 8,1 (vorher 7,5, die Bohrungen brachen aus der Ø-18-Nabe aus) und die Nabe ist unter dem Arm Ø 24,6. Im Arm bleiben zwischen Zapfenbohrung (r 3,6) und Kerbe (ab r 4,9) **1,30 mm**; außen läuft die Kerbe (bis r 9,1) am Rand der Armscheibe offen aus.
- **Höhen (nach Review 2):** Horn Z 66,7…69,2, Nabe Z 69,2…78,0 (Senkungsboden Z 74,7 nach Review 3, Nocken Z 78…79, Zapfen bis Z 87), Arm in Ruhe Z 78,0…82,0 (Arm ↔ Oberdeck **2,20 mm**). **Ausgerastet** hebt sich der Arm um die Nockenhöhe 1 mm auf Z 79,0…83,0: Oberkante ≤ Z 83,2 und **1,20 mm** zum Oberdeck. In Version 13 fehlte dieser Hub in der Höhe (Ruhe Z 83,0, ausgerastet 84,0, nur 0,20 mm Luft; Befund Review 2). Über Z 83,2 liegen nur Zapfen (r 3,5), Feder (r 5), Scheibe und Schraubenkopf (bis **Z 98,0**; Version 13: 99,0, Version 11: 98,1) – alle innerhalb r 5 um die Abtriebsachse Y −17,85, also bei **Y ≤ −12,85**, rechts neben dem Oberdeck (Oberdeck dort nur bis Y −10; Abstand Feder ↔ Oberdeck 2,85 mm, Nabe 4,35 mm). Die größere Nabe (Ø 24,6, Z 69,2…78) bleibt unter dem Oberdeck. Das entspricht der Vorgabe der Grundplatte Fassung 3 („Servohorn und Saver unter Z 83,2 oder rechts von Y −11“).
- **Ausgerastete Stellung geprüft (Review 2):** Kopie des Arms um +1 mm in Z verschoben und um die Abtriebsachse von −60° bis +60° in 10°-Schritten gedreht (deckt Servoweg −23,3…+30,8° plus 30° Auslösen ab), `measureMinimumDistance` und Boolescher Schnitt gegen alle Körper: Oberdeck in jeder Stellung **1,20 mm**, Servohorn 7,30, Abtrieb 8,82, Mittelstütze ≥ 9,80 mm; Überschneidung nur mit der Feder-Hülle (37,8 mm³, die Feder wird beim Ausrasten 1 mm zusammengedrückt, die Hülle steht in Einbaulänge) und Berührung mit der Nabe (Arm liegt auf den Nocken). Die Pfanne der Servo-Anlenkung hebt sich mit dem Arm um 1 mm (Oberkante dann Z 79,2, weit unter dem Oberdeck).
- **Ohne Überlast spielfrei:** Die Feder drückt den Arm mit ca. 42 N in die V-Kerben; die 45°-Flanken zentrieren ihn und rasten nach dem Auslösen in der Mitte wieder ein (45° > Reibwinkel 8,5…16,7°).

**Lenkmoment (Abschätzung, Rad im Stand auf Asphalt):**
- Radlast vorne statisch: 2,0 kg × 9,81 m/s² × 40 % / 2 = **3,92 N**.
- Reibradius: Lenkrollradius 20 mm, Nachlaufstrecke 2,88 mm, Aufstandsfläche 31 mm breit → wirksam ca. **22 mm**.
- Moment je Rad um die Lenkachse: 0,8 × 3,92 N × 0,022 m = **0,069 Nm**.
- Übersetzung: Servowinkel = Winkel rechter Umlenkhebel (Parallelogramm); Rad : Servo bis 30/23,3 ≈ 1,29 (Linkskurve). Angesetzt 1,3: Servomoment = 2 × 0,069 × 1,3 = **0,18 Nm**, × 1,5 = **0,27 Nm** (Untergrenze für das Auslösemoment).
- Obergrenze: 70 % von 12 kg·cm (1,18 Nm) = **0,82 Nm**.

**Auslösemoment** (das Moment hängt nicht an der Armlänge): T = F · r_m · tan(α + ρ), **r_m = 7,0 mm** (nach Review 1, vorher 6,25), α = 45°, ρ = atan μ. Soll `va_saver_moment` = **0,40 Nm** bei μ = 0,15 → F = **42,2 N** (`va_sv_federkraft`, vorher 47,3 N). Streuung μ = 0,05 → 0,33 Nm; μ = 0,30 → 0,55 Nm; ausrastend (Feder 1 mm stärker gespannt, 47,9 N, μ = 0,30) höchstens **0,62 Nm**. Alle zwischen 0,27 und 0,82 Nm ✓. Kraft an der Saver-Kugel bei 0,40 Nm: 16 N (Hebel 25 mm).
- **Feder** (Pos. 79): d 1,2, Da 10, L0 20, 5,5 federnde Windungen, **5,64 N/mm**; Einbaulänge **12,5 mm** (`va_sv_feder_l`, vorher 11,6), Reserve zur Blocklänge beim Auslösen **2,5 mm** (`va_sv_feder_reserve`), Schubspannung auf Block ≈ 960 MPa < 1 050 MPa ✓. Die Vorspannschraube M3 × 12 greift bei dieser Einbaulänge noch ca. 3,7 mm in den Einsatz (6 mm) des Zapfens.
- 🔧 Prototyp: Saver löst bei festgehaltenem Rad aus, kehrt in die Mitte zurück, Spiel am Rad ≤ 1 mm am Reifenumfang; Vorspannung am Prototyp einstellen.

### Servohalter (MECH-VAC-011)

- Neues Lochbild der Grundplatte Fassung 3: hinten (34,6 / −22,85; −12,85), rechts (66,4 / −32,7) und (76,4 / −32,7). Der Halter folgt dem Servo über dieselben Formeln wie in Fassung 1: hinterer Pfosten (**X 30,8**…38,1, `va_sh_x0`) mit den Einsätzen der Grundplatte und der hinteren Servolasche, Seitenwand rechts (Y −32,45…−28,95, 1 mm Luft zum Servo) bis X 80,9, zwei Füße Ø 6,4 um die Einsätze rechts, vorne die Auflage der vorderen Lasche (X 79,4…**86,7**, `va_sh_vorne_x1`, Z 47,8…55) mit 2 Einsätzen. **Nach Review 1:** Pfosten und Auflage sind um 0,6 bzw. 0,7 mm länger, damit die Einsätze der Servolaschen (X 34,0 und 83,5) 1,2 mm Wand zur Stirnfläche haben (vorher 0,60 / 0,50 mm). Die Auflage liegt dadurch etwas weiter in der Getriebe-Hülle (Servohalter ↔ Hülle **416,8 mm³**, vorher 362,1; gewollt, Nutzerentscheidung 2026-12-29). Laschen-Lochbild 49,5 × 10 mm und Laschenhöhe 26 mm (vorläufig, am Servo messen).
- **UBEC:** Die rechten Füße enden bei Y −35,9, der UBEC beginnt bei Y −37,7 → **1,80 mm** Abstand (Fassung 1: 12,35 mm³ Überschneidung mit der UBEC-Hülle, jetzt frei).
- **Servo tauschen:** Kugelpfanne der Servo-Anlenkung vom Saver abziehen, Lenkgestänge an einem Ende aushängen (es liegt quer über dem vorderen Teil des Servos), 4 Laschenschrauben M3 × 8 lösen, Servo nach oben herausnehmen. Das Oberdeck überdeckt das Servo in der Draufsicht um 2,25 mm (Grundplatte Fassung 3): Servo beim Herausheben leicht nach rechts kippen. Oberdeck, Schott und Grundplatte bleiben montiert. 🔧 Am Prototyp prüfen.
- **Kabel:** Mit dem Abtrieb hinten kommt das Servokabel vorne unten aus dem Gehäuse (Standardservo). Es läuft vor der Seitenwand des Halters nach rechts und auf der Grundplatte entlang der Rasterreihe Y −49 nach hinten zum Empfänger (Kabelbinder Pos. 39, ggf. Verlängerung Pos. 38; ELEK-FZG-005). Die Kabelführung selbst gehört zum Elektronikhalter.
- Abweichungen vom Mindestabstand siehe [Interferenz](#interferenz-und-abstände).

## Federweg und Kinematik (MECH-VAC-013, -014)

Prüfstellungen `va_dphi_aus` = −16,437° und `va_dphi_ein` = +31,782° (Radhub −11,667 bzw. +23,333 mm, in Fusion nachgemessen). Vorspur als Fahrtrichtung des Rades im Grundriss (+ = nach links), Sturz aus der Neigung der Radachse.

| Stellung | Radhub | Radmitte Y / Z | Sturz links / rechts | Vorspur links / rechts | Änderung gegen Konstruktionslage | Dämpfer (Augenabstand) |
|---|---|---|---|---|---|---|
| ausgefedert | −11,67 | 103,93 / 29,83 | −0,07° / −0,06° | +0,41° / −0,51° | **+0,34° / −0,44°** | **69,00 mm** (ausgezogen, Endanschlag) |
| halb aus | −5,96 | 106,60 / 35,54 | −0,62° / −0,62° | +0,18° / −0,20° | +0,11° / −0,13° | 66,04 |
| Konstruktionslage | 0 | 108,50 / 41,50 | −1,00° / −1,00° | +0,07° / −0,07° | 0 | 62,97 |
| halb ein | +11,83 | 109,86 / 53,33 | −1,33° / −1,32° | +0,09° / −0,15° | +0,02° / −0,08° | 56,91 |
| eingefedert | +23,33 | 108,11 / 64,83 | −1,14° / −1,13° | +0,34° / −0,50° | **+0,27° / −0,43°** | 51,10 (Hub 17,90 von 18) |

- **Bump-Steer ≤ 0,5° je Rad ✓** (größte Änderung 0,44° rechts ausgefedert). `va_ulh_g_z` ist so gewählt, dass die größte Änderung minimal wird (Suche 55…58 mm; ±0,05 mm ändern das Ergebnis um ca. 0,02°). Beide Räder gehen beim Aus- und Einfedern leicht auf Nachspur bzw. Vorspur nach außen (links +, rechts −): Die Lage der Spurstangen ist links und rechts verschieden. Gerechnet aus der Richtung der Radachse (Fusion-Ausdrücke offline ausgewertet), Vorzeichen für beide Räder gleich (+ = Rad zeigt nach links); die Tabelle der Fassung 1 gab rechts ein anderes Vorzeichen an.
- **Sturzänderung:** −1,00° → −0,07° ausgefedert, −1,33° halb eingefedert, −1,14° voll eingefedert (wie Fassung 1).
- **Den Federweg begrenzt der Dämpfer ✓:** Die obere Aufnahme ist so berechnet (`va_du_z`), dass der Dämpfer bei −11,67 mm genau ausgezogen ist (69,0 mm, gemessen); bei +23,33 mm sind 17,90 von 18 mm Hub verbraucht (`va_daempfer_reserve` **0,10 mm**). In beiden Endlagen schlägt kein Teil an.
- **Hebelverhältnis Rad : Dämpfer = 35 / 17,90 = 1,96** (`va_hebel`) ≥ 1,5 (`va_hebel_tt02b`, Fassung 2 „wie hinten“) ✓. Gegenüber Fassung 1 (2,52 mit dem vorläufigen Dämpfer) wird die Federrate am Rad mit denselben Federn um (2,52/1,96)² ≈ 1,7 härter.
- **Dämpferlage** (weicht von der Skelett-Hülle ab, erlaubt): unten X 172,0 / Y ±56,87 / Z 39,88 an der Querlenkerlasche (20,77 mm von der Querlenkerachse, 7 mm über der Ebene), oben X 172,0 / Y ±44,00 / **Z 101,52** an der Vorderseite der Dämpferbrücke mit Distanzhülse 6 mm und Scheiben 1,5 mm, oben **11,8°** nach innen geneigt. Dämpferkörper X 163,5…180,5.
- **Knochen-Prüfung (Abnahmekriterium MECH-VAC-005, Nutzerentscheidung 2026-12-29):** Abstand der Kreuzstift-Lagen der Antriebswelle N3 (Diff ↔ Radachse) über Federweg und Lenkung **58,15…60,44 mm** bei Kreuzstiftabstand 58,5 mm, also −0,35…+1,94 mm; erlaubt sind −4 (Schiebeweg Diff) bis +6,5 mm (Schiebeweg Radachse) ✓. Die Lage der Radachse ist geschätzt (`radachse_lage_schaetzung`), beim ersten Zusammenbau prüfen 🔧.

![Ausgefedert](images/vorderachse-federweg-aus.png)

*Ausgefedert (Radhub −11,67 mm), von vorne, rechtes Rad ausgeblendet.*

![Eingefedert](images/vorderachse-federweg-ein.png)

*Eingefedert (Radhub +23,33 mm), von vorne.*

## Dämpferbrücke (MECH-VAC-015)

- Platte 6 mm (`va_db_dicke`) X 156,5…162,5 vor dem Frontschott, 4 × M3 × 10 Zylinderkopf von vorne in die Einsätze des Schotts (Y ±10 / Z 36 und 73). **Fassung 2:** Das Mittelteil (Y ±20,38) reicht jetzt bis zur oberen Dämpferaufnahme (`max(va_fs_oben_z; va_du_z)`, Z 101,5), sonst hätten die Arme zu den Dämpfern (Z 95,5…107,5) keine Verbindung mehr zum Rest der Brücke (die Brücke zerfiel beim Umstellen in drei Körper). Arme zu den Kugelköpfen der Sturzstangen (Rückseite, Kugelmitte 152,0 / ±34,70 / 82,79) und zu den oberen Dämpferaugen (Vorderseite, Y ±44 / Z 101,52, M3 × 25 + Distanzhülse 6 + Scheiben 1,5 + Stoppmutter). Höhe bis **Z 108,5** (Fassung 1: 98,2).
- **Fräsgerecht (Prüfskript):** 16 Ebenen, alle parallel oder senkrecht zu X; 26 Zylinder, alle mit Achse parallel zu X; keine anderen Flächentypen. Alle 16 Kanten parallel zu X mit `va_db_r` = **2,0 mm** verrundet (Innenradien ≥ 1,5 ✓; die Verrundung musste nach dem Umbau neu auf die Kanten gesetzt werden), kleinster Zylinderradius 1,6 mm (Bohrung). Keine Hinterschnitte.
- **Abstände:** Grundplatte **2,00 mm**, Dämpfer 2,06 mm, Querlenkerböcke 6,64 mm, Oberdeck, Servo und XT60 > 30 mm. Interferenz mit Skelett, Grundplatte, Oberdeck: 0 außer der 0,5-mm-Scheibe in der Getriebe-Hülle (906,5 mm³, X 156,5…157, wie Fassung 1 gewollt: ein gespiegeltes Hinterachsgetriebe endet bei 156,5). Lochbild Rammschutz/Karosseriehalter (169,35 / ±8; ±22) **6,85 mm** vor der Brücke (Außenseite X 162,5 unverändert).

## Interferenz und Abstände

**Bewegungsprüfung:** Prüfskript mit Booleschem Schnitt (`TemporaryBRepManager`) für jedes Paar aus eigenen Körpern untereinander und gegen die Skelett-Körper Grundplatte (vorderes Druckteil), Oberdeck, Mittelstütze, Akkuanschläge, Fußflächen, XT60, UBEC, Regler, Empfänger, Akku, Akku-Entnahmeweg, Servo, Motor, Ritzel, Kardanwelle, Zahnradabdeckung, Vorderachsgetriebe-Hülle und Wellenräume vorne, in **9 Stellungen** (ausgefedert / Konstruktionslage / eingefedert × voll links / geradeaus / voll rechts), dazu `measureMinimumDistance` für alle Paare mit weniger als 10 mm Abstand. Die von dieser Baugruppe ersetzten Skelett-Hüllen (Räder, Radräume, Radachsen, Antriebswellen und Dämpfer vorne) sind ausgenommen. Zeitleiste in allen Stellungen ohne Fehler, Prüfmaße der Gelenklängen 0.

**Gewollte Überschneidungen** (Volumen in Konstruktionslage, wo nicht anders angegeben; über alle 9 Stellungen keine weiteren Paare):

| Überschneidung | Volumen | Begründung |
|---|---|---|
| Frontschott ↔ Vorderachsgetriebe-Hülle | 19 566,7 mm³ | Schott liegt im Getriebebauraum (Rest außerhalb: Oberdeck-Auflage 1 114,8 mm³ und Bodenschienen 2 × 930,6 mm³ bis Y ±21,2, gewollt laut Nutzerentscheidung 2026-12-29) |
| Servolasche vorne (Servo) ↔ Getriebehülle; Servohalter (vordere Auflage, Seitenwand) ↔ Getriebehülle | 151,9 / 416,8 mm³ | Gewollt (Fassung 1 und erneut 2026-12-29): Das Servo steht im Skelett 1,5 mm hinter der Hülle (`servo_x` hängt an `getriebe_v_l`), vordere Lasche (X 78,9…86,0) und Auflage (bis X 86,7, Wand an den Einsätzen) liegen zwangsläufig darin. Vorgabe ans 4WD-Getriebe: freihalten. |
| Querlenkerböcke ↔ Fußflächen, Lagerböcke ↔ Fußflächen | je 2 119,2 / 1 769,2 mm³ | Bock steht in seiner Fußfläche |
| Dämpferbrücke ↔ Getriebehülle | 906,5 mm³ | 0,5-mm-Scheibe X 156,5…157 |
| Rad ↔ Radachse; Radachse ↔ Knochen-Hülle; Knochen-Hülle ↔ Getriebehülle | 826 / 434 / 432 mm³ | Achse im Sechskant, Knochen im Becher, Knochen im Diff-Becher |
| Servo-Abtrieb ↔ Servo, ↔ Servohorn | 57 / 99 mm³ | Abtrieb im Gehäuse bzw. im Horn |
| Saver-Nabe ↔ Feder (Hülle) | 129,6 mm³ | Zapfen in der Feder |
| eigene Teile ↔ Wellenräume vorne (Skelett) | in Konstruktionslage: Achsschenkel 3 882 / 3 867, C-Hub 1 197, Querlenker 322, Sturzstange 140, Rad 31 459, Radachse 5 141 mm³; **Maximum über alle 9 Stellungen** (nach Review 3 gemessen): Achsschenkel 3 966 (voll links), C-Hub 1 197, Querlenker 1 622 (eingefedert, voll links), Sturzstange 202 (ausgefedert, voll links), Rad 37 784 (ausgefedert), Radachse 5 141, Spurstange rechts 0,4 mm³ (nur Konstruktionslage voll links; zur bewegten Knochen-Hülle ≥ 9,33 mm) | Der Skelett-Wellenraum ist die Hülle aller Lagen von Radachse und Welle; Achsschenkel und C-Hub umschließen die Radachse zwangsläufig. Den 4WD-Durchgang prüft die bewegte Knochen-Hülle. |
| Knochen-Hülle (bewegt, Ø 9) ↔ Wellenraum vorne (Skelett) | je Seite 3 820,6 mm³ in Konstruktionslage; über alle 9 Stellungen 3 699,4 (eingefedert, geradeaus) … 3 845,2 mm³ (Konstruktionshöhe, voll links bzw. rechts am kurveninneren Rad); nur gleiche Seite, Knochen ↔ Wellenraum der Gegenseite 0 (nach Review 4 gemessen, Version 16) | Der Wellenraum ist die Hülle aller Lagen der Welle; der Knochen liegt zwangsläufig darin |
| Kugelpfanne ↔ Auge ihres Kugelkopfs (Spurstangen, Sturzstangen, Servo-Anlenkung) | 0,00 mm³ (Berührung) | Pfannen-Hülle am Auge des eigenen Kugelkopfs |

**Nicht gewollte Überschneidungen:** keine (über alle 9 Stellungen). Die Überschneidung Servolasche/Servohalter ↔ Getriebe-Hülle ist seit 2026-12-29 als gewollt entschieden (Tabelle oben). Nach Review 1 wurden die Paare mit den geänderten Teilen (Frontschott, Servohalter, C-Hubs, Saver-Nabe und -Arm, Feder) in allen 9 Stellungen neu geprüft; die übrigen Teile sind unverändert. Nach Review 2 (Version 14) wurden Saver-Nabe, Saver-Arm, Feder und Servo-Anlenkung erneut in allen 9 Stellungen gegen alle Körper geprüft (Boolescher Schnitt und `measureMinimumDistance`, auch ausgeblendete Skelett-Hüllen): keine neue Überschneidung, Zeitleiste in allen Stellungen ohne Fehler, `va_pruef_sa` 0. Die ausgerastete Stellung des Arms steht unter [Servo-Saver](#servo-saver-mech-vac-010).

Gegenüber Fassung 1 **entfallen**: Servohalter ↔ UBEC-Hülle (jetzt 1,80 mm frei), Spurstange rechts ↔ Servolasche (Servo liegt 18,6 mm weiter hinten), Lenkgestänge ↔ Akku-Entnahmeweg (jetzt in allen Stellungen ≥ 2,52 mm frei; der Akku kann auch bei Lenkeinschlag entnommen werden), Knochen-Hülle ↔ Achsschenkel/Querlenker (mit Ø 9 ≥ 0,48 mm).

**Kleinste Abstände über alle 9 Prüfstellungen** (Mindestabstand ≥ 1 mm gefordert für Böcke, Lenkhebelsystem, Servohalter/Servo und Brücke gegen das Skelett):

| Paar | min. | Soll |
|---|---|---|
| Querlenkerböcke ↔ Wellenräume / Getriebehülle / Schott / Spurstange / Brücke | **8,79** / 7,99 / 5,80 / 4,21 / 6,64 mm | ≥ 3 / ≥ 1 |
| Frontschott ↔ Wellenräume / Knochen-Hüllen / Böcke und Fußflächen / Spurstange / Umlenkhebel | 13,03 / 13,21 / 5,80 / 8,45 / 9,04 mm | ≥ 3 / ≥ 1 |
| Lagerböcke ↔ XT60 / Getriebehülle / Umlenkhebel (Bund) | **1,00** / 8,40 / 0,99 mm | ≥ 1 |
| Umlenkhebel ↔ Akku-Entnahmeweg / Getriebehülle / Akku / Schott | 2,59 / 6,32 / 7,16 / 9,04 mm; Servo, UBEC, Oberdeck > 10 | ≥ 1 |
| Lenkgestänge ↔ Getriebehülle / Akku-Entnahmeweg / Servo / Servo-Anlenkung / Kardanwelle | **1,30** / 2,52 / 3,48 / 6,76 / 7,33 mm | ≥ 1 |
| Servo-Anlenkung ↔ UBEC / Servo / Regler / Oberdeck / Mittelstütze (Version 14, in Version 15 unverändert) | **2,26** / **2,25** / 6,20 / 9,03 / 9,44 mm (Version 13: 2,24 / 2,67 / 6,94 / 8,32 / 9,26) | ≥ 1 |
| Servo-Saver ↔ Oberdeck (Arm in Ruhe / Arm ausgerastet / Feder / Nabe) / Servo / Servo-Anlenkung (Nabe) / Abtrieb (Nabe) / Kardanwelle (Nabe) / Mittelstütze (Version 14; in Version 15 Nabe nachgemessen, unverändert) | 2,20 / **1,20** / 2,85 / 4,35 / 3,00 / 3,61 / 1,70 / 9,37 / 9,97 mm (Version 13: Arm 1,20 in Ruhe, 0,20 ausgerastet) | ≥ 1 |
| Servohorn ↔ Kardanwelle / Servo-Anlenkung | 7,11 / 4,72 mm | ≥ 1 |
| Servohalter ↔ UBEC / Kardanwelle / Servo | **1,80** / 2,16 / 0,50 (Servo sitzt im Halter) mm | ≥ 1 |
| Servolaschen ↔ Kardanwelle | 2,00 mm | ≥ 1 |
| Spurstange ↔ Rad / Querlenkerbock / Getriebehülle / Lagerbock | 2,47 / 3,48 (Fußfläche) / 5,61 / 6,42 mm | kollisionsfrei |
| Sturzstange ↔ Rad / Dämpferbrücke | 2,30 / 0 (Pfanne an ihrem Kugelkopf) mm | kollisionsfrei |
| Rad rechts ↔ Umlenkhebel rechts / Servo-Anlenkung / Lagerbock | 7,32 / 7,49 / 7,68 mm (eingefedert, voll rechts) | kollisionsfrei |
| C-Hub ↔ Rad / Radachse / Knochen-Hülle / Achsschenkel | 2,21 / 1,85 / 3,65 / 0,20 (Kingpin-Luft) mm | |
| Achsschenkel ↔ Rad / Radachse / Knochen-Hülle / Querlenker | 0,22 (Nabe zur Felge) / 0,35 / 3,64 / 5,14 mm | |
| Querlenker ↔ Grundplatte / Knochen-Hülle / C-Hub | 0,86 (ausgefedert) / 0,48 / 0,18 (Laschenspalt) mm | kollisionsfrei |
| Dämpfer ↔ Brücke / Querlenkerlasche / Grundplatte | 2,06 / 0,50 / 7,86 mm | |
| Dämpferbrücke ↔ Grundplatte | 2,00 mm | ≥ 1 |

## Schnittstellen zur Grundplatte

Gemessen: Lochmitten der Einsätze der Vorderachse gegen die Bohrungen der abgeleiteten Grundplatte v14 (Zylinderflächen r < 2 mm) und des Oberdecks, Abstand jeweils **0,000 mm**:

| Prüfung | Ergebnis (gemessen) |
|---|---|
| Frontschott | Einsätze (114,0 / ±18,0) und (152,0 / ±18,0); Oberdeck (115,0 / ±5,0), Auflage Z 84,200 |
| Querlenkerböcke | Einsätze (115,0 / ±30,5; ±39,5) und (151,0 / ±30,5; ±39,5); Fußflächen X 110…120 und 146…156, Y ±27…±43 |
| Lagerböcke | links (94,5 / 30,5; 39,5), Fußfläche X 90,5…98,5; rechts (92,75 / −46,5; −55,5), Fußfläche X 88,75…96,75 (≤ 97,75 ✓) |
| Servohalter (Fassung 3) | Einsätze (34,6 / −22,85), (34,6 / −12,85), (66,4 / −32,7), (76,4 / −32,7) |
| Befestigung | alle Teile mit M3 × 8 Senkkopf von unten in Gewindeeinsätze; die Grundplatte ist unverändert |

## Lasten (MECH-VAC-017)

Annahmen: 2,0 kg, Sprung 5 g, Vorderachse 40 % → **19,6 N senkrecht je Rad**, Seitenstoß und Frontalstoß am Rad je **50 N**. PETG ca. 47 MPa, Prusament PC ca. 60 MPa. Biegebalken σ = M/W, W = b·h²/6 (h in Lastrichtung).

| Teil, Stelle | Last | Moment | Querschnitt | σ | Sicherheit PETG (PC) |
|---|---|---|---|---|---|
| **Querlenker, Dämpferlasche** (Sollbruchstelle) | Dämpferkraft 19,6 N × 1,96 / cos 11,8° = 39,1 N, Hebel Plattenkante X 145,5 ↔ Auge X 168,5 = 23 mm | 900 N·mm | 8 × 8 mm, W 85,3 mm³ | 10,6 MPa | **4,4** (5,7) |
| Querlenker, Platte innen | 19,6 N am Bolzen, Hebel bis zur Rohrkante ca. 39 mm, Platte 25 × 5 mm | 765 N·mm | W 104 mm³ | 7,4 MPa | 6,4 |
| Querlenker, Seitenstoß 50 N | Druck in der Platte 18,4 × 5 mm | – | 92 mm² | 0,5 MPa | > 50 |
| C-Hub, Knoten Ohr ↔ Kugelauge | Sturzstange 50 × 27 / 44,6 = 30 N, Schub/Zug 8 × 3,4 mm | – | 27 mm² | 1,1 MPa | > 40 |
| C-Hub, Steg unten (nach Review 1: 2,3 mm) | 50 N über den Steg 8 × 2,3 mm | – | 18,4 mm² | 2,7 MPa | > 17 |
| Achsschenkel, **unterer Arm** (Fassung 2: 12 × 4 mm) | 50 N am Aufstandspunkt (41,2 mm unter K0), Kingpin-Ohren 33,4 mm auseinander → **89 N** am unteren, 39 N am oberen Kingpin, waagerecht; Hebel Auge ↔ Nabe 8 mm | 712 N·mm | Biegung um die Hochachse: W = 4 · 12²/6 = 96 mm³ | 7,4 MPa | **6,3** (8,1) |
| Achsschenkel, oberer Arm 8 × 6 mm | 39 N waagerecht bzw. 19,6 N senkrecht am Hebel 15 mm | 312 / 294 N·mm | W 64 / 48 mm³ | 4,9 / 6,1 MPa | 9,6 / 7,7 |
| Kingpin-Ohr C-Hub unten (Lochleibung) | 89 N auf Bund Ø 4 × 3,5 mm | – | 14 mm² | 6,4 MPa | 7,3 |
| Querlenkerbock | Lagerkraft ca. 12 N, Hebel 9 mm | 108 N·mm | W 427 mm³ | 0,25 MPa | > 100 |
| Dämpferbrücke, Arm zum Dämpferauge | 50 N (statt 39 N, wie Fassung 1), Hebel 23,6 mm (Mittelteil Y 20,38 ↔ Auge Y 44) | 1 180 N·mm | 6 × 12 mm, W 144 mm³ | 8,2 MPa | 5,7 |
| Frontschott | 2 × 39,1 N Dämpferkraft über 4 Schrauben in die Vorderwand, Rahmen 7 × 6 mm | < 470 N·mm | W 49 mm³ | < 9,6 MPa | > 4,9 |

- **Ergebnis:** Kleinste Sicherheit **4,4 an der Dämpferlasche des Querlenkers** (≥ 1,5 ✓). C-Hub, Achsschenkel, Böcke, Schott und Brücke haben alle eine höhere Sicherheit (≥ 4,9). Der untere Achsschenkelarm ist dafür 12 mm breit; mit 8 mm (wie oben) läge er bei ca. 2,8 und damit unter dem Querlenker. Die Lasche des Querlenkers ist mit dem kleineren Hebelverhältnis weniger belastet als in Fassung 1 (Sicherheit 3,5). 🔧 Sprungtest am Prototyp.
- **Lenkung, begrenzt durch den Servo-Saver:** größtes Auslösemoment 0,62 Nm (μ 0,3, ausrastend; nach Review 1, vorher 0,61). Kraft an der Saver-Kugel 0,62 / 0,025 = 24,9 N, gleich an der Kugel des rechten Umlenkhebels (Parallelogramm, Arm 25 mm, 8 × 6 mm): 622 N·mm / 64 mm³ = 9,7 MPa → Sicherheit **4,8**. Spurstangenkraft höchstens ca. 28,4 N, Spurhebel 21,6 mm: 613 N·mm → 9,6 MPa → **4,9**. Lenkgestänge-Arm links 19,5 mm bei ca. 28,4 N: 554 N·mm → 8,7 MPa → **5,4**. Saver-Arm (8 × 4 mm, PC): 24,9 N × 25 mm / 21,3 mm³ = 29,2 MPa → 2,1. Alle ≥ 1,5 ✓. Lagerbock (Säule 8 × 16, 30 mm hoch, 28,4 N): Sicherheit 9,5.

## Druckhinweise (MECH-VAC-016)

| Teil | Lage auf dem Bett | Stützen | Hinweis |
|---|---|---|---|
| Frontschott | Unterseite (Z 29) | keine (Querriegel der Oberdeck-Auflage als Brücke) | Einsätze der Brücke waagerecht |
| Querlenkerbock (4 ×) | Seitenfläche (X), Sackloch nach oben | keine | wie hinten |
| Querlenker | Plattenunterseite | wenig (Rohr, Lasche) | Lasche in Schichtrichtung belastet |
| C-Hub | Säulen-Vorderseite (X) | unter den Kingpin-Ohren | Kingpin-Bohrungen Ø 4,1 nach dem Druck mit dem Bund prüfen |
| Achsschenkel | äußere Stirnfläche der Lagernabe (Nabenachse senkrecht) | unter Spurhebel und oberem Auge | Lagersitze rund und maßhaltig; unteres Auge mit kurzem Einsatz (Bohrung durchgehend 4 mm) |
| Dämpferbrücke | flach (X-Fläche) | keine | 2,5D |
| Umlenkhebel | Hebelplatte unten | keine | Lagersitze senkrecht; rechts drei Einsätze von unten (Spurstange, Servo-Anlenkung) bzw. oben (Lenkgestänge) |
| Lagerbock | Fußfläche | keine | Bund oben |
| Servohalter | Unterseite | unter der vorderen Laschenauflage | |
| Saver-Nabe | Hornseite unten | keine | Rastnocken oben, 45° |
| Saver-Arm | Oberseite unten (Kerben oben) | keine | |

- **Bauraum (MECH-FZG-003):** größtes Teil Dämpferbrücke 102,0 × 77,5 × 6,0 mm, alle Teile ≤ 256 mm. 🔧 Slicer-Prüfung durch den Nutzer.
- **Wandstärken** (Soll ≥ 1,2 mm, an Lagersitzen ≥ 2 mm), **nach Review 1 neu gemessen** in Version 13: Prüfskript über alle 101 Bohrungen (konkave Zylinder bis Ø 12) der 19 Druckteile, `measureMinimumDistance` von jeder Bohrungsfläche zu allen nicht angrenzenden Flächen desselben Körpers, Treffer mit der Mitte der Messstrecke außerhalb des Körpers verworfen; Absätze koaxialer Bohrungen (Lagerschultern) und konkave Verrundungen von Hand aussortiert. Radiale Wand der Radlagersitze zusätzlich mit Punktproben (Raster 10°, 0,2 mm). Kleinste Wand je Stelle:

  | Teil | Stelle | Wand (mm) |
  |---|---|---|
  | Frontschott | Einsätze Grundplatte (Y ±18), außen / innen | **1,20** / 2,80 (Version 11: 0,38) |
  | Frontschott | Einsätze Oberdeck / Dämpferbrücke | 2,20 / > 3,5 |
  | Querlenkerbock | Einsätze / Stiftbohrung Ø 3,1 | 1,50 / 2,75 |
  | Querlenker | Stiftrohr Ø 3,2 / Einsatz Dämpferlasche / Bolzen | 1,90 / 2,00 / 2,40 |
  | C-Hub | Kingpin-Bohrung unten / oben | **1,95** / 1,95 (Version 11 unten: 0,77) |
  | C-Hub | Einsatz Kugelauge / Bolzenbohrung | 2,00 / 2,40 |
  | Achsschenkel | Radlagersitze radial (Lagersitz ≥ 2) | 2,5 |
  | Achsschenkel | Kingpin-Einsätze oben / unten (kurz), Spurhebel-Einsatz | 2,00 / 2,00 / 2,00 |
  | Dämpferbrücke | Bohrungen und Einsätze | ≥ 3,40 |
  | Umlenkhebel | Lagersitze Ø 8,1 radial (Lagersitz ≥ 2) | 2,00 |
  | Umlenkhebel | Einsätze Kugelköpfe (rechts: Servo-Anlenkung) | 2,00 (1,20) |
  | Lagerbock | Einsatz oben (Achsschraube) / Einsätze Grundplatte | 1,20 / 1,50 |
  | Servohalter | Einsätze Servolaschen vorne / hinten | **1,20** / **1,20** (Version 11: 0,50 / 0,60) |
  | Servohalter | Einsätze Grundplatte rechts (Füße) / hinten | 1,20 / 1,50 |
  | Saver-Nabe | Senkungen Ø 6 nach außen / Schraubenbohrung ↔ Aussparung Hornnabe / Einsatz im Zapfen | **1,20** / **1,30** / 1,50 (Version 11: Bohrungen brachen aus, 0,70; in Version 14 und nach dem tieferen Senkungsboden in Version 15 nachgemessen, unverändert; Senkungsboden Z 74,7 ↔ Aussparung Hornnabe Z 71,9: 2,80) |
  | Saver-Arm | Zapfenbohrung ↔ Kerbe / Einsatz Kugelkopf | **1,30** / 2,00 (Version 11: 0,20; in Version 14 nachgemessen, unverändert) |

  Dazu: C-Hub-Ohr unten 3,5 mm, Steg/Arm unten 2,3 mm, Querlenkerplatte 5 mm. Keine Wand an einer Bohrung liegt unter 1,2 mm.
- **Toleranzen:** Bohrungen M3 Ø 3,2 (`va_bohrung`), Lagersitze + `va_lager_spiel` 0,1 mm (vorläufig, Probedruck, siehe Passungsproben), Stift im Bock Ø 3,1, Kingpin-Bund Ø 4,1, Saver-Zapfen 7,0 / Bohrung 7,2. Gewindeeinsätze Pos. 30 (Bohrung Ø 4 × 6 vorläufig) und Pos. 108 (Ø 4 × 4).
- **Material:** PETG für den Test, Prusament PC für das fertige Modell (Saver-Teile nur PC).

## Fräsbarkeit (MECH-VAC-023, SOLL)

- **Dämpferbrücke:** 2,5D, Prüfskript ohne Befund (siehe oben).
- **Querlenkerböcke:** wie hinten, Profil in X extrudiert, zwei Aufspannungen.
- **Lagerböcke:** Quader 8 × 16 mit Bund und Bohrungen von oben/unten: 2,5D in zwei Aufspannungen.
- **Umlenkhebel:** Platte mit Nabe und Augen, alle Achsen senkrecht: 2,5D von oben bzw. unten; die Erhöhung am rechten Hebel entfällt in Fassung 2 (Kugel hängend), beide Hebel in einer bzw. zwei Aufspannungen. Innenecken zwischen Arm und Nabe sind scharf – für Alu mit r ≥ 1,5 nachziehen (Abweichung, Phase 3).
- **Servohalter:** nicht 2,5D in einer Aufspannung (Laschenauflage vorne und Füße auf verschiedenen Höhen), als Druckteil vorgesehen; Abweichung begründet (kein Alu-Teil geplant).

## Montagefolge, Einstellen und Wartung (MECH-VAC-020)

1. Gewindeeinsätze einschmelzen: Schott 10, Böcke je 2, Querlenker je 1, C-Hub je 1, Achsschenkel je 2 (Pos. 30) + 1 kurz unten (Pos. 108), Umlenkhebel links 2 / rechts 3, Lagerböcke je 3, Servohalter 8, Saver-Nabe 1, Saver-Arm 1, Dämpferbrücke 2.
2. Schott mit 4 × M3 × 8 Senkkopf von unten, Lagerböcke (je 2 × M3 × 8), Servohalter (4 × M3 × 8, Lochbild Fassung 3; alle Senkkopf, Pos. 24). Dämpferbrücke mit 4 × M3 × 10 Zylinderkopf (Pos. 18) von vorne ans Schott; Kugelköpfe der Sturzstangen hinten einschrauben.
3. Achsschenkel: Lager einpressen, Radachse von innen durchstecken, Kugelkopf des Spurhebels von unten. In den C-Hub setzen, Kingpin-Passschrauben (Pos. 75) oben von oben und unten von unten in die Einsätze des Achsschenkels (**keine flüssige Schraubensicherung**: Achsschenkel aus PC, siehe Pos. 67. Passschraube bis zum Anschlag des Bundes an der Stirn des Messingeinsatzes anziehen; die Vorspannung schließt sich zwischen Bund und Einsatz, der Kunststoff trägt sie nicht. Nach den ersten Fahrten nachziehen. Die Gewindeeinsätze vorher **bündig zur Ohrseite** des Auges einpressen (oben zur Oberseite, unten zur Unterseite), denn an ihrer Stirn liegt der Bund an. **Gewindelänge** der Passschrauben bei Lieferung prüfen und sonst kürzen: unten ≤ 4 mm (bündig mit dem kurzen Einsatz Pos. 108; hinter dem Auge dreht nach 0,50 mm der Becher der Radachse, ab ca. 4,4 mm Gewinde berührt es ihn), oben ≤ 6 mm (bündig mit dem Einsatz; zum Becher bleiben 1,79 mm). **Passscheiben Pos. 110 kommen unter den Kopf** (zwischen Kopf und Ohr); die Luft von 0,2 mm zwischen Ohr und Auge ist innen schon auf beiden Seiten vorhanden. Spiel je Seite = Bund − Scheibe − Ohr, Axialspiel des Achsschenkels gesamt = Summe beider Seiten − 0,4 mm. Ausgelegt auf ca. **0,2 mm** Axialspiel (Summe 0,6 mm, je Seite 0,3 mm): **oben** Bund 5 − Ohr 4,0 − 0,3 → Scheibe **0,7 mm** (0,5 + 0,2); **unten** Bund 4 − Ohr 3,5 − 0,3 → Scheibe **0,2 mm**, bzw. bei Bund 5 Scheibe **1,2 mm** (1,0 + 0,2). Mit Scheiben nach Bund − Ohr − 0,2 (Fassung vor Review 6: 0,8 / 0,3 / 1,3 mm) wäre das Spiel 0 und das C-Hub-Ohr würde zwischen Scheibe und Auge eingeklemmt. **Ziel:** Der Achsschenkel dreht ohne Klemmen und hat kaum Axialspiel; den Stapel am Teil so wählen (Bundlänge und Ohrdicke streuen). Kugelkopf der Sturzstange auf den C-Hub.
4. C-Hub mit M3 × 25 (Pos. 22) + Stoppmutter (Pos. 28) in die Gabel des Querlenkers. Querlenker mit Stift 3 × 40 (Pos. 60) zwischen die Böcke, Böcke mit je 2 × M3 × 8 Senkkopf (Pos. 24) von unten.
5. Dämpfer unten M3 × 14 (Pos. 19) mit 1,5 mm Scheiben (3 × Pos. 29) in die Lasche, oben M3 × 25 (Pos. 22) + Scheiben 1,5 (3 × Pos. 29) + Distanzhülse 6 (Pos. 77) + Stoppmutter (Pos. 28) an die Brücke. Sturzstange einhängen.
6. Umlenkhebel: Lager einpressen, Kugelköpfe einschrauben (Spurstange und – rechts – Servo-Anlenkung hängend von unten, Lenkgestänge stehend von oben), mit Messinghülse (Pos. 76), Scheibe DIN 433 (Pos. 80) und M3 × 14 (Pos. 19) auf den Lagerbock. Lenkgestänge und Servo-Anlenkung (Gewindestangen Pos. 78) zusammenschrauben: erste Pfanne aufschrauben, **Stoppmutter (Pos. 28) vor der zweiten Pfanne aufdrehen**, dann die zweite Pfanne; Länge nach Schritt 8 voreinstellen. Lenkgestänge und Spurstangen einhängen.
7. Servo **mit dem Abtrieb nach hinten** in den Halter (4 × M3 × 8 Zylinderkopf an den Laschen, Pos. 17), Kabel vorne nach rechts führen. Servo auf Mitte (1500 µs, ohne Trimmung), Alu-Horn aufsetzen und mit der Abtriebsschraube (Lieferumfang Servo bzw. Horn) festziehen, **bevor** die Nabe aufgesetzt wird (die Nabe verdeckt sie danach). Über der Hornnabe (Oberkante Z 71,7) bleiben in der Aussparung der Saver-Nabe (Ø 10,4, Z 69,2…71,9) nur **0,2 mm** Höhe: bei Lieferung prüfen, dass der Kopf der Abtriebsschraube in der Hornnabe versenkt ist bzw. **höchstens 0,2 mm übersteht**. Sonst die Aussparung über den Parameter **`va_horn_h`** vertiefen (Oberkante der Aussparung = `va_sv_z0` + `va_horn_h` − `va_horn_arm_t` + 0,2 mm; `va_horn_h` auf Nabenhöhe plus Überstand des Kopfes setzen, höchstens ca. +1,6 mm, sonst wird die Wand zum Senkungsboden der Hornschrauben, heute 2,80 mm, dünner als 1,2 mm). Saver-Nabe mit 2 × M3 × 8 Zylinderkopf (Pos. 17) auf das Horn (Schraube endet bündig mit der Hornunterseite, nicht länger nehmen: unter dem Horn sind nur 0,5 mm Luft zum Servogehäuse), Arm nach hinten rechts (210°, parallel zum Servo-Arm des rechten Umlenkhebels) auf den Zapfen, Feder (Pos. 79), Scheibe DIN 9021 (Pos. 80), Vorspannschraube M3 × 12 Zylinderkopf (Pos. 109) bis zur Einbaulänge 12,5 mm (Nocken müssen in den Kerben sitzen: Nocken und Kerben liegen auf der Armachse). Servo-Anlenkung einhängen. Zum Schluss das Oberdeck mit 2 × M3 × 8 Zylinderkopf (Pos. 17) von oben auf das Schott (Einsätze X 115 / Y ±5).
8. **Lenkungsmitte einstellen:** Längen vorab mit dem Messschieber Kugelmitte–Kugelmitte einstellen. Dazu an der fertigen Stange (Pfannen aufgeschraubt, Kugelköpfe noch nicht eingedrückt) entlang der Stange **Außenkante zu Außenkante der Kugelsitze** messen, also von der äußeren Wand der einen Pfannenbohrung zur äußeren Wand der anderen, und **einen Kugeldurchmesser (5 mm) abziehen**. Nicht über die Außenkontur der Pfannen messen. Die Sollmaße: **Servo-Anlenkung 57,71 mm** (räumlich; die 55,05 mm aus dem Grundriss sind zu kurz, der Saver stünde ca. 9° schief), **Lenkgestänge 96,68 mm** (räumlich = Grundriss), Spurstangen 43,54 / 43,37 mm, Sturzstangen 49,83 mm. Dann Servo auf 1500 µs; Servo-Anlenkung fein so nachstellen, dass Saver-Arm und Servo-Arm des rechten Umlenkhebels parallel stehen; Lenkgestänge so, dass der linke Umlenkhebel in Mittellage steht; dann die Spurstangen so, dass beide Räder geradeaus (Vorspur 0) stehen. Zum Schluss an Lenkgestänge und Servo-Anlenkung je die Kontermutter (Stoppmutter M3, Pos. 28) gegen die Pfanne festziehen. Danach Endpunkte im Sender: inneres Rad 30° (≈ −23,3° / +30,8° am Abtrieb).

**Wartung:**
- **Querlenker, C-Hub, Achsschenkel tauschen:** Dämpfer unten lösen, Sturzstange und Spurstange abziehen, 4 Bockschrauben von unten lösen → Querlenker mit Böcken, Stift, C-Hub und Achsschenkel herausnehmen. Achsschenkel einzeln: 2 Kingpin-Schrauben. Schott, Oberdeck, Grundplatte bleiben montiert ✓.
- **Umlenkhebel tauschen:** Pfannen abziehen, Achsschraube M3 × 14 von oben lösen ✓.
- **Servo tauschen:** siehe Servohalter ✓ (🔧 Kippen unter dem Oberdeck am Prototyp prüfen).

## Bodenfreiheit (MECH-VAC-021, SOLL)

In Konstruktionslage liegen die tiefsten Druckteile bei **Z 23,5** (Querlenkergabel und C-Hub-Lasche um den Bolzen Z 27,5) bzw. **Z 24,21** (unteres Kingpin-Ohr des C-Hubs, gemessen). Darunter liegt der Kopf der unteren Kingpin-Passschraube: Mit der vorläufigen Kopfhöhe 3 mm (Ø 7) und dem Nachlauf 4° läge seine Unterkante direkt am Ohr (ohne Scheibe, Abstand Auge ↔ Kopf 3,7 mm) bei Z 21,26 (Fassung 1: ca. 18,2). **Nach Review 6** sitzt die Passscheibe unter dem Kopf; der Kopf liegt dann um die Bundlänge unter dem Auge, also um (Bund − 3,7) × cos 4° tiefer: **Bund 4** (Scheibe 0,2) → Unterkante **Z 20,96** ≥ 20 ✓; **Bund 5** (Scheibe 1,2) → **Z 19,96**, 0,04 mm unter Z 20 (Restabweichung < 0,5 mm, nach der Entscheidung zu MECH-VAC-021 zulässig und hiermit dokumentiert). Das Axialspiel zwischen C-Hub und Achsschenkel ändert den Abstand Kopf ↔ Boden nicht, weil der Kopf fest am Achsschenkel sitzt und dieser über Rad und Radachse den Bodenkontakt trägt (Review 7). Bevorzugt wird deshalb Bund 4 mm unten (Pos. 75: 2 × Bund 4 unten, 2 × Bund 5 oben). Erreicht durch die Nutzerentscheidung 2026-12-28: unteres Auge im Achsschenkel 4 mm mit kurzem Einsatz (vorher 6), C-Hub-Ohr unten 3,5 mm (vorher 4). Rad und Radachse liegen tiefer (erlaubt). Achsschenkel tiefster Punkt Z 27,8.

## Masse (MECH-VAC-022, SOLL)

19 Druckteile **143,4 g** in PETG (100 % Füllung, obere Grenze), 135,5 g in PC ✓ (≤ 150 g). Nach Review 1 schwerer (Version 11: 140,6 g), vor allem durch die größere Saver-Nabe (+2,7 g); nach Review 2 ist die Nabe 1 mm niedriger (−0,6 g, Version 13: 144,0 g); der tiefere Senkungsboden nach Review 3 nimmt 12,1 mm³ weg (Summe gerundet unverändert 143,4 g / 135,5 g).

## Parametertest (MECH-VAC-001)

| Test | Ergebnis |
|---|---|
| **Ableitung Skelett v14 → v21, Grundplatte v11 → v14** (Fassung 2) | Echte Parameteränderung des Skeletts: `rad_durchmesser` 82 → 83, `rad_breite_v` 32 → 31, Servo X 77,35 → 58,75 / Y −22,1 → −17,85, Getriebe-Hülle ±24,86 → ±18,6 ab X 80,4, Dämpfer 69, Radachsen-Lage. Zeitleiste nach `updateAllReferences()` ohne Fehler; danach alle Parameteränderungen dieser Fassung. |
| **`radstand` 280 mm im Skelett → Ableitung aktualisieren** (Nutzerfreigabe 2026-12-28) | **bestanden.** Skelett `radstand` = 280 mm: Zeitleiste des Skeletts (327 Elemente) ohne Fehler, `achse_x` 140 mm, gespeichert als **v22**. Hier `Document.updateAllReferences()`: Ableitung auf v22, Zeitleiste (911 Elemente) **ohne Fehler**. Alle Achsteile folgen der Achse um +7,00 mm in X (Schott 116,5…163,5, Böcke 117…127 / 153…163, Querlenker 127,5…175,5, C-Hubs, Achsschenkel, Räder, Brücke 163,5…169,5, Dämpfer), Servo, Servohalter, Saver und Horn folgen dem Skelett-Servo (+7,00). **Lagerböcke, Umlenkhebel und Lenkgestänge bleiben stehen** (Lochbild der Grundplatte: `va_lk_x` hängt am XT60, `va_lk_x_rechts` ist fest), Spurstangen und Servo-Anlenkung passen ihre Länge an (Spurstangen 43,73 / 44,16 mm, Servo-Anlenkung 49,64 mm im Grundriss, räumlich 52,57 mm). Prüfmaße 0, Radmitte 108,50 / 41,50, Dämpfer-Reserve 0,10, Hebel 1,96. Interferenz: die gewollten Paare und zusätzlich Querlenker ↔ reservierte Fußflächen (je 362,8 mm³), weil die Grundplatte (eigene Ableitung v14) bei 266 mm stehen bleibt – wie beim Test der Hinterachse. Danach Skelett zurück auf 266 mm, ohne Fehler, gespeichert als **v23**; hier erneut aktualisiert: Ableitung auf v23, Zeitleiste ohne Fehler, **alle 2 271 Parameterwerte und alle 95 Körper (Volumen, Hüllquader) identisch** mit dem Stand vor dem Test. |
| Stellungen (9 Bewegungsprüfungen), Sturzverstellung `va_sl_dl` −1,41…+1,42 mm | ohne Fehler |

![Parametertest Radstand 280](images/vorderachse-radstand-280.png)

*Parametertest bei `radstand` 280 mm (Skelett v22), von oben (vorne ist unten). Die Achse ist mit Rädern, Querlenkern, Schott und Brücke 7 mm nach vorne gewandert; Lagerböcke, Umlenkhebel und Lenkgestänge stehen auf dem Lochbild der Grundplatte (266 mm), die Spurstangen sind länger.*

Hinweis für einen echten Radstandwechsel: Mit Grundplatte Fassung 3 sind `lk_x_rechts` und damit `va_lk_x_rechts` fest; Lagerböcke und Umlenkhebel wandern nicht mit. Das Servo wandert mit dem Skelett, das Servohalter-Lochbild der Grundplatte über deren Formel ebenfalls.

## Messpunkte bei Lieferung

Alle vorläufigen Maße messen, Parameter ersetzen, dann `va_dphi_aus`/`va_dphi_ein` (bis `va_radhub` = −11,667/+23,333), `va_lk_phi_l30`/`va_lk_phi_r30` (inneres Rad 30°) neu bestimmen und die Bewegungsprüfung (9 Stellungen) wiederholen:

1. **Lage der Radachse im Rad** (Skelett `radachse_lage_schaetzung`): beim ersten Zusammenbau prüfen; davon hängen `va_n1_innen`, der Becher im Achsschenkel und `radachse_v_spiel` ab.
2. **Rad vorne:** Felgentiefe innen 18 mm ist gemessen; die Felge im Hüllkörper endet konservativ an der Anlage von B4. Knappe Abstände Achsschenkel ↔ Felge 0,22 mm (axial) am Teil prüfen.
3. **CVA-Dämpfer vorne:** gemessen (69 / 18, Auge 7/4/4, Körper 17); offen nur Augenmitte bis Körper (`va_d_auge_l` 10) und Stiel (`va_d_stiel_d` 6). Nach dem Ändern `va_ql_dl` so wählen, dass `va_daempfer_reserve` klein und ≥ 0 bleibt.
4. **Kugelpfannen/Spannschlösser 54539:** Pfannen (`va_pfanne_d`, `va_pfanne_ueber`, heute Ersatzmaß C3), Verstellweg; Längen 3 × 32 für 49,83 mm und 3 × 23 für 43,54 / 43,37 mm. Kugelkopf MB8 gemessen (4,5). **Kugelpfannen der Gewindestangen (Pos. 78):** Kugelmitte bis Pfannenende und Gewindetiefe messen (*a*, heute 9,38 mm angenommen) und die Stangen danach ablängen: Kugelmitte–Kugelmitte Lenkgestänge 96,68 mm, Servo-Anlenkung 57,71 mm (räumlich). **Pfannen in 54539 zählen:** Pos. 61 nennt 7 Kugelpfannen, gebraucht werden 12 (hinten 4, vorne Sturzstangen 4 und Spurstangen 4); fehlende Pfannen kommen aus Pos. 11 (Bausatz: Kugelpfannen der Lenkung, die Bausatz-Lenkstange wird nicht verwendet; Anzahl und Gewinde M3 am Teil prüfen) oder werden nachgekauft (Pfannen 5 mm wie Pos. 78).
5. **Servo Savöx SC-1258TG+:** Laschen-Lochabstand und -höhe (`va_servo_loch_dx`, `va_servo_loch_dy`, `va_servo_lasche_z`, `va_servo_lasche_l`), Lage und Höhe des Abtriebs von der hinteren Stirn (`va_servo_ab_dx`, `va_servo_abtrieb_h`), Kabelausgang.
6. **Alu-Servohorn:** Nabenhöhe und -durchmesser (`va_horn_hub_d`), Befestigungslöcher (`va_horn_loch_r`, jetzt 8,1: ggf. so nachbohren; ändert sich der Wert, folgt die Nabe über `va_sv_nabe_d_unten`), Arme auf 24 mm kürzen. **Hornschrauben:** M3 × 8, Kopf auf dem Senkungsboden Z 74,7, darunter 5,5 mm Nabe → die Schraube greift die vollen 2,5 mm des Hornarms und endet bündig mit dem Horn (nach Review 3; Version 14: Kopf bei Z 75, ca. 2,2 mm Eingriff). Gewinde im Horn prüfen. Weicht die Dicke des Hornarms ab, `va_horn_arm_t` ändern; der Senkungsboden folgt über `va_sv_senk_z`. **Abtriebsschraube des Horns** (nach Review 6): Der Kopf muss in der Hornnabe versenkt sein bzw. darf höchstens 0,2 mm überstehen (Aussparung der Saver-Nabe bis Z 71,9, Hornnabe bis Z 71,7); sonst `va_horn_h` um den Überstand erhöhen, das vertieft die Aussparung (höchstens ca. +1,6 mm wegen der Wand zum Senkungsboden).
7. **Kingpin-Passschraube:** Kopf (`va_kp_kopf_d`, `va_kp_kopf_h`), Bundlänge (oben 5, unten 4 oder 5 mm) und **Gewindelänge**: unten ≤ 4 mm (bündig mit dem kurzen Einsatz, sonst berührt das Gewinde ab ca. 4,4 mm den Becher der Radachse, Spalt 0,50 mm), oben ≤ 6 mm (bündig mit dem Einsatz, Spalt zum Becher 1,79 mm); längeres Gewinde kürzen. Passscheiben unter dem Kopf nach Schritt 3 wählen (oben 0,7, unten 0,2 bzw. bei Bund 5 1,2 mm; Ziel: dreht ohne Klemmen, kaum Axialspiel). Bodenfreiheit neu bewerten (heute Kopf 3 mm, Unterkante Z 20,96 mit Bund 4 bzw. 19,96 mit Bund 5).
8. **Feder Servo-Saver:** Federrate, Einbaulänge für 0,4 Nm; 🔧 Auslösemoment am Prototyp messen und Vorspannung einstellen.
9. **Lager 5x11x4 / 5x8x2,5:** Sitze per Probedruck (`va_lager_spiel`, Passungsproben); Innenring 5x8 für den Bund (`va_ulh_bund_d`).
10. **Gewindeeinsätze:** Pos. 30 (`va_einsatz_d`, `va_einsatz_t`) und kurz Pos. 108 (`va_einsatz_t_kurz`).

## Vorgaben an spätere Baugruppen

- **Vorderachsgetriebe 4WD:** ersetzt das Frontschott auf dem Lochbild (114 / 152, ±18), Oberdeck-Auflage bis Z 84,2 an (115 / ±5), Anlage der Dämpferbrücke an der Vorderseite X 156,5 mit Einsätzen (±10 / 36 und 73). Füße an den Löchern Y ±18 dürfen wie beim Hinterachsgetriebe über die Skelett-Hülle ±18,6 hinausgehen (Schott-Schienen ±21,2, Z ≤ 37). Freihalten: vordere Servolasche und Servohalter-Auflage (X 78,9…86,7, Y −31…−7,75, Z 47,8…57,5), das Lenkgestänge (X ≤ 79,1 bei |Y| ≤ 18,6, Z 67…75; heute 1,30 mm zur Hülle), die Spurstangen (Y ≥ 27 links, ≤ −32 rechts, Z ca. 29…74 im Federweg), die Sturzstangen (X 134…157, Z 56…100). Knochen N3: Kreuzstift-Abstand 58,15…60,44 mm über Federweg und Lenkung.
- **Karosseriehalter und Rammschutz** (dort nachziehen, hier nicht geändert): Die gemessenen Dämpfer ändern die Werte, die „Karosseriehalter und Rammschutz“ von der Vorderachse v8 übernommen hat:

  | Parameter dort | Vorderachse v8 | Vorderachse Fassung 2 (über alle 9 Stellungen) | Folge |
  |---|---|---|---|
  | `kr_va_daempfer_dx` (vorderste Kante der Dämpfer) | 47,3 (X 180,3) | **47,5 (X 180,5)** | Träger vorne nur noch ca. 0,85 mm statt 1,05 mm vor den Dämpfern (< 1 mm) |
  | `kr_va_daempfer_y` (Dämpfer innen) | 36,8 | 37,36 | mehr Platz |
  | `kr_va_daempfer_z` (tiefster Punkt) | 31,2 | **ca. 30,1** (Hüllquader, ausgefedert) | Flansch vorne (bis Z 30) nachprüfen |
  | `kr_va_daempfer_b` (Dämpfer außen) | 58,8 | **63,15** | Balken/Puffer `kr_v_halb_b` 61 decken die Dämpfer nicht mehr ganz ab |
  | Dämpfer oben / Brücke oben | Z 95,7 / 98,2 | **Z 105,0 / 108,5** | über der vorläufigen Karosseriehöhe vorne `kr_karo_z_v` 105: Karosserie messen |
  | `kr_va_ql_dx` (Querlenker vorne) | 35,5 (X 168,5) | unverändert | – |
  | Außenseite Dämpferbrücke | X 162,5 | unverändert | – |

- **Elektronikhalter / Akkuhalter:** Der Akku kann jetzt in jeder Lenkstellung entnommen werden (Lenkgestänge ≥ 2,52 mm zum Entnahmeweg). Über dem UBEC laufen die Servo-Anlenkung (ab Z 51,4, kleinster Abstand 2,26 mm eingefedert, voll links) und der Saver-Arm (Z 78…82, ausgerastet bis 83); UBEC-Halter dort nur bis Z 49. Servokabel kommt vorne aus dem Servo (Abtrieb hinten), Führung entlang Y −49 nach hinten. Zwischen Mittelstütze (X ≤ 15) und Servo-Anlenkung bleiben ≥ 9,44 mm.

## Abweichungen und offene Punkte

1. **Frontschott nicht vollständig in der Getriebe-Hülle (MECH-VAC-002):** Die Bodenschienen um die Löcher Y ±18 reichen bis **Y ±21,2**, die Hülle des Skeletts v21 nur bis ±18,6 (2 × 930,6 mm³; dazu die verlangte Oberdeck-Auflage 1 114,8 mm³). Die Breite ergibt sich aus Einsatz Ø 4 an Y ±18 plus Mindestwand 1,2 mm (18 + 2 + 1,2 = 21,2); in Version 11 reichten die Schienen nur bis ±20,38, die Wand war 0,38 mm. Das echte Hinterachsgetriebe hat an derselben Stelle Füße bis ±22,5. **Vom Nutzer als gewollt abgenommen (2026-12-29, nach Review 1 mit ±21,2);** Abstand zu den Böcken 5,80 mm, zu Wellenräumen 13,03 mm, zu den Knochen 13,21 mm. Vorgabe ans 4WD-Getriebe: Füße wie hinten.
2. **`radachse_v_spiel` = −1,50 mm (bis 2026-12-29 Kriterium von MECH-VAC-005, 0 ± 0,5):** Der Wert gehört dem Skelett v21 (Lage der Radachse geschätzt, Knochen-Lage vorne); die Vorderachse kann ihn nicht ändern. Für 4WD ist die Knochen-Prüfung mit den gemessenen Grenzen maßgeblich (Kreuzstift-Abstand 58,15…60,44 mm bei Schiebeweg 4 + 6,5 mm). **Nutzerentscheidung 2026-12-29:** Kriterium durch die Knochen-Prüfung ersetzt (erfüllt), Lage der Radachse beim ersten Zusammenbau prüfen.
3. **Servolasche vorne und Servohalter-Auflage in der Getriebe-Hülle (MECH-VAC-011, 151,9 / 416,8 mm³):** in Fassung 1 als gewollt entschieden, mit der neuen Servo-Lage vorhanden (Skelett setzt das Servo 1,5 mm hinter die Hülle). Vom Nutzer am 2026-12-29 weiter als gewollt abgenommen. Nach Review 1 ist die Laschenauflage für die Wand an den Einsätzen 0,7 mm länger (bis X 86,7), der Servohalter liegt dadurch mit 416,8 statt 362,1 mm³ in der Hülle.
4. **Servo tauschen** braucht wegen der 2,25 mm Überdeckung durch das Oberdeck ein leichtes Kippen (🔧).
5. **Karosseriehalter/Rammschutz:** Vorgaben oben (Träger 0,85 mm vor den Dämpfern, Dämpfer breiter, höher) – dort in einem eigenen PR nachziehen.
6. **Ackermann bei kleinen Einschlägen** in der Rechtskurve unter 80 % (24 % bei 10°, 0,2° absolut); bei vollem Einschlag 98 / 98 %.
7. **Lenkgestänge und Servo-Anlenkung** nicht aus 54539 (Kugelmitte–Kugelmitte räumlich 96,68 / 57,71 mm; im Grundriss 96,68 / 55,05 mm): Ersatz Gewindestange M3 ca. 78 / 39 mm mit Kugelpfannen (Pos. 78, erlaubt laut MECH-VAC-018).
8. **Vorspur** konstruktiv 0,07° Nachspur je Rad, mit der Spurstange (0,03 mm) auf 0 einstellbar.
9. **Frontschott über der Getriebehülle** (Oberdeck-Auflage Z 80,6…84,2), von MECH-VAC-002 verlangt.
10. **Hornschrauben** (Review 2 und 3, Hinweis): erledigt in Version 15. Der Senkungsboden liegt auf Z 74,7 (`va_sv_senk_z`), M3 × 8 greift die vollen 2,5 mm des Hornarms und endet bündig mit dem Horn (0,5 mm Luft zum Servogehäuse). Gewinde im Horn bei Lieferung prüfen (Messpunkt 6).
11. **Schraubensicherung an den Kingpins** (beim Abgleich nach Review 4 gefunden, nicht geändert): Montageschritt 3 nennt „mittelfeste Sicherung“ für die Passschrauben in den Gewindeeinsätzen des Achsschenkels, Stückliste Pos. 67 sagt „nicht an Kunststoffgewinden bzw. Gewindeeinsätzen in PC verwenden“. **Erledigt nach Review 5:** keine flüssige Sicherung; Passschraube auf Anschlag des Bundes am Messingeinsatz anziehen, nach den ersten Fahrten nachziehen (Schritt 3).
12. **Kingpin-Passscheiben, Gewindelänge, Abtriebsschraube** (Review 6): erledigt in Doku und Stückliste. Scheiben unter dem Kopf (oben 0,7, unten 0,2 bzw. 1,2 mm, Axialspiel ca. 0,2 mm; vorher 0 mm), Gewinde unten ≤ 4 / oben ≤ 6 mm, Abtriebsschraube höchstens 0,2 mm über der Hornnabe (sonst `va_horn_h`). Bei Lieferung prüfen (Messpunkte 6 und 7). Bodenfreiheit mit Bund 5 unten Z 19,96 (0,04 mm unter dem Ziel, dokumentiert); bevorzugt Bund 4 (Z 20,96).

## Entscheidungen in der Umsetzung (nicht im Anforderungsdokument vorgegeben)

- **Dämpfer vor der Achse** (wie TT-02B und gespiegelte Hinterachse): Dämpferbrücke vor dem Schott, Dämpfer davor mit Distanzhülse 6 mm.
- **Fassung 2: Servo mit Abtrieb hinten** (Fassung 1: vorne), Saver-Arm nach hinten rechts; Grund siehe Lenkung.
- **Fassung 2: Servo-Anlenkung als Parallelogramm** (Saver-Arm = Servo-Arm des rechten Umlenkhebels, 25 mm unter 210°), Kugel am Umlenkhebel hängend.
- **Fassung 2: Lenkgestänge-Arme 165° / 195°** statt 150° / 180°, damit das Gestänge hinter der Getriebe-Hülle bleibt.
- **Fassung 2: unterer Achsschenkelarm 12 mm breit** (Festigkeit mit dem 4-mm-Auge).
- **Fassung 2: Frontschott oben auf ±18,6** begrenzt (Hülle), Bodenschienen nach Review 1 ±21,2 (Nutzerentscheidung 2026-12-29).
- **Nach Review 1: Saver-Nocken auf der Armachse**, 90° zum Schraubenbild des Horns; Hornschrauben auf r 8,1 (Horn ggf. nachbohren) und Nabe unter dem Arm Ø 24,6, damit Senkungen und Bohrungen ≥ 1,2 mm Wand haben.
- **Nach Review 2: Saver-Höhe mit Hub:** Der Hub beim Ausrasten (`va_sv_rippe_h`) ist in `va_sv_v_z` eingerechnet; der Arm liegt in Ruhe 2,2 mm und ausgerastet 1,2 mm unter dem Oberdeck. Kugelhöhe am Umlenkhebel unverändert (Kinematik im Grundriss).
- **Nach Review 3: Senkungsboden der Hornschrauben** als Parameter `va_sv_senk_z` aus Hornarmdicke und Schraubenlänge (`va_horn_schraube_l` 8 mm): M3 × 8 endet bündig mit dem Horn.
- **Nach Review 1: Servohalter** hinten und vorne verlängert (Wand an den Laschen-Einsätzen), **C-Hub** Steg und Arm unten 0,6 mm über der Ohr-Unterseite.
- **Kingpins als Passschrauben ISO 7379 (Bund Ø 4, Gewinde M3)**, **Rastnocken-Saver** (axial, Druckfeder), **Umlenkhebel-Lagerung** auf Messinghülse 5 × 0,9 mit M3-Schraube (wie Fassung 1).

## Parameterliste (Benutzerparameter)

414 Benutzerparameter mit Präfix `va_` (Version 16), jeder mit Kommentar. Nach Review 4 sind die Kommentare von `va_sh_x_hinten`, `va_sh_x_vorne`, `va_sa_l`, `va_ulh_u_z`, `va_ulh_u_h` und `va_fs_y` berichtigt (Ausdrücke und Werte unverändert). Skelett-Parameter stehen mit `_Ref`. Werte in Konstruktionslage, direkt aus Fusion ausgelesen. Prüfmaße (`va_radhub`, `va_lenk_l`, `va_lenk_r`, `va_servo_phi`, `va_pruef_*`, `va_daempfer_hub_bedarf`, `va_daempfer_reserve`, `va_hebel`, `va_daempfer_neig`, `va_sv_feder_reserve`) steuern nichts im Modell. Kommentare aus Fassung 1 sind teilweise noch ohne Umlaute geschrieben.

| Parameter | Ausdruck | Wert | Kommentar |
|---|---|---|---|
| `va_ql_y` | `35 mm` | 35,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Querlenkerbock Mitte Fussflaeche quer (= ql_y) |
| `va_ql_dx` | `18 mm` | 18,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Querlenkerbock Mitte Fussflaeche vor/hinter der Achse (= ql_dx), Stuetzweite 36 mm |
| `va_ql_fuss_l` | `10 mm` | 10,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Fussflaeche Querlenkerbock laengs (= ql_l) |
| `va_ql_fuss_b` | `16 mm` | 16,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Fussflaeche Querlenkerbock quer (= ql_b) |
| `va_gp_paar_d` | `9 mm` | 9,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Lochabstand Zweierlochbild (= gp_paar_d) |
| `va_gp_getriebe_dx` | `19 mm` | 19,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Getriebe-Lochbild vor/hinter der Achse (= gp_getriebe_dx, X 114/152) |
| `va_gp_getriebe_y` | `18 mm` | 18,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Getriebe-Lochbild quer (= gp_getriebe_y) |
| `va_od_luft` | `1 mm` | 1,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Oberdeck 1 mm ueber der Zahnradabdeckung (= od_luft) |
| `va_od_z` | `antrieb_z_Ref + abdeckung_r_Ref + va_od_luft` | 84,200 mm | abgeleitet: Unterkante Oberdeck = od_z Grundplatte (84,2 mm), Auflagehoehe Frontschott (MECH-VAC-002) |
| `va_od_dx` | `18 mm` | 18,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Oberdeck-Loecher 18 mm hinter der Vorderachse (= od_getriebe_dx, X 115) |
| `va_od_y` | `5 mm` | 5,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Oberdeck-Loecher quer (= od_loch_y) |
| `va_lk_l` | `8 mm` | 8,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Fussflaeche Lagerbock Lenkhebel laengs (= lk_l) |
| `va_lk_b` | `16 mm` | 16,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Fussflaeche Lagerbock Lenkhebel quer (= lk_b) |
| `va_lk_x` | `xt60_x_Ref + xt60_b_Ref / 2 + 1 mm + va_lk_l / 2` | 94,500 mm | Schnittstelle Grundplatte v14 (Formel übernommen, von Hand nachziehen): Lagerbock Lenkhebel links Mitte längs (= lk_x, 94,5 mm, 1 mm vor dem XT60) |
| `va_lk_x_rechts` | `92.75 mm` | 92,750 mm | Schnittstelle Grundplatte v14 (Wert übernommen, Grundplatte hat keine Favoriten-Parameter; ändert sich die Grundplatte, von Hand nachziehen): Lagerbock Lenkhebel rechts Mitte längs, fest 92,75 mm wie lk_x_rechts der Grundplatte Fassung 3 (MECH-CHA-024); nicht über X 97,75; folgt dem Radstand nicht |
| `va_lk_y_links` | `35 mm` | 35,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Lagerbock Lenkhebel links Mitte quer (= lk_y_links) |
| `va_lk_y_rechts` | `51 mm` | 51,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Lagerbock Lenkhebel rechts Mitte quer, Betrag (= lk_y_rechts) |
| `va_sh_x_hinten` | `servo_x_Ref - servo_l_Ref / 2 - 4 mm` | 34,600 mm | Schnittstelle Grundplatte v14 (Formel übernommen, von Hand nachziehen): Lochbild Servohalter hinten (= gp_sh_x_hinten, 34,6 mm, folgt dem Servo; Grundplatte Fassung 2: 53,2) |
| `va_sh_dy` | `5 mm` | 5,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Lochbild Servohalter hinten quer zur Servomitte (= gp_sh_dy) |
| `va_sh_y_aussen` | `max(servo_y_Ref - servo_b_Ref / 2 - 5 mm; ubec_y_Ref + ubec_b_Ref / 2 + va_gp_rand)` | -32,700 mm | Schnittstelle Grundplatte v14 (Formel übernommen, von Hand nachziehen): Lochbild Servohalter rechts (= gp_sh_y_aussen, -32,7 mm): 5 mm neben dem Servo, mindestens va_gp_rand zum UBEC |
| `va_sh_x_vorne` | `servo_x_Ref + servo_l_Ref / 2 - 2.5 mm` | 76,400 mm | Schnittstelle Grundplatte v14 (Formel übernommen, von Hand nachziehen): Lochbild Servohalter vorderes Loch rechts (= gp_sh_x_vorne, 76,4 mm, folgt dem Servo; Grundplatte Fassung 2: 95,0) |
| `va_sh_dx` | `10 mm` | 10,000 mm | Schnittstelle Grundplatte v14 (Wert uebernommen, Grundplatte hat keine Favoriten-Parameter; aendert sich die Grundplatte, von Hand nachziehen): Lochbild Servohalter rechts Lochabstand laengs (= gp_sh_dx) |
| `va_bohrung` | `3.2 mm` | 3,200 mm | Bohrung M3 im Druck (+0,2 mm, MECH-VAC-016) |
| `va_einsatz_d` | `4 mm` | 4,000 mm | Gewindeeinsatz M3 kurz (Stueckliste Pos. 30): Bohrung, vorlaeufig wie Hinterachse, bei Lieferung messen |
| `va_einsatz_t` | `6 mm` | 6,000 mm | Gewindeeinsatz M3 kurz: Bohrtiefe, vorlaeufig wie Hinterachse, bei Lieferung messen |
| `va_kopf_d` | `6 mm` | 6,000 mm | Senkung fuer M3-Zylinderkopf (dk 5,5 mm + Spiel) |
| `va_lager_spiel` | `0.1 mm` | 0,100 mm | Passung Lagersitz: Zugabe auf den Durchmesser, vorlaeufig, per Probedruck einstellen (MECH-VAC-016) |
| `va_wand_min` | `1.2 mm` | 1,200 mm | Mindestwand Druck (MECH-VAC-016) |
| `va_durch` | `2 mm` | 2,000 mm | Modellierhilfe: Zugabe fuer durchgehende Schnitte und Ueberlappungen beim Vereinen |
| `va_kugel_h` | `4.5 mm` | 4,500 mm | Kugelkopf 5 mm MB8 (= Tamiya 50592): Kugelmitte über Auflage 4,5 mm, gemessen 2026-12-28 (messwerte-bausatz.md § 8; Fassung 1: 6 vorläufig) |
| `va_pfanne_d` | `8 mm` | 8,000 mm | Kugelpfanne: Hüllkörper-Durchmesser 8 mm, Ersatzmaß Lenkstange C3 gemessen 2026-12-28 (§ 8), Pfannen 54539 nach Lieferung messen (Fassung 1: 9) |
| `va_pfanne_ueber` | `3 mm` | 3,000 mm | Kugelpfanne: Überstand über die Kugelmitte 3,0 mm, Ersatzmaß Lenkstange C3 gemessen (§ 8), 54539 nach Lieferung messen (Fassung 1: 4,5) |
| `va_stange_d` | `3 mm` | 3,000 mm | Spannschloss/Gewindestange M3: Durchmesser Huellkoerper |
| `va_versatz` | `lenkachse_versatz_Ref` | 20,000 mm | Lenkachse innerhalb der Radmitte, entlang der Radachse (= lenkachse_versatz Skelett, MECH-VAC-005) |
| `va_nachlauf` | `4 deg` | 4,000° | Nachlauf fest im C-Hub, vorlaeufig 4 Grad (MECH-VAC-006) |
| `va_spreizung` | `0 deg` | 0,000° | Spreizung (Lenkachse gegen Senkrechte, Vorderansicht) in Konstruktionslage, vorlaeufig 0 Grad (MECH-VAC-006) |
| `va_sturz` | `-1 deg` | -1,000° | Sturz statisch in Konstruktionslage, vorlaeufig -1 Grad (MECH-VAC-006); einstellbar ueber die Sturzstange (va_sl_dl) |
| `va_eps` | `-va_sturz - va_spreizung` | 1,000° | abgeleitet: Neigung der Radachse gegen die Lenkachse im Achsschenkel (Sturz und Spreizung in Konstruktionslage) |
| `va_k0_dx` | `-va_versatz * sin(va_eps) * sin(va_nachlauf)` | -0,024 mm | abgeleitet: Radmitte minus Lenkachspunkt K0, laengs |
| `va_k0_dy` | `va_versatz * ( cos(va_eps) * cos(va_spreizung) - sin(va_eps) * cos(va_nachlauf) * sin(va_spreizung) )` | 19,997 mm | abgeleitet: Radmitte minus K0, quer |
| `va_k0_dz` | `va_versatz * ( cos(va_eps) * sin(va_spreizung) + sin(va_eps) * cos(va_nachlauf) * cos(va_spreizung) )` | 0,348 mm | abgeleitet: Radmitte minus K0, Hoehe |
| `va_k0_x` | `achse_x_Ref - va_k0_dx` | 133,024 mm | abgeleitet: K0 = Punkt der Lenkachse auf der Radachse (Ursprung Achsschenkel/C-Hub), laengs |
| `va_k0_y` | `rad_y_v_Ref - va_k0_dy` | 88,503 mm | abgeleitet: K0 quer (Lenkachse in Radmittenhoehe, Soll 88,5 mm) |
| `va_k0_z` | `rad_z_Ref - va_k0_dz` | 41,152 mm | abgeleitet: K0 Hoehe |
| `va_ql_z` | `38.5 mm` | 38,500 mm | Querlenkerachse innen: Höhe (Stift im Bock), aus Kinematikrechnung; Fassung 2: +0,5 mm mit der Radmitte (Rad Ø 83), Geometrie wie Fassung 1 |
| `va_ch_b_dy` | `-32.500 mm` | -32,500 mm | C-Hub: Bolzen zum Querlenker quer zur Radmitte (Konstruktionslage), aus Kinematikrechnung |
| `va_ch_b_dz` | `-14.000 mm` | -14,000 mm | C-Hub: Bolzen zum Querlenker Hoehe zur Radmitte, aus Kinematikrechnung |
| `va_b0_y` | `rad_y_v_Ref + va_ch_b_dy` | 76,000 mm | abgeleitet: Bolzen aussen quer in Konstruktionslage |
| `va_b0_z` | `rad_z_Ref + va_ch_b_dz` | 27,500 mm | abgeleitet: Bolzen aussen Hoehe in Konstruktionslage |
| `va_b_hx` | `achse_x_Ref - va_k0_x` | -0,024 mm | abgeleitet: Bolzen im C-Hub-System (rel. K0), laengs |
| `va_b_hy` | `va_b0_y - va_k0_y` | -12,503 mm | abgeleitet: Bolzen im C-Hub-System, quer |
| `va_b_hz` | `va_b0_z - va_k0_z` | -13,652 mm | abgeleitet: Bolzen im C-Hub-System, Hoehe |
| `va_ql_l` | `sqrt(( va_b0_y - va_ql_y ) ^ 2 + ( va_b0_z - va_ql_z ) ^ 2)` | 42,450 mm | abgeleitet: Querlenkerlaenge Achse innen bis Bolzen aussen |
| `va_ql_phi0` | `atan(( va_b0_z - va_ql_z ) / ( va_b0_y - va_ql_y ))` | -15,018° | abgeleitet: Querlenkerwinkel in Konstruktionslage (negativ = aussen tiefer) |
| `va_ql_dphi` | `0 deg` | 0,000° | Stellung der Aufhaengung: Querlenkerdrehung gegen Konstruktionslage (0 = Konstruktionslage, va_dphi_aus, va_dphi_ein) |
| `va_ql_phi` | `va_ql_phi0 + va_ql_dphi` | -15,018° | abgeleitet: Querlenkerwinkel in der Stellung |
| `va_b_y` | `va_ql_y + va_ql_l * cos(va_ql_phi)` | 76,000 mm | abgeleitet: Bolzen aussen quer (Stellung) |
| `va_b_z` | `va_ql_z + va_ql_l * sin(va_ql_phi)` | 27,500 mm | abgeleitet: Bolzen aussen Hoehe (Stellung) |
| `va_ch_e_dx` | `6.000 mm` | 6,000 mm | C-Hub: Kugelmitte Sturzstange laengs zur Achse (Kugelkopf senkrecht auf dem oberen Arm) |
| `va_ch_e_dy` | `-26.899 mm` | -26,899 mm | C-Hub: Kugelmitte Sturzstange quer zur Radmitte, aus Kinematikrechnung |
| `va_ch_e_dz` | `30.620 mm` | 30,620 mm | C-Hub: Kugelmitte Sturzstange Hoehe zur Radmitte, aus Kinematikrechnung |
| `va_e0_x` | `achse_x_Ref + va_ch_e_dx` | 139,000 mm | abgeleitet: Kugel C-Hub laengs |
| `va_e0_y` | `rad_y_v_Ref + va_ch_e_dy` | 81,601 mm | abgeleitet: Kugel C-Hub quer (Konstruktionslage) |
| `va_e0_z` | `rad_z_Ref + va_ch_e_dz` | 72,120 mm | abgeleitet: Kugel C-Hub Hoehe (Konstruktionslage) |
| `va_e_hx` | `va_e0_x - va_k0_x` | 5,976 mm | abgeleitet: Kugel im C-Hub-System, laengs |
| `va_e_hy` | `va_e0_y - va_k0_y` | -6,902 mm | abgeleitet: Kugel im C-Hub-System, quer |
| `va_e_hz` | `va_e0_z - va_k0_z` | 30,968 mm | abgeleitet: Kugel im C-Hub-System, Hoehe |
| `va_fs_dx` | `23.5 mm` | 23,500 mm | Frontschott: Vorder- bzw. Rueckseite 23,5 mm vor/hinter der Achse (Spiegel des Hinterachsgetriebes, ha_gh_trommel_d / 2; X 109,5...156,5) |
| `va_sl_c_x` | `achse_x_Ref + va_fs_dx - va_kugel_h` | 152,000 mm | abgeleitet: innere Kugelmitte Sturzstange laengs (Kugelkopf an der Rueckseite der Daempferbruecke) |
| `va_sl_c_y` | `34.697 mm` | 34,697 mm | Sturzstange: innere Kugelmitte quer (an der Daempferbruecke), aus Kinematikrechnung |
| `va_sl_c_z` | `82.791 mm` | 82,791 mm | Sturzstange: innere Kugelmitte Höhe, aus Kinematikrechnung; Fassung 2: +0,5 mm mit der Radmitte |
| `va_sl_l0` | `sqrt(( va_e0_x - va_sl_c_x ) ^ 2 + ( va_e0_y - va_sl_c_y ) ^ 2 + ( va_e0_z - va_sl_c_z ) ^ 2)` | 49,828 mm | abgeleitet: Sturzstange Kugelmitte bis Kugelmitte in Konstruktionslage (Spannschloss 54539 3 x 32) |
| `va_sl_dl` | `0 mm` | 0,000 mm | Sturzverstellung: Laengenaenderung der Sturzstange gegen Konstruktionslage (MECH-VAC-006); 0 = va_sturz |
| `va_sl_lp` | `sqrt(( va_sl_l0 + va_sl_dl ) ^ 2 - ( va_e0_x - va_sl_c_x ) ^ 2)` | 48,103 mm | abgeleitet: Sturzstange, Laenge in der YZ-Ebene |
| `va_k_r0` | `va_e_hy - va_b_hy` | 5,601 mm | abgeleitet: Viergelenk, Bolzen -> Kugel im C-Hub, quer |
| `va_k_r1` | `va_e_hz - va_b_hz` | 44,620 mm | abgeleitet: Viergelenk, Bolzen -> Kugel im C-Hub, Hoehe |
| `va_k_d0` | `va_b_y - va_sl_c_y` | 41,303 mm | abgeleitet: Viergelenk, innere Kugel -> Bolzen, quer (Stellung) |
| `va_k_d1` | `va_b_z - va_sl_c_z` | -55,291 mm | abgeleitet: Viergelenk, innere Kugel -> Bolzen, Hoehe (Stellung) |
| `va_k_m` | `( va_sl_lp ^ 2 - va_k_d0 ^ 2 - va_k_d1 ^ 2 - va_k_r0 ^ 2 - va_k_r1 ^ 2 ) / 2` | -22,36 mm^2 | abgeleitet: Viergelenk-Gleichung a cos(k) + b sin(k) = m |
| `va_k_a` | `va_k_d0 * va_k_r0 + va_k_d1 * va_k_r1` | -22,36 mm^2 | abgeleitet: Viergelenk, Koeffizient a |
| `va_k_b` | `va_k_d1 * va_k_r0 - va_k_d0 * va_k_r1` | -21,53 mm^2 | abgeleitet: Viergelenk, Koeffizient b |
| `va_kappa` | `2 * atan(va_k_b / ( sqrt(va_k_a ^ 2 + va_k_b ^ 2) + va_k_a )) + acos(va_k_m / sqrt(va_k_a ^ 2 + va_k_b ^ 2))` | 0,000° | abgeleitet: Drehung des C-Hubs um X (Stellung, Viergelenk Querlenker/Sturzstange); 0 in Konstruktionslage |
| `va_t_x` | `achse_x_Ref - va_b_hx` | 133,024 mm | abgeleitet: Lage K0 (Stellung), laengs |
| `va_t_y` | `va_b_y - ( va_b_hy * cos(va_kappa) - va_b_hz * sin(va_kappa) )` | 88,503 mm | abgeleitet: Lage K0 (Stellung), quer |
| `va_t_z` | `va_b_z - ( va_b_hy * sin(va_kappa) + va_b_hz * cos(va_kappa) )` | 41,152 mm | abgeleitet: Lage K0 (Stellung), Hoehe |
| `va_rho` | `va_kappa + va_spreizung` | 0,000° | abgeleitet: Drehung der Lenkachse um X (Stellung): C-Hub + Spreizung |
| `va_w_y` | `va_t_y + va_k0_dy * cos(va_kappa) - va_k0_dz * sin(va_kappa)` | 108,500 mm | abgeleitet: Radmitte quer bei Geradeausstellung (Stellung) |
| `va_w_z` | `va_t_z + va_k0_dy * sin(va_kappa) + va_k0_dz * cos(va_kappa)` | 41,500 mm | abgeleitet: Radmitte Hoehe bei Geradeausstellung (Stellung) |
| `va_radhub` | `va_w_z - rad_z_Ref` | 0,000 mm | Pruefmass: Radhub gegen Konstruktionslage (+ = eingefedert) |
| `va_dphi_aus` | `-16.4371 deg` | -16,437° | Pruefstellung ausgefedert: Querlenkerwinkel, so bestimmt, dass va_radhub = -ausfederweg (Pruefskript) |
| `va_dphi_ein` | `31.7816 deg` | 31,782° | Pruefstellung eingefedert: Querlenkerwinkel, so bestimmt, dass va_radhub = +einfederweg (Pruefskript) |
| `va_fs_y` | `diff_abtrieb_y_Ref - gelenk_becher_Ref - 0.5 mm` | 20,382 mm | Frontschott: Bezugsbreite wie Hinterachsgetriebe (Skelett v21: 20,38 mm; außerhalb der Getriebe-Löcher Y +-18, breiter als die Getriebe-Hülle Y +-18,6, MECH-VAC-002); bestimmt das Mittelteil der Dämpferbrücke und va_fs_y_oben; die Bodenschienen folgen va_fs_schiene_y (nach Review 1) |
| `va_fs_x_h` | `achse_x_Ref - va_fs_dx` | 109,500 mm | abgeleitet: Rueckseite Frontschott (X 109,5) |
| `va_fs_x_v` | `achse_x_Ref + va_fs_dx` | 156,500 mm | abgeleitet: Vorderseite Frontschott = Anlage Daempferbruecke (X 156,5) |
| `va_fs_schiene_b` | `8 mm` | 8,000 mm | Frontschott: Breite der Bodenschienen (Gewindeeinsatz Grundplatte + Wand) |
| `va_fs_schiene_h` | `8 mm` | 8,000 mm | Frontschott: Hoehe der Bodenschienen |
| `va_fs_wand` | `6 mm` | 6,000 mm | Frontschott: Dicke der Vorderwand (Einsaetze fuer die Daempferbruecke) |
| `va_fs_rahmen` | `7 mm` | 7,000 mm | Frontschott: Stegbreite des Rahmens der Vorderwand und der Pfosten |
| `va_fs_oben_z` | `79 mm` | 79,000 mm | Frontschott: Oberkante der Vorderwand (unter der Getriebehuelle Z 80,6) |
| `va_fs_post_l` | `9 mm` | 9,000 mm | Frontschott: Oberdeck-Auflage, Laenge in X (Einsatz + Wand) |
| `va_fs_post_h` | `8.2 mm` | 8,200 mm | Frontschott: Oberdeck-Auflage, Hoehe des Querriegels unter Z 84,2 |
| `va_fs_bs_y` | `10 mm` | 10,000 mm | Frontschott: Schrauben der Daempferbruecke quer |
| `va_fs_bs_z1` | `36 mm` | 36,000 mm | Frontschott: untere Schrauben der Daempferbruecke, Hoehe |
| `va_fs_bs_z2` | `73 mm` | 73,000 mm | Frontschott: obere Schrauben der Daempferbruecke, Hoehe |
| `va_qb_d` | `va_ql_fuss_b` | 16,000 mm | Querlenkerbock: Rundung um den Stift (tangential an die Fussbreite) |
| `va_stift_d` | `3 mm` | 3,000 mm | Querlenkerachse: Stahlstift ISO 2338 3 m6 (MECH-VAC-003) |
| `va_stift_spiel_bock` | `0.1 mm` | 0,100 mm | Querlenkerachse: Spiel im Bock (Stift fest), per Probedruck einstellen |
| `va_stift_l` | `40 mm` | 40,000 mm | Querlenkerachse: Stiftlaenge 40 mm (ISO 2338 3 x 40) |
| `va_stift_luft` | `0.25 mm` | 0,250 mm | Querlenkerachse: Axialluft des Stifts je Ende im Sackloch |
| `va_ql_axial` | `0.5 mm` | 0,500 mm | Querlenker: Axialspiel zwischen Rohr und Bock je Seite |
| `va_ql_rohr_d` | `7 mm` | 7,000 mm | Querlenker: Rohr um die Achse innen |
| `va_ql_rohr_l` | `2 * va_ql_dx - va_ql_fuss_l - 2 * va_ql_axial` | 25,000 mm | abgeleitet: Rohrlaenge zwischen den Boecken |
| `va_stift_t` | `( va_stift_l + 2 * va_stift_luft - va_ql_rohr_l - 2 * va_ql_axial ) / 2` | 7,250 mm | abgeleitet: Sacklochtiefe des Stifts je Bock |
| `va_ql_dicke` | `5 mm` | 5,000 mm | Querlenker: Plattendicke (Sollbruchstelle, MECH-VAC-017) |
| `va_ql_y1` | `12 mm` | 12,000 mm | Querlenker: breiter innerer Teil bis 12 mm vom Rohr (Freigang zur Plattenkante ausgefedert) |
| `va_ch_lasche_b` | `8 mm` | 8,000 mm | C-Hub: Lasche unten fuer den Bolzen zum Querlenker, Breite in X |
| `va_ch_lasche_d` | `8 mm` | 8,000 mm | C-Hub: Lasche unten, Durchmesser um den Bolzen |
| `va_lasche_spalt` | `0.2 mm` | 0,200 mm | Spiel Lasche C-Hub in der Gabel des Querlenkers je Seite |
| `va_ql_wange` | `5 mm` | 5,000 mm | Querlenker: Wange der Gabel aussen |
| `va_ql_gabel_b` | `va_ch_lasche_b + 2 * va_lasche_spalt + 2 * va_ql_wange` | 18,400 mm | abgeleitet: Breite der Gabel aussen |
| `va_ql_gabel_d` | `8 mm` | 8,000 mm | Querlenker: Gabel, Durchmesser um den Bolzen |
| `va_ql_schlitz` | `7 mm` | 7,000 mm | Querlenker: Schlitz fuer die C-Hub-Lasche, Tiefe ab Bolzenmitte |
| `va_ql_platte_z` | `1 mm` | 1,000 mm | Querlenker: Platte 1 mm ueber die Querlenkerebene versetzt (Freigang zur Grundplatte ausgefedert) |
| `va_ql_dl` | `20.77 mm` | 20,770 mm | Dämpfer unten: Lage auf dem Querlenker ab der Achse (bestimmt Hebelverhältnis und Hubausnutzung); Fassung 2: 20,77 mm, damit der gemessene Hub 18 mm den Federweg 35 mm begrenzt (Reserve ca. 0,1 mm, Hebel ca. 1,96) |
| `va_dl_lasche` | `8 mm` | 8,000 mm | Querlenker: Daempferlasche, Querschnitt |
| `va_db_dicke` | `6 mm` | 6,000 mm | Daempferbruecke: Plattendicke (MECH-VAC-015), Alu spaeter gleich |
| `va_d_auge_d` | `daempfer_auge_d_Ref` | 7,000 mm | CVA-Dämpfer vorne: Auge außen 7 mm, Bohrung 4, gemessen (§ 7) |
| `va_d_auge_b` | `4 mm` | 4,000 mm | CVA-Dämpfer vorne: Auge Breite 4 mm, gemessen (§ 7) |
| `va_d_auge_l` | `10 mm` | 10,000 mm | CVA-Daempfer vorne: Augenmitte bis Koerper/Federteller, vorlaeufig |
| `va_d_spalt` | `1.5 mm` | 1,500 mm | Dämpfer: Scheiben zwischen Auge und Anlage oben und unten; Fassung 2: 1,5 mm (Auge gemessen nur 4 mm breit, sonst liegt der Stiel Ø 6 an der Querlenkerlasche an; wie ha_d_spalt) |
| `va_d_x` | `va_fs_x_v + va_db_dicke + va_d_distanz + va_d_spalt + va_d_auge_b / 2` | 172,000 mm | abgeleitet: Daempferebene laengs (vor der Bruecke, Spiegel der Hinterachse) |
| `va_daempfer_l_aus` | `daempfer_aus_v_Ref` | 69,000 mm | CVA-Dämpfer vorne: Augenabstand ausgefedert 69 mm, gemessen (§ 7, = daempfer_aus_v Skelett) |
| `va_daempfer_hub` | `daempfer_hub_v_Ref` | 18,000 mm | CVA-Dämpfer vorne: Hub 18 mm, gemessen (§ 7, = daempfer_hub_v Skelett) |
| `va_du_y` | `44.000 mm` | 44,000 mm | Daempfer oben: Lage quer an der Bruecke |
| `va_hebel_tt02b` | `1.5` | 1,5 | Hebelverhältnis Rad:Dämpfer Mindestwert 1,5 (MECH-VAC-013 Fassung 2, wie hinten ha_hebel_min) |
| `va_ql_phi_aus` | `va_ql_phi0 + va_dphi_aus` | -31,455° | abgeleitet: Querlenkerwinkel ausgefedert |
| `va_ql_phi_ein` | `va_ql_phi0 + va_dphi_ein` | 16,763° | abgeleitet: Querlenkerwinkel eingefedert |
| `va_l_y` | `va_ql_y + va_ql_dl * cos(va_ql_phi) - va_ql_dl_z * sin(va_ql_phi)` | 56,874 mm | abgeleitet: Daempfer unten quer (Stellung) |
| `va_l_z` | `va_ql_z + va_ql_dl * sin(va_ql_phi) + va_ql_dl_z * cos(va_ql_phi)` | 39,879 mm | abgeleitet: Daempfer unten Hoehe (Stellung) |
| `va_l_aus_y` | `va_ql_y + va_ql_dl * cos(va_ql_phi_aus) - va_ql_dl_z * sin(va_ql_phi_aus)` | 56,371 mm | abgeleitet: Daempfer unten quer, ausgefedert |
| `va_l_aus_z` | `va_ql_z + va_ql_dl * sin(va_ql_phi_aus) + va_ql_dl_z * cos(va_ql_phi_aus)` | 33,633 mm | abgeleitet: Daempfer unten Hoehe, ausgefedert |
| `va_l_ein_y` | `va_ql_y + va_ql_dl * cos(va_ql_phi_ein) - va_ql_dl_z * sin(va_ql_phi_ein)` | 52,868 mm | abgeleitet: Daempfer unten quer, eingefedert |
| `va_l_ein_z` | `va_ql_z + va_ql_dl * sin(va_ql_phi_ein) + va_ql_dl_z * cos(va_ql_phi_ein)` | 51,193 mm | abgeleitet: Daempfer unten Hoehe, eingefedert |
| `va_du_z` | `va_l_aus_z + sqrt(va_daempfer_l_aus ^ 2 - ( va_du_y - va_l_aus_y ) ^ 2)` | 101,515 mm | abgeleitet: Daempfer oben Hoehe, so dass der Daempfer ausgefedert genau va_daempfer_l_aus lang ist (Endanschlag begrenzt das Ausfedern) |
| `va_daempfer_l_ein` | `sqrt(( va_du_y - va_l_ein_y ) ^ 2 + ( va_du_z - va_l_ein_z ) ^ 2)` | 51,097 mm | abgeleitet: Augenabstand eingefedert |
| `va_daempfer_hub_bedarf` | `va_daempfer_l_aus - va_daempfer_l_ein` | 17,903 mm | Pruefmass: Daempferhub fuer den ganzen Federweg |
| `va_daempfer_reserve` | `va_daempfer_hub - va_daempfer_hub_bedarf` | 0,097 mm | Pruefmass: Hub minus Bedarf, >= 0 und klein = Daempfer begrenzt den Federweg (MECH-VAC-013) |
| `va_hebel` | `federweg_Ref / va_daempfer_hub_bedarf` | 1,955 | Pruefmass: Hebelverhaeltnis Rad:Daempfer gemittelt ueber den Federweg, muss >= va_hebel_tt02b sein (MECH-VAC-013) |
| `va_daempfer_l` | `sqrt(( va_du_y - va_l_y ) ^ 2 + ( va_du_z - va_l_z ) ^ 2)` | 62,966 mm | abgeleitet: Augenabstand in der Stellung |
| `va_daempfer_w` | `90 deg + atan(( va_l_y - va_du_y ) / ( va_du_z - va_l_z ))` | 101,798° | abgeleitet: Drehung Huellkoerper Daempfer um X |
| `va_daempfer_neig` | `90 deg - va_daempfer_w` | -11,798° | Pruefmass: Neigung des Daempfers gegen die Senkrechte (oben nach innen = negativ) |
| `va_d_koerper_d` | `daempfer_d_v_Ref` | 17,000 mm | CVA-Dämpfer vorne: Körper Ø 17 mm, gemessen (§ 7, = daempfer_d_v Skelett; Feder Ø 15,5) |
| `va_n1_becher_l` | `18 mm` | 18,000 mm | Radachse N1 (vorne gleiches Teil wie hinten): Becherlänge 18 mm, gemessen 2026-12-10 (§ 5) |
| `va_n1_becher_d` | `17 mm` | 17,000 mm | Radachse N1: Becher-Außendurchmesser 17 mm, gemessen (§ 5) |
| `va_n1_welle_d` | `5 mm` | 5,000 mm | Radachse N1: Wellendurchmesser 5 mm, belegt (Lager 5x11) |
| `va_n1_welle_l` | `14 mm` | 14,000 mm | Radachse N1: glatter Wellenabschnitt ca. 14 mm, gemessen (§ 5) |
| `va_n1_gewinde_d` | `4 mm` | 4,000 mm | Radachse N1: Gewinde M4 x 11 am Ende, gemessen (§ 5) |
| `va_n1_innen` | `va_versatz + radachse_v_ende_y_Ref - rad_y_v_Ref - radachse_v_l_Ref` | -9,600 mm | abgeleitet: offenes Becherende der Radachse entlang der Radachse ab K0 (negativ = innerhalb der Lenkachse); Fassung 2: Gewindeende nach Skelett v21 (radachse_v_ende_y, Lage geschätzt mit radachse_lage_schaetzung) |
| `va_u_becher` | `va_n1_innen + va_n1_becher_l` | 8,400 mm | abgeleitet: Becherboden entlang der Radachse ab K0 |
| `va_u_kreuz` | `va_n1_innen + gelenk_becher_Ref` | -3,041 mm | abgeleitet: Kreuzstift der Antriebswelle im Becher (4WD) entlang der Radachse ab K0 |
| `va_radlager_d` | `11 mm` | 11,000 mm | Radlager 5x11x4 (Pos. 14): Aussendurchmesser belegt, am Teil pruefen |
| `va_radlager_b` | `4 mm` | 4,000 mm | Radlager 5x11x4: Breite vorlaeufig, am Teil messen |
| `va_radlager_abstand` | `7.7 mm` | 7,700 mm | Achsschenkel: Lagerabstand Mitte-Mitte; aus Messung Becherende N1 bis Innenseite Sechskant B4 11,7 mm = Abstand + Lagerbreite (§ 5, wie ha_radlager_abstand) |
| `va_radlager_steg_d` | `8 mm` | 8,000 mm | Achsschenkel: Bohrung im Steg zwischen den Lagern (Welle 5 mm), Anschlag der Aussenringe = axiale Sicherung der Radachse |
| `va_as_spalt` | `0.5 mm` | 0,500 mm | Achsschenkel: Lager steht 0,5 mm ueber die Nabe vor (Abstand zum drehenden Becher bzw. Mitnehmer) |
| `va_as_lager_wand` | `2.5 mm` | 2,500 mm | Achsschenkel: Wand um die Lagersitze (>= 2 mm, MECH-VAC-016) |
| `va_as_nabe_d` | `va_radlager_d + va_lager_spiel + 2 * va_as_lager_wand` | 16,100 mm | abgeleitet: Aussendurchmesser Lagernabe Achsschenkel |
| `va_u_nabe` | `va_radlager_abstand + va_radlager_b` | 11,700 mm | abgeleitet: Becherboden bis Anlage Sechskant-Mitnehmer (wie Hinterachse) |
| `va_mitnehmer_d` | `12 mm` | 12,000 mm | Sechskant-Mitnehmer B4: Schlüsselweite 12 mm, gemessen (§ 5), Hüllkörper als Zylinder |
| `va_mitnehmer_l` | `5.9 mm` | 5,900 mm | Sechskant-Mitnehmer B4: Länge 5,9 mm, gemessen (§ 5) |
| `va_felge_innen_d` | `52 mm` | 52,000 mm | Rad vorne: Innendurchmesser Felge 52 mm, gemessen (§ 6) |
| `va_becher_luft` | `0.5 mm` | 0,500 mm | Achsschenkel/C-Hub: Luft der Kingpin-Augen zum Becher der Radachse (dreht mit dem Achsschenkel) |
| `va_kp_d` | `4 mm` | 4,000 mm | Kingpin: Passschraube ISO 7379, Bund 4 mm, Gewinde M3 (MECH-VAC-003 Kingpin-Schraube M3), vorlaeufig |
| `va_kp_spiel` | `0.1 mm` | 0,100 mm | Kingpin: Spiel des Bundes in der C-Hub-Bohrung, per Probedruck einstellen |
| `va_kp_kopf_d` | `7 mm` | 7,000 mm | Kingpin-Passschraube: Kopfdurchmesser, vorlaeufig, am Teil messen |
| `va_kp_kopf_h` | `3 mm` | 3,000 mm | Kingpin-Passschraube: Kopfhoehe, vorlaeufig, am Teil messen |
| `va_kp_luft` | `0.2 mm` | 0,200 mm | Kingpin: Axialluft zwischen Achsschenkel-Auge und C-Hub-Ohr |
| `va_as_auge_d` | `8 mm` | 8,000 mm | Achsschenkel: Kingpin-Augen, Durchmesser (Einsatz 4 mm + 2 mm Wand) |
| `va_as_auge_h` | `6 mm` | 6,000 mm | Achsschenkel: Kingpin-Augen, Hoehe (Gewindeeinsatz fuer den Kingpin) |
| `va_as_oben_luft` | `1.788 mm` | 1,788 mm | Achsschenkel: Luft oberes Kingpin-Auge und Spurhebel zum Becher (aus der Spurhebelhoehe der Kinematikrechnung, >= va_becher_luft) |
| `va_as_oben_z0` | `va_n1_becher_d / 2 + va_as_oben_luft` | 10,288 mm | abgeleitet: Unterkante oberes Achsschenkel-Auge und Spurhebel ueber K0 |
| `va_as_unten_z0` | `va_n1_becher_d / 2 + va_becher_luft` | 9,000 mm | abgeleitet: Oberkante unteres Achsschenkel-Auge unter K0 (Betrag) |
| `va_ch_ohr_h` | `4 mm` | 4,000 mm | C-Hub: Dicke der Kingpin-Ohren |
| `va_ch_ohr_d` | `8 mm` | 8,000 mm | C-Hub: Durchmesser der Kingpin-Ohren |
| `va_ch_steg` | `4 mm` | 4,000 mm | C-Hub: Hoehe der Verbindungsarme oben und unten (= Ohrdicke) |
| `va_ch_arm_b` | `3.5 mm` | 3,500 mm | C-Hub: Breite des schraegen Arms vom Ohr zur Saeule (Reifenfreigang bei vollem Einschlag) |
| `va_ch_arm_w` | `30 deg` | 30,000° | C-Hub: Richtung des schraegen Arms (Reifenfreigang bei lenkwinkel_max) |
| `va_ch_s_x0` | `14 mm` | 14,000 mm | C-Hub: Saeule vor der Lenkachse, Beginn laengs |
| `va_ch_s_x1` | `19 mm` | 19,000 mm | C-Hub: Saeule, Ende laengs |
| `va_ch_s_y0` | `-15 mm` | -15,000 mm | C-Hub: Saeule quer, innen (rel. K0) |
| `va_ch_s_y1` | `-7.5 mm` | -7,500 mm | C-Hub: Saeule quer, aussen (Reifenfreigang bei vollem Einschlag) |
| `va_sph_b` | `8 mm` | 8,000 mm | Spurhebel: Breite |
| `va_as_arm_b` | `8 mm` | 8,000 mm | Achsschenkel: Breite der Arme zwischen Kingpin-Augen und Lagernabe |
| `va_ackermann` | `1` | 1 | Ackermann-Anteil Soll (1 = 100 %, Nutzerentscheidung 2026-11-08: fest ca. 100 %); verstellt den Spurhebelwinkel linearisiert (va_sph_winkel), Ist-Werte per Pruefskript in docs/vorderachse.md |
| `va_ack_steig` | `12 deg` | 12,000° | Spurhebelwinkel je 100 % Ackermann-Anteil (Kinematikrechnung: ca. 8,3 % je Grad, linearisiert) |
| `va_sph_l` | `21.611 mm` | 21,611 mm | Spurhebel links: Laenge Lenkachse bis Kugelmitte (Grundriss), aus Kinematikrechnung |
| `va_sph_w100` | `12.575 deg` | 12,575° | Spurhebel links: Winkel nach innen gegen die Fahrzeuglaengsachse bei va_ackermann = 1, aus Kinematikrechnung |
| `va_sph_winkel` | `va_sph_w100 + ( va_ackermann - 1 ) * va_ack_steig` | 12,575° | abgeleitet: Spurhebelwinkel links nach innen (Hebel zeigt nach hinten) |
| `va_sph_x` | `-va_sph_l * cos(va_sph_winkel)` | -21,093 mm | abgeleitet: Spurhebelkugel links im Achsschenkelsystem, laengs |
| `va_sph_y` | `-va_sph_l * sin(va_sph_winkel)` | -4,705 mm | abgeleitet: Spurhebelkugel links im Achsschenkelsystem, quer |
| `va_sph_z` | `va_as_oben_z0 - va_kugel_h` | 5,788 mm | abgeleitet: Spurhebelkugel (beide Seiten) Hoehe ueber K0 entlang der Lenkachse (Kugelkopf haengend unter dem Spurhebel) |
| `va_sph_r_dl` | `-1.660 mm` | -1,660 mm | Spurhebel rechts: Laengenzugabe gegen links (eigene Teile links/rechts, Abgleich der Lenkasymmetrie aus den Lagerboecken) |
| `va_sph_r_dw` | `-9.957 deg` | -9,957° | Spurhebel rechts: Winkelzugabe gegen links |
| `va_sph_rx` | `-( va_sph_l + va_sph_r_dl ) * cos(va_sph_winkel + va_sph_r_dw)` | -19,930 mm | abgeleitet: Spurhebelkugel rechts (gespiegeltes System), laengs |
| `va_sph_ry` | `-( va_sph_l + va_sph_r_dl ) * sin(va_sph_winkel + va_sph_r_dw)` | -0,911 mm | abgeleitet: Spurhebelkugel rechts (gespiegeltes System), quer |
| `va_s0_x` | `va_k0_x + va_sph_x * cos(va_nachlauf) - va_sph_z * sin(va_nachlauf)` | 111,579 mm | abgeleitet: Spurhebelkugel links in Konstruktionslage, laengs |
| `va_s0_hz` | `va_sph_x * sin(va_nachlauf) + va_sph_z * cos(va_nachlauf)` | 4,303 mm | abgeleitet: Hilfsgroesse (Nachlauf gedreht) |
| `va_s0_y` | `va_k0_y + va_sph_y * cos(va_spreizung) - va_s0_hz * sin(va_spreizung)` | 83,798 mm | abgeleitet: Spurhebelkugel links in Konstruktionslage, quer |
| `va_s0_z` | `va_k0_z + va_sph_y * sin(va_spreizung) + va_s0_hz * cos(va_spreizung)` | 45,454 mm | abgeleitet: Spurhebelkugel links in Konstruktionslage, Hoehe |
| `va_s0r_x` | `va_k0_x + va_sph_rx * cos(va_nachlauf) - va_sph_z * sin(va_nachlauf)` | 112,739 mm | abgeleitet: Spurhebelkugel rechts (gespiegelt, Y positiv) in Konstruktionslage, laengs |
| `va_s0r_hz` | `va_sph_rx * sin(va_nachlauf) + va_sph_z * cos(va_nachlauf)` | 4,384 mm | abgeleitet: Hilfsgroesse rechts |
| `va_s0r_y` | `va_k0_y + va_sph_ry * cos(va_spreizung) - va_s0r_hz * sin(va_spreizung)` | 87,592 mm | abgeleitet: Spurhebelkugel rechts (gespiegelt) quer, Betrag |
| `va_s0r_z` | `va_k0_z + va_sph_ry * sin(va_spreizung) + va_s0r_hz * cos(va_spreizung)` | 45,535 mm | abgeleitet: Spurhebelkugel rechts Hoehe |
| `va_ulh_g_z` | `56.18 mm` | 56,180 mm | Umlenkhebel: Höhe der Spurstangenkugeln (hängend), aus Kinematikrechnung (Bump-Steer); Fassung 2: 56,18 mm (Radmitte +0,5, Spurhebelkugel +1,5 mit Kugelkopf 4,5; Bump-Steer neu minimiert) |
| `va_ulh_platte` | `6 mm` | 6,000 mm | Umlenkhebel: Dicke der Hebelplatte (Gewindeeinsaetze fuer die Kugelkoepfe) |
| `va_ulh_d_z` | `va_ulh_g_z + 2 * va_kugel_h + va_ulh_platte` | 71,180 mm | abgeleitet: Höhe der Kugeln für das Lenkgestänge (stehend auf der Hebelplatte) |
| `va_ulh_l_gx` | `19.418 mm` | 19,418 mm | Umlenkhebel links: Spurstangenkugel laengs zum Drehpunkt, aus Kinematikrechnung |
| `va_ulh_l_gy` | `6.664 mm` | 6,664 mm | Umlenkhebel links: Spurstangenkugel quer zum Drehpunkt |
| `va_ulh_l_dx` | `19.5 mm * cos(165 deg)` | -18,836 mm | Umlenkhebel links: Lenkgestaenge-Kugel laengs zum Drehpunkt |
| `va_ulh_l_dy` | `19.5 mm * sin(165 deg)` | 5,047 mm | Umlenkhebel links: Lenkgestaenge-Kugel quer zum Drehpunkt |
| `va_ulh_r_gx` | `18.558 mm` | 18,558 mm | Umlenkhebel rechts: Spurstangenkugel laengs zum Drehpunkt |
| `va_ulh_r_gy` | `5.428 mm` | 5,428 mm | Umlenkhebel rechts: Spurstangenkugel quer zum Drehpunkt |
| `va_ulh_r_dx` | `21.5 mm * cos(195 deg)` | -20,767 mm | Umlenkhebel rechts: Lenkgestaenge-Kugel laengs zum Drehpunkt |
| `va_ulh_r_dy` | `21.5 mm * sin(195 deg)` | -5,565 mm | Umlenkhebel rechts: Lenkgestaenge-Kugel quer zum Drehpunkt |
| `va_ulh_r_ux` | `va_sv_vx` | -21,651 mm | Umlenkhebel rechts: Kugel Servo-Anlenkung längs zum Drehpunkt; Fassung 2: gleich dem Saver-Hebel (Parallelogramm, Servowinkel = Drehwinkel rechter Umlenkhebel) |
| `va_ulh_r_uy` | `va_sv_vy` | -12,500 mm | Umlenkhebel rechts: Kugel Servo-Anlenkung quer zum Drehpunkt; Fassung 2: Parallelogramm mit dem Saver-Hebel |
| `va_lk_r_y` | `-va_lk_y_rechts` | -51,000 mm | abgeleitet: Drehpunkt Umlenkhebel rechts quer (Vorzeichen) |
| `va_servo_ab_dx` | `10.2 mm` | 10,200 mm | Servo: Abtriebsachse ab Gehäusestirn auf der Abtriebsseite (Fassung 2: Abtrieb hinten), vorläufig (Standardservo), am Teil messen |
| `va_servo_ab_x` | `servo_x_Ref - servo_l_Ref / 2 + va_servo_ab_dx` | 48,800 mm | abgeleitet: Servo-Abtriebsachse längs; Fassung 2: Abtrieb HINTEN (Servo gedreht), damit Saver und Lenkgestänge (X ca. 73) sich nicht treffen |
| `va_servo_ab_y` | `servo_y_Ref` | -17,850 mm | abgeleitet: Servo-Abtriebsachse quer (Gehaeusemitte) |
| `va_sv_vx` | `va_sv_r * cos(va_sv_w)` | -21,651 mm | abgeleitet: Kugel der Servo-Anlenkung längs zur Abtriebsachse (Geradeaus) |
| `va_sv_vy` | `va_sv_r * sin(va_sv_w)` | -12,500 mm | abgeleitet: Kugel der Servo-Anlenkung quer zur Abtriebsachse (Geradeaus) |
| `va_g0_x` | `va_lk_x + va_ulh_l_gx` | 113,918 mm | abgeleitet: Spurstangenkugel links innen, laengs (Konstruktionslage) |
| `va_g0_y` | `va_lk_y_links + va_ulh_l_gy` | 41,664 mm | abgeleitet: Spurstangenkugel links innen, quer |
| `va_gr0_x` | `va_lk_x_rechts + va_ulh_r_gx` | 111,308 mm | abgeleitet: Spurstangenkugel rechts innen, laengs |
| `va_gr0_y` | `va_lk_r_y + va_ulh_r_gy` | -45,572 mm | abgeleitet: Spurstangenkugel rechts innen, quer |
| `va_spst_l` | `sqrt(( va_s0_x - va_g0_x ) ^ 2 + ( va_s0_y - va_g0_y ) ^ 2 + ( va_s0_z - va_ulh_g_z ) ^ 2)` | 43,541 mm | abgeleitet: Spurstange links Kugelmitte bis Kugelmitte (Spannschloss 54539 3 x 23) |
| `va_spst_rl` | `sqrt(( va_s0r_x - va_gr0_x ) ^ 2 + ( va_s0r_y + va_gr0_y ) ^ 2 + ( va_s0r_z - va_ulh_g_z ) ^ 2)` | 43,371 mm | abgeleitet: Spurstange rechts Kugelmitte bis Kugelmitte (Spannschloss 54539 3 x 23) |
| `va_lg_l` | `sqrt(( va_lk_x + va_ulh_l_dx - va_lk_x_rechts - va_ulh_r_dx ) ^ 2 + ( va_lk_y_links + va_ulh_l_dy - va_lk_r_y - va_ulh_r_dy ) ^ 2)` | 96,682 mm | abgeleitet: Lenkgestaenge Kugelmitte bis Kugelmitte (Gewindestange M3 mit Kugelpfannen, Ersatz fuer 54539) |
| `va_sa_l` | `sqrt(( va_servo_ab_x + va_sv_vx - va_lk_x_rechts - va_ulh_r_ux ) ^ 2 + ( va_servo_ab_y + va_sv_vy - va_lk_r_y - va_ulh_r_uy ) ^ 2)` | 55,050 mm | abgeleitet: Servo-Anlenkung Kugelmitte bis Kugelmitte im Grundriss; räumlich sqrt(va_sa_l^2 + (va_sv_v_z - va_ulh_u_z)^2), diese Länge wird eingestellt (Gewindestange M3 mit Kugelpfannen, Stückliste Pos. 78, Ersatz für 54539) |
| `va_lk_phi` | `0 deg` | 0,000° | Stellung der Lenkung: Drehwinkel des linken Umlenkhebels (0 = geradeaus; + = Rechtskurve), Pruefstellungen siehe va_lk_phi_l30/_r30 |
| `va_gl_x` | `va_lk_x + va_ulh_l_gx * cos(va_lk_phi) - va_ulh_l_gy * sin(va_lk_phi)` | 113,918 mm | abgeleitet: Spurstangenkugel links innen (Stellung), laengs |
| `va_gl_y` | `va_lk_y_links + va_ulh_l_gx * sin(va_lk_phi) + va_ulh_l_gy * cos(va_lk_phi)` | 41,664 mm | abgeleitet: Spurstangenkugel links innen (Stellung), quer |
| `va_lw_x` | `va_gl_x - va_t_x` | -19,106 mm | abgeleitet: Spurstangenkugel links relativ zu K0, laengs |
| `va_lw_y` | `va_gl_y - va_t_y` | -46,839 mm | abgeleitet: dito quer |
| `va_lw_z` | `va_ulh_g_z - va_t_z` | 15,028 mm | abgeleitet: dito Hoehe |
| `va_lq1_y` | `va_lw_y * cos(va_rho) + va_lw_z * sin(va_rho)` | -46,839 mm | abgeleitet: Rueckdrehung um X |
| `va_lq1_z` | `-va_lw_y * sin(va_rho) + va_lw_z * cos(va_rho)` | 15,028 mm | abgeleitet: Rueckdrehung um X |
| `va_lq_x` | `va_lw_x * cos(va_nachlauf) + va_lq1_z * sin(va_nachlauf)` | -18,011 mm | abgeleitet: Spurstangenkugel links im Achsschenkelsystem, laengs |
| `va_lq_y` | `va_lq1_y` | -46,839 mm | abgeleitet: dito quer |
| `va_lq_z` | `-va_lw_x * sin(va_nachlauf) + va_lq1_z * cos(va_nachlauf)` | 16,324 mm | abgeleitet: dito Hoehe |
| `va_ll_m` | `( va_sph_x ^ 2 + va_sph_y ^ 2 + va_sph_z ^ 2 + va_lq_x ^ 2 + va_lq_y ^ 2 + va_lq_z ^ 2 - va_spst_l ^ 2 ) / 2 - va_lq_z * va_sph_z` | 6,003 mm^2 | abgeleitet: Gelenkgleichung Spurstange links |
| `va_ll_a` | `va_lq_x * va_sph_x + va_lq_y * va_sph_y` | 6,003 mm^2 | abgeleitet: Gelenkgleichung Spurstange, a |
| `va_ll_b` | `va_lq_y * va_sph_x - va_lq_x * va_sph_y` | 9,032 mm^2 | abgeleitet: Gelenkgleichung Spurstange, b |
| `va_delta_l` | `2 * atan(va_ll_b / ( sqrt(va_ll_a ^ 2 + va_ll_b ^ 2) + va_ll_a )) - acos(va_ll_m / sqrt(va_ll_a ^ 2 + va_ll_b ^ 2))` | 0,000° | abgeleitet: Drehung des Achsschenkels links um die Lenkachse (Stellung) |
| `va_dl_x` | `va_lk_x + va_ulh_l_dx * cos(va_lk_phi) - va_ulh_l_dy * sin(va_lk_phi)` | 75,664 mm | abgeleitet: Lenkgestaenge-Kugel links (Stellung), laengs |
| `va_dl_y` | `va_lk_y_links + va_ulh_l_dx * sin(va_lk_phi) + va_ulh_l_dy * cos(va_lk_phi)` | 40,047 mm | abgeleitet: Lenkgestaenge-Kugel links (Stellung), quer |
| `va_dq_x` | `va_dl_x - va_lk_x_rechts` | -17,086 mm | abgeleitet: Lenkgestaenge-Kugel links relativ zum rechten Drehpunkt, laengs |
| `va_dq_y` | `va_dl_y - va_lk_r_y` | 91,047 mm | abgeleitet: dito quer |
| `va_dq_m` | `( va_ulh_r_dx ^ 2 + va_ulh_r_dy ^ 2 + va_dq_x ^ 2 + va_dq_y ^ 2 - va_lg_l ^ 2 ) / 2` | -1,518 mm^2 | abgeleitet: Gelenkgleichung Lenkgestaenge |
| `va_dq_a` | `va_dq_x * va_ulh_r_dx + va_dq_y * va_ulh_r_dy` | -1,518 mm^2 | abgeleitet: Gelenkgleichung Lenkgestaenge, a |
| `va_dq_b` | `va_dq_y * va_ulh_r_dx - va_dq_x * va_ulh_r_dy` | -19,86 mm^2 | abgeleitet: Gelenkgleichung Lenkgestaenge, b |
| `va_lk_phi_r` | `2 * atan(va_dq_b / ( sqrt(va_dq_a ^ 2 + va_dq_b ^ 2) + va_dq_a )) + acos(va_dq_m / sqrt(va_dq_a ^ 2 + va_dq_b ^ 2))` | 0,000° | abgeleitet: Drehwinkel rechter Umlenkhebel (Stellung) |
| `va_gr_x` | `va_lk_x_rechts + va_ulh_r_gx * cos(va_lk_phi_r) - va_ulh_r_gy * sin(va_lk_phi_r)` | 111,308 mm | abgeleitet: Spurstangenkugel rechts innen (Stellung), laengs |
| `va_gr_y` | `va_lk_r_y + va_ulh_r_gx * sin(va_lk_phi_r) + va_ulh_r_gy * cos(va_lk_phi_r)` | -45,572 mm | abgeleitet: Spurstangenkugel rechts innen (Stellung), quer |
| `va_grm_x` | `va_gr_x` | 111,308 mm | abgeleitet: Spurstangenkugel rechts gespiegelt, laengs |
| `va_grm_y` | `-va_gr_y` | 45,572 mm | abgeleitet: Spurstangenkugel rechts gespiegelt, quer (Y positiv) |
| `va_rw_x` | `va_grm_x - va_t_x` | -21,716 mm | abgeleitet: Spurstangenkugel rechts (gespiegelt) relativ zu K0, laengs |
| `va_rw_y` | `va_grm_y - va_t_y` | -42,931 mm | abgeleitet: dito quer |
| `va_rw_z` | `va_ulh_g_z - va_t_z` | 15,028 mm | abgeleitet: dito Hoehe |
| `va_rq1_y` | `va_rw_y * cos(va_rho) + va_rw_z * sin(va_rho)` | -42,931 mm | abgeleitet: Rueckdrehung um X |
| `va_rq1_z` | `-va_rw_y * sin(va_rho) + va_rw_z * cos(va_rho)` | 15,028 mm | abgeleitet: Rueckdrehung um X |
| `va_rq_x` | `va_rw_x * cos(va_nachlauf) + va_rq1_z * sin(va_nachlauf)` | -20,615 mm | abgeleitet: Spurstangenkugel rechts (gespiegelt) im Achsschenkelsystem, laengs |
| `va_rq_y` | `va_rq1_y` | -42,931 mm | abgeleitet: dito quer |
| `va_rq_z` | `-va_rw_x * sin(va_nachlauf) + va_rq1_z * cos(va_nachlauf)` | 16,506 mm | abgeleitet: dito Hoehe |
| `va_rl_m` | `( va_sph_rx ^ 2 + va_sph_ry ^ 2 + va_sph_z ^ 2 + va_rq_x ^ 2 + va_rq_y ^ 2 + va_rq_z ^ 2 - va_spst_rl ^ 2 ) / 2 - va_rq_z * va_sph_z` | 4,5 mm^2 | abgeleitet: Gelenkgleichung Spurstange rechts (gespiegelt) |
| `va_rl_a` | `va_rq_x * va_sph_rx + va_rq_y * va_sph_ry` | 4,5 mm^2 | abgeleitet: Gelenkgleichung Spurstange, a |
| `va_rl_b` | `va_rq_y * va_sph_rx - va_rq_x * va_sph_ry` | 8,368 mm^2 | abgeleitet: Gelenkgleichung Spurstange, b |
| `va_delta_r` | `2 * atan(va_rl_b / ( sqrt(va_rl_a ^ 2 + va_rl_b ^ 2) + va_rl_a )) - acos(va_rl_m / sqrt(va_rl_a ^ 2 + va_rl_b ^ 2))` | 0,000° | abgeleitet: Drehung des Achsschenkels rechts (gespiegelt) um die Lenkachse (Stellung) |
| `va_lenk_l` | `va_delta_l` | 0,000° | Pruefmass: Lenkwinkel links um die Lenkachse (+ = Linkskurve) |
| `va_lenk_r` | `-va_delta_r` | 0,000° | Pruefmass: Lenkwinkel rechts um die Lenkachse (+ = Linkskurve) |
| `va_u_x` | `va_lk_x_rechts + va_ulh_r_ux * cos(va_lk_phi_r) - va_ulh_r_uy * sin(va_lk_phi_r)` | 71,099 mm | abgeleitet: Kugel Servo-Anlenkung am rechten Umlenkhebel (Stellung), laengs |
| `va_u_y` | `va_lk_r_y + va_ulh_r_ux * sin(va_lk_phi_r) + va_ulh_r_uy * cos(va_lk_phi_r)` | -63,500 mm | abgeleitet: dito quer |
| `va_sq_x` | `va_u_x - va_servo_ab_x` | 22,299 mm | abgeleitet: Kugel Servo-Anlenkung relativ zur Servoachse, laengs |
| `va_sq_y` | `va_u_y - va_servo_ab_y` | -45,650 mm | abgeleitet: dito quer |
| `va_sq_m` | `( va_sv_vx ^ 2 + va_sv_vy ^ 2 + va_sq_x ^ 2 + va_sq_y ^ 2 - va_sa_l ^ 2 ) / 2` | 0,8783 mm^2 | abgeleitet: Gelenkgleichung Servo-Anlenkung |
| `va_sq_a` | `va_sq_x * va_sv_vx + va_sq_y * va_sv_vy` | 0,8783 mm^2 | abgeleitet: Gelenkgleichung Servo-Anlenkung, a |
| `va_sq_b` | `va_sq_y * va_sv_vx - va_sq_x * va_sv_vy` | 12,67 mm^2 | abgeleitet: Gelenkgleichung Servo-Anlenkung, b |
| `va_servo_phi` | `2 * atan(va_sq_b / ( sqrt(va_sq_a ^ 2 + va_sq_b ^ 2) + va_sq_a )) - acos(va_sq_m / sqrt(va_sq_a ^ 2 + va_sq_b ^ 2))` | 0,000° | Pruefmass: Drehwinkel des Servoabtriebs (Stellung), muss innerhalb +-40 Grad bleiben (MECH-VAC-007) |
| `va_db_rand` | `5 mm` | 5,000 mm | Daempferbruecke: Rand unter den unteren Schrauben (Unterkante 2 mm ueber der Grundplatte) |
| `va_db_auge_d` | `14 mm` | 14,000 mm | Daempferbruecke: Rundung um Kugelkopf und Daempferbolzen |
| `va_db_r` | `2 mm` | 2,000 mm | Daempferbruecke: Radius aller Kanten parallel zu X (fraesgerecht, Innenradien >= 1,5 mm) |
| `va_ulh_u_z` | `va_ulh_g_z` | 56,180 mm | abgeleitet: Kugel der Servo-Anlenkung am rechten Umlenkhebel (hängend unter der Hebelplatte wie die Spurstangenkugeln, = va_ulh_g_z; Fassung 2 ohne Erhöhung) |
| `va_e_y` | `va_t_y + va_e_hy * cos(va_kappa) - va_e_hz * sin(va_kappa)` | 81,601 mm | abgeleitet: Kugel C-Hub (Sturzstange) quer (Stellung) |
| `va_e_z` | `va_t_z + va_e_hy * sin(va_kappa) + va_e_hz * cos(va_kappa)` | 72,120 mm | abgeleitet: Kugel C-Hub Hoehe (Stellung) |
| `va_sl_dx` | `va_sph_x * cos(va_delta_l) - va_sph_y * sin(va_delta_l)` | -21,093 mm | abgeleitet: Spurhebelkugel nach Lenkdrehung, laengs (Achsschenkelsystem) |
| `va_sl_dy` | `va_sph_x * sin(va_delta_l) + va_sph_y * cos(va_delta_l)` | -4,705 mm | abgeleitet: dito quer |
| `va_sl_hz` | `va_sl_dx * sin(va_nachlauf) + va_sph_z * cos(va_nachlauf)` | 4,303 mm | abgeleitet: dito nach Nachlauf, Hoehe |
| `va_sl_x` | `va_t_x + va_sl_dx * cos(va_nachlauf) - va_sph_z * sin(va_nachlauf)` | 111,579 mm | abgeleitet: Spurhebelkugel l (Stellung), laengs |
| `va_sl_y` | `( va_t_y + va_sl_dy * cos(va_rho) - va_sl_hz * sin(va_rho) )` | 83,798 mm | abgeleitet: Spurhebelkugel l (Stellung), quer |
| `va_sl_z` | `va_t_z + va_sl_dy * sin(va_rho) + va_sl_hz * cos(va_rho)` | 45,454 mm | abgeleitet: Spurhebelkugel l (Stellung), Hoehe |
| `va_kl_ax` | `-va_u_kreuz * cos(va_eps) * sin(va_delta_l)` | 0,000 mm | abgeleitet: Kreuzstift im Becher nach Lenkdrehung, laengs (Achsschenkelsystem) |
| `va_kl_ay` | `va_u_kreuz * cos(va_eps) * cos(va_delta_l)` | -3,041 mm | abgeleitet: dito quer |
| `va_kl_hz` | `va_kl_ax * sin(va_nachlauf) + va_u_kreuz * sin(va_eps) * cos(va_nachlauf)` | -0,053 mm | abgeleitet: dito nach Nachlauf, Hoehe |
| `va_kl_x` | `va_t_x + va_kl_ax * cos(va_nachlauf) - va_u_kreuz * sin(va_eps) * sin(va_nachlauf)` | 133,028 mm | abgeleitet: Kreuzstift l (Stellung), laengs |
| `va_kl_y` | `( va_t_y + va_kl_ay * cos(va_rho) - va_kl_hz * sin(va_rho) )` | 85,462 mm | abgeleitet: Kreuzstift l (Stellung), quer |
| `va_kl_z` | `va_t_z + va_kl_ay * sin(va_rho) + va_kl_hz * cos(va_rho)` | 41,099 mm | abgeleitet: Kreuzstift l (Stellung), Hoehe |
| `va_sr_dx` | `va_sph_rx * cos(va_delta_r) - va_sph_ry * sin(va_delta_r)` | -19,930 mm | abgeleitet: Spurhebelkugel nach Lenkdrehung, laengs (Achsschenkelsystem) |
| `va_sr_dy` | `va_sph_rx * sin(va_delta_r) + va_sph_ry * cos(va_delta_r)` | -0,911 mm | abgeleitet: dito quer |
| `va_sr_hz` | `va_sr_dx * sin(va_nachlauf) + va_sph_z * cos(va_nachlauf)` | 4,384 mm | abgeleitet: dito nach Nachlauf, Hoehe |
| `va_sr_x` | `va_t_x + va_sr_dx * cos(va_nachlauf) - va_sph_z * sin(va_nachlauf)` | 112,739 mm | abgeleitet: Spurhebelkugel r (Stellung), laengs |
| `va_sr_y` | `-( va_t_y + va_sr_dy * cos(va_rho) - va_sr_hz * sin(va_rho) )` | -87,592 mm | abgeleitet: Spurhebelkugel r (Stellung), quer |
| `va_sr_z` | `va_t_z + va_sr_dy * sin(va_rho) + va_sr_hz * cos(va_rho)` | 45,535 mm | abgeleitet: Spurhebelkugel r (Stellung), Hoehe |
| `va_kr_ax` | `-va_u_kreuz * cos(va_eps) * sin(va_delta_r)` | 0,000 mm | abgeleitet: Kreuzstift im Becher nach Lenkdrehung, laengs (Achsschenkelsystem) |
| `va_kr_ay` | `va_u_kreuz * cos(va_eps) * cos(va_delta_r)` | -3,041 mm | abgeleitet: dito quer |
| `va_kr_hz` | `va_kr_ax * sin(va_nachlauf) + va_u_kreuz * sin(va_eps) * cos(va_nachlauf)` | -0,053 mm | abgeleitet: dito nach Nachlauf, Hoehe |
| `va_kr_x` | `va_t_x + va_kr_ax * cos(va_nachlauf) - va_u_kreuz * sin(va_eps) * sin(va_nachlauf)` | 133,028 mm | abgeleitet: Kreuzstift r (Stellung), laengs |
| `va_kr_y` | `-( va_t_y + va_kr_ay * cos(va_rho) - va_kr_hz * sin(va_rho) )` | -85,462 mm | abgeleitet: Kreuzstift r (Stellung), quer |
| `va_kr_z` | `va_t_z + va_kr_ay * sin(va_rho) + va_kr_hz * cos(va_rho)` | 41,099 mm | abgeleitet: Kreuzstift r (Stellung), Hoehe |
| `va_dr_x` | `va_lk_x_rechts + va_ulh_r_dx * cos(va_lk_phi_r) - va_ulh_r_dy * sin(va_lk_phi_r)` | 71,983 mm | abgeleitet: Lenkgestaenge-Kugel rechts (Stellung), laengs |
| `va_dr_y` | `va_lk_r_y + va_ulh_r_dx * sin(va_lk_phi_r) + va_ulh_r_dy * cos(va_lk_phi_r)` | -56,565 mm | abgeleitet: dito quer |
| `va_v_x` | `va_servo_ab_x + va_sv_vx * cos(va_servo_phi) - va_sv_vy * sin(va_servo_phi)` | 27,149 mm | abgeleitet: Kugel Servo-Saver (Stellung), laengs |
| `va_v_y` | `va_servo_ab_y + va_sv_vx * sin(va_servo_phi) + va_sv_vy * cos(va_servo_phi)` | -30,350 mm | abgeleitet: dito quer |
| `va_pruef_spst_l` | `sqrt(( va_sl_x - va_gl_x ) ^ 2 + ( va_sl_y - va_gl_y ) ^ 2 + ( va_sl_z - va_ulh_g_z ) ^ 2) - va_spst_l` | 0,000 mm | Pruefmass: Spurstange links in der Stellung minus Sollaenge, muss 0 sein (Gelenkgleichung richtig geloest) |
| `va_pruef_spst_r` | `sqrt(( va_sr_x - va_gr_x ) ^ 2 + ( va_sr_y - va_gr_y ) ^ 2 + ( va_sr_z - va_ulh_g_z ) ^ 2) - va_spst_rl` | 0,000 mm | Pruefmass: Spurstange rechts in der Stellung minus Sollaenge, muss 0 sein |
| `va_pruef_lg` | `sqrt(( va_dl_x - va_dr_x ) ^ 2 + ( va_dl_y - va_dr_y ) ^ 2) - va_lg_l` | 0,000 mm | Pruefmass: Lenkgestaenge in der Stellung minus Sollaenge, muss 0 sein |
| `va_pruef_sa` | `sqrt(( va_v_x - va_u_x ) ^ 2 + ( va_v_y - va_u_y ) ^ 2) - va_sa_l` | 0,000 mm | Pruefmass: Servo-Anlenkung in der Stellung minus Sollaenge (Grundriss), muss 0 sein |
| `va_pruef_sl` | `sqrt(( va_e0_x - va_sl_c_x ) ^ 2 + ( va_e_y - va_sl_c_y ) ^ 2 + ( va_e_z - va_sl_c_z ) ^ 2) - va_sl_l0 - va_sl_dl` | 0,000 mm | Pruefmass: Sturzstange in der Stellung minus Sollaenge, muss 0 sein |
| `va_d_stiel_d` | `6 mm` | 6,000 mm | CVA-Daempfer vorne: Stiel/Kolbenstangenende und Kappe zwischen Auge und Koerper, vorlaeufig |
| `va_ulh_lager_d` | `8 mm` | 8,000 mm | Lager 5x8x2,5 (Pos. 15): Aussendurchmesser, belegt (XRAY 940508) |
| `va_ulh_lager_b` | `2.5 mm` | 2,500 mm | Lager 5x8x2,5: Breite, belegt |
| `va_ulh_lager_wand` | `2 mm` | 2,000 mm | Umlenkhebel: Wand um die Lagersitze (>= 2 mm, MECH-VAC-016) |
| `va_ulh_nabe_h` | `8 mm` | 8,000 mm | Umlenkhebel: Nabenhoehe (2 Lager 2,5 mm + Steg 3 mm) |
| `va_ulh_nabe_d` | `va_ulh_lager_d + va_lager_spiel + 2 * va_ulh_lager_wand` | 12,100 mm | abgeleitet: Aussendurchmesser Nabe Umlenkhebel |
| `va_ulh_steg_bohr` | `6 mm` | 6,000 mm | Umlenkhebel: Bohrung im Steg zwischen den Lagern (Huelse 5 mm), Anschlag der Aussenringe |
| `va_ulh_spalt` | `0.5 mm` | 0,500 mm | Umlenkhebel: Lager steht 0,5 mm ueber die Nabe vor |
| `va_ulh_bund_h` | `0.5 mm` | 0,500 mm | Lagerbock: Bund unter dem Innenring (Aussenring laeuft frei) |
| `va_ulh_bund_d` | `6.4 mm` | 6,400 mm | Lagerbock: Bund-Durchmesser (Innenring 5x8, am Lager pruefen) |
| `va_ulh_arm_b` | `8 mm` | 8,000 mm | Umlenkhebel: Breite der Hebelarme |
| `va_ulh_auge_d` | `8 mm` | 8,000 mm | Umlenkhebel: Durchmesser um die Gewindeeinsaetze der Kugelkoepfe |
| `va_ulh_u_h` | `0 mm` | 0,000 mm | abgeleitet: Erhöhung für den Kugelkopf der Servo-Anlenkung am rechten Umlenkhebel; Fassung 2: keine (0), Kugel hängend; die Anlenkung steigt zur Saver-Kugel (va_sv_v_z), ist ca. 17,5° geneigt und läuft unter dem Lenkgestänge durch |
| `va_ulh_nabe_z0` | `va_ulh_g_z + va_kugel_h + va_ulh_platte / 2 - va_ulh_nabe_h / 2` | 59,680 mm | abgeleitet: Unterkante Nabe Umlenkhebel |
| `va_lb_oben_z` | `va_ulh_nabe_z0 - va_ulh_spalt - va_ulh_bund_h` | 58,680 mm | abgeleitet: Oberkante Lagerbock (Auflage Bund) |
| `va_ulh_huelse_l` | `va_ulh_nabe_h + 2 * va_ulh_spalt` | 9,000 mm | abgeleitet: Laenge der Lagerhuelse (Messingrohr 5 x 0,9) |
| `va_servo_loch_dx` | `49.5 mm` | 49,500 mm | Servo: Lochabstand der Laschen laengs, vorlaeufig (Standardservo), am Teil messen (MECH-VAC-011) |
| `va_servo_loch_dy` | `10 mm` | 10,000 mm | Servo: Lochabstand der Laschen quer, vorlaeufig, am Teil messen |
| `va_servo_lasche_l` | `7.1 mm` | 7,100 mm | Servo: Ueberstand der Laschen ueber das Gehaeuse, vorlaeufig, am Teil messen |
| `va_servo_lasche_z` | `26 mm` | 26,000 mm | Servo: Unterseite der Laschen ueber dem Gehaeuseboden, vorlaeufig, am Teil messen |
| `va_servo_lasche_t` | `2.5 mm` | 2,500 mm | Servo: Dicke der Laschen, vorlaeufig |
| `va_servo_abtrieb_h` | `4 mm` | 4,000 mm | Servo: Hoehe der Abtriebswelle ueber dem Gehaeuse, vorlaeufig, am Teil messen (MECH-VAC-001) |
| `va_servo_abtrieb_d` | `6 mm` | 6,000 mm | Servo: Abtrieb 25Z, Durchmesser 6,0 mm (Lindinger) |
| `va_servo_z0` | `platte_oben_Ref` | 29,000 mm | abgeleitet: Servo steht auf der Grundplatte (Skelett) |
| `va_servo_oben` | `va_servo_z0 + servo_h_Ref` | 66,200 mm | abgeleitet: Oberkante Servogehaeuse |
| `va_servo_x_h` | `servo_x_Ref - servo_l_Ref / 2` | 38,600 mm | abgeleitet: Servo hinten (Gehaeuse) |
| `va_servo_x_v` | `servo_x_Ref + servo_l_Ref / 2` | 78,900 mm | abgeleitet: Servo vorne (Gehäuse; Fassung 2: Kabelseite, Abtrieb hinten) |
| `va_sh_luft` | `1 mm` | 1,000 mm | Servohalter: Luft zu Servogehaeuse und UBEC-Huelle |
| `va_sh_wand` | `3.5 mm` | 3,500 mm | Servohalter: Dicke der Seitenwand zwischen Servo und UBEC |
| `va_sh_lz` | `va_servo_z0 + va_servo_lasche_z` | 55,000 mm | abgeleitet: Auflage der Servolaschen (Oberkante Servohalter) |
| `va_sh_fuss_d` | `va_einsatz_d + 2 * va_wand_min` | 6,400 mm | abgeleitet: Fuss um die Einsaetze der Grundplatte rechts (Mindestwand, UBEC-Huelle) |
| `va_saver_moment` | `0.4` | 0,4 | Servo-Saver: Ausloesemoment Soll in Nm (MECH-VAC-010: > 1,5 x Lenkmoment, <= 0,82 Nm), Rechnung docs/vorderachse.md |
| `va_sv_mu` | `0.15` | 0,15 | Servo-Saver: Reibwert Rastnocken (Kunststoff, gefettet), Annahme |
| `va_sv_rippe_w` | `45 deg` | 45,000° | Servo-Saver: Flankenwinkel der Rastnocken |
| `va_sv_rippe_h` | `1 mm` | 1,000 mm | Servo-Saver: Hoehe der Rastnocken (Hub der Feder beim Ausloesen) |
| `va_sv_rippe_r0` | `5.1 mm` | 5,100 mm | Servo-Saver: Rastnocken innen (Radius); nach Review 1: 5,1 mm, damit im Arm zwischen Zapfenbohrung (r 3,6) und Kerbe (ab r 4,9) mindestens 1,2 mm Wand bleiben (MECH-VAC-016) |
| `va_sv_rippe_r1` | `8.9 mm` | 8,900 mm | Servo-Saver: Rastnocken aussen (Radius); nach Review 1: 8,9 mm, Nocken enden an der Armscheibe r 9, die Kerbe (bis r 9,1) läuft am Rand der Armscheibe offen aus |
| `va_sv_rm` | `( va_sv_rippe_r0 + va_sv_rippe_r1 ) / 2` | 7,000 mm | abgeleitet: mittlerer Radius der Rastnocken |
| `va_sv_federkraft` | `va_saver_moment * 1000 / ( va_sv_rm / 1 mm * tan(va_sv_rippe_w + atan(va_sv_mu)) )` | 42,2 | abgeleitet: Federvorspannkraft in N fuer va_saver_moment |
| `va_sv_feder_da` | `10 mm` | 10,000 mm | Feder Servo-Saver: Druckfeder Aussendurchmesser (Stueckliste) |
| `va_sv_feder_d` | `1.2 mm` | 1,200 mm | Feder Servo-Saver: Drahtdurchmesser |
| `va_sv_feder_l0` | `20 mm` | 20,000 mm | Feder Servo-Saver: ungespannte Laenge |
| `va_sv_feder_n` | `5.5` | 5,5 | Feder Servo-Saver: federnde Windungen |
| `va_sv_feder_r` | `81500 * ( va_sv_feder_d / 1 mm ) ^ 4 / ( 8 * ( ( va_sv_feder_da - va_sv_feder_d ) / 1 mm ) ^ 3 * va_sv_feder_n )` | 5,636 | abgeleitet: Federrate in N/mm (G = 81500 N/mm2, DIN EN 13906-1) |
| `va_sv_feder_lc` | `( va_sv_feder_n + 2 ) * va_sv_feder_d` | 9,000 mm | abgeleitet: Blocklaenge der Feder |
| `va_sv_feder_l` | `va_sv_feder_l0 - va_sv_federkraft / va_sv_feder_r * 1 mm` | 12,506 mm | abgeleitet: Federlaenge bei Vorspannung (Einbaulaenge) |
| `va_sv_feder_reserve` | `va_sv_feder_l - va_sv_rippe_h - va_sv_feder_lc` | 2,506 mm | Pruefmass: Abstand zur Blocklaenge beim Ausloesen, muss > 0 sein |
| `va_horn_spalt` | `0.5 mm` | 0,500 mm | Servohorn (Alu 25Z, Zukauf): Abstand zum Servogehaeuse |
| `va_horn_h` | `5 mm` | 5,000 mm | Servohorn: Nabenhoehe, vorlaeufig, am Teil messen |
| `va_horn_hub_d` | `10 mm` | 10,000 mm | Servohorn: Nabendurchmesser, vorlaeufig |
| `va_horn_arm_l` | `24 mm` | 24,000 mm | Servohorn doppelt: Laenge ueber beide Arme, vorlaeufig; laengere Hornarme auf 24 mm kuerzen (Abstand zur Kardanwellen-Huelle 4WD) |
| `va_horn_arm_b` | `7 mm` | 7,000 mm | Servohorn: Armbreite, vorlaeufig |
| `va_horn_arm_t` | `2.5 mm` | 2,500 mm | Servohorn: Armdicke, vorlaeufig |
| `va_horn_loch_r` | `8.1 mm` | 8,100 mm | Servohorn: Radius der Befestigungslöcher für die Saver-Nabe; nach Review 1: 8,1 mm (Wand 1,3 mm zur Aussparung der Hornnabe), vorläufig: am Horn messen, ggf. auf 8,1 nachbohren bzw. Parameter anpassen |
| `va_sv_z0` | `va_servo_oben + va_horn_spalt + va_horn_arm_t` | 69,200 mm | abgeleitet: Unterkante Saver-Nabe (auf den Hornarmen) |
| `va_sv_arm_z0` | `va_sv_v_z + va_kugel_h` | 78,000 mm | abgeleitet: Unterkante Saver-Arm (Kugelkopf haengend) |
| `va_sv_arm_h` | `4 mm` | 4,000 mm | Servo-Saver: Dicke des Arms (Oberkante in Ruhe 2,2 mm, ausgerastet 1,2 mm unter dem Oberdeck; nach Review 2) |
| `va_sv_nabe_d` | `18 mm` | 18,000 mm | Servo-Saver: Durchmesser Nabe und Armscheibe (Abstand zum Lenkgestaenge) |
| `va_sv_post_d` | `7 mm` | 7,000 mm | Servo-Saver: Zapfen der Nabe (Fuehrung Arm und Feder, Einsatz M3) |
| `va_sv_post_l` | `5 mm` | 5,000 mm | Servo-Saver: Zapfen ueber dem Arm (Federfuehrung) |
| `va_sv_arm_b` | `8 mm` | 8,000 mm | Servo-Saver: Breite des Hebels zur Kugel |
| `va_sv_drehung` | `atan(va_sv_vy / va_sv_vx) + 180 deg` | 210,000° | abgeleitet: Richtung der Saver-Kugel gegen +X (Hebel nach hinten) |
| `va_lk_phi_l30` | `-28.3613 deg` | -28,361° | Pruefstellung Lenkung voll links: va_lk_phi, bei der das linke (innere) Rad 30 Grad einschlaegt (Pruefskript); entspricht dem Servo-Endpunkt |
| `va_lk_phi_r30` | `29.0988 deg` | 29,099° | Pruefstellung Lenkung voll rechts: rechtes (inneres) Rad 30 Grad (Pruefskript) |
| `va_ch_kipp` | `0.6 mm` | 0,600 mm | C-Hub: Arme und Steg 0,6 mm kuerzer als die Ohren (die Ohren sind um den Nachlauf gekippt, Luft zu den Achsschenkel-Augen) |
| `va_ql_dl_z` | `7 mm` | 7,000 mm | Daempfer unten: Versatz ueber der Querlenkerebene (Freigang Lasche/Daempferauge zur Grundplatte ausgefedert) |
| `va_sh_vorne_y0` | `-31 mm` | -31,000 mm | Servohalter: vordere Laschenauflage beginnt quer erst hier (Freigang Spurstange rechts bei vollem Einschlag) |
| `va_sh_wand_x1` | `va_servo_x_v + 2 mm` | 80,900 mm | Servohalter: Ende der Seitenwand vorne (Freigang Spurstange rechts) |
| `va_d_distanz` | `6 mm` | 6,000 mm | Daempfer oben: Distanzhuelse M3 x 6 zwischen Bruecke und Auge (Daempferkoerper frei vor der Bruecke) |
| `va_n3_d` | `antriebswelle_d_Ref` | 9,000 mm | Hüllkörper Antriebswelle N3 (4WD): Durchmesser = antriebswelle_d Skelett v21 (Knochen Ø 9 gemessen, § 5) |
| `va_sv_v_z` | `va_od_z - 1.2 mm - va_sv_rippe_h - va_sv_arm_h - va_kugel_h` | 73,500 mm | abgeleitet: Kugel der Servo-Anlenkung am Servo-Saver (hängend); Saver-Arm bleibt auch ausgerastet (Hub va_sv_rippe_h) 1,2 mm unter dem Oberdeck (Oberkante in Ruhe Z 82,0, ausgerastet 83,0; nach Review 2) |
| `va_ch_knoten_y1` | `-1.5 mm` | -1,500 mm | C-Hub: Knoten oben zwischen Kingpin-Ohr und Kugelauge, Aussenkante quer (Reifenfreigang bei vollem Einschlag) |
| `va_gp_rand` | `5 mm` | 5,000 mm | Schnittstelle Grundplatte v14 (Wert übernommen, Grundplatte hat keine Favoriten-Parameter; ändert sich die Grundplatte, von Hand nachziehen): Mindestabstand Lochmitte Servohalter rechts zum UBEC (= gp_rand, Fassung 3) |
| `va_sv_r` | `25 mm` | 25,000 mm | Servo-Saver: Hebellänge Abtriebsachse bis Kugel der Servo-Anlenkung (Fassung 2: 25 mm, Kugel bleibt >= 5 mm vor der Mittelstütze X 15) |
| `va_sv_w` | `210 deg` | 210,000° | Servo-Saver: Richtung der Kugel gegen +X in Geradeausstellung (Fassung 2: nach hinten, leicht rechts; Parallelogramm mit dem rechten Umlenkhebel, Abstand der Servo-Anlenkung zum Lenkgestänge und Rad im vollen Einschlag), aus Kinematikrechnung |
| `va_as_auge_h_unten` | `4 mm` | 4,000 mm | Achsschenkel: unteres Kingpin-Auge, Höhe 4 mm mit kurzem Gewindeeinsatz (Bodenfreiheit MECH-VAC-021, Nutzerentscheidung 2026-12-28) |
| `va_ch_ohr_h_unten` | `3.5 mm` | 3,500 mm | C-Hub: unteres Kingpin-Ohr 3,5 mm dick (Bodenfreiheit MECH-VAC-021, Nutzerentscheidung 2026-12-28) |
| `va_einsatz_t_kurz` | `4 mm` | 4,000 mm | Gewindeeinsatz M3 kurz 4 mm (unteres Kingpin-Auge, MECH-VAC-021): Bohrtiefe = Einsatzlänge, vorläufig, bei Lieferung messen |
| `va_fs_y_oben` | `min(va_fs_y; getriebe_b_Ref / 2)` | 18,600 mm | Frontschott: halbe Breite über den Bodenschienen (Pfosten, Oberdeck-Auflage, Längsschienen, Vorderwand), höchstens die Getriebe-Hülle Y +-18,6 (Skelett v21, MECH-VAC-002); nur die Bodenschienen um die Löcher Y +-18 sind breiter (va_fs_y) |
| `va_as_arm_b_unten` | `12 mm` | 12,000 mm | Achsschenkel: Breite des unteren Arms zwischen Kingpin-Auge und Lagernabe; Fassung 2: 12 mm (Auge nur 4 mm hoch; Biegung durch die waagerechte Kingpin-Kraft bleibt sicherer als am Querlenker, MECH-VAC-017) |
| `va_sv_nabe_d_unten` | `2 * ( va_horn_loch_r + va_kopf_d / 2 + va_wand_min )` | 24,600 mm | abgeleitet: Durchmesser der Saver-Nabe unter dem Arm (Z va_sv_z0 bis va_sv_arm_z0): Senkung der Hornschrauben plus Mindestwand (nach Review 1, MECH-VAC-016); die Armscheibe bleibt va_sv_nabe_d |
| `va_fs_schiene_y` | `max(va_fs_y; va_gp_getriebe_y + va_einsatz_d / 2 + va_wand_min)` | 21,200 mm | Frontschott: halbe Breite (Außenkante) der Bodenschienen; mindestens Einsatz an Y +-18 plus Mindestwand 1,2 mm = 21,2 mm (Nutzerentscheidung 2026-12-29 nach Review 1, MECH-VAC-002/-016; ragt ca. 2,6 mm aus der Getriebe-Hülle, gewollt); die Dämpferbrücke bleibt bei va_fs_y |
| `va_sh_x0` | `min(va_sh_x_hinten - va_einsatz_d / 2 - va_wand_min; servo_x_Ref - va_servo_loch_dx / 2 - va_einsatz_d / 2 - va_wand_min)` | 30,800 mm | Servohalter: hinteres Ende (Pfosten und Seitenwand); Mindestwand 1,2 mm um die Einsaetze der Grundplatte und der hinteren Servolasche (nach Review 1, MECH-VAC-016) |
| `va_sh_vorne_x1` | `max(va_servo_x_v + va_servo_lasche_l; servo_x_Ref + va_servo_loch_dx / 2 + va_einsatz_d / 2 + va_wand_min)` | 86,700 mm | Servohalter: vorderes Ende der Laschenauflage; mindestens Laschenende, Mindestwand 1,2 mm um die Einsaetze der vorderen Servolasche (nach Review 1, MECH-VAC-016; Ueberschneidung mit der Getriebe-Huelle gewollt) |
| `va_horn_schraube_l` | `8 mm` | 8,000 mm | Servo-Saver: Länge der Hornschrauben M3 (Zylinderkopf, Pos. 17), nach Review 3: M3 x 8, endet bündig mit der Unterseite des Hornarms |
| `va_sv_senk_z` | `va_sv_z0 - va_horn_arm_t + va_horn_schraube_l` | 74,700 mm | abgeleitet: Boden der Senkungen der Hornschrauben in der Saver-Nabe (Kopfauflage); nach Review 3: so tief, dass M3 x 8 die volle Dicke des Hornarms greift und bündig mit dem Horn endet (Z 74,7, vorher va_sv_arm_z0 - 3 mm = 75,0) |
