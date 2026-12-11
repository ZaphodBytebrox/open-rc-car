# Hinterachse

- **Anforderungen:** `docs/anforderungen/hinterachse.md` (Kürzel HAC, Fassung 2)
- **Fusion:** Projekt „open-rc-car“, Design „open-rc-car-hinterachse“, **Version 16** (Fassung 2 mit den Messwerten des Bausatzes, nach Review 1 der Fassung 2), abgeleitet von „open-rc-car-skelett“ **v21** (maßgleich mit v19; v20 = Radstand-Test 280 mm) und „open-rc-car-grundplatte“ **v12**. Version 15 war der Stand vor dem Review. Fassung 1 (vorläufige Maße) sind die Versionen 5 bis 14; ihre Dokumentation steht in der Git-Historie (PR #9, Nachträge aus „Mittelantrieb“ in PR #10).
- **Exporte (alle aus dem Stand von Version 16, unmittelbar vor dem Speichern exportiert):** `cad/fusion/hinterachse.f3d`, `cad/step/hinterachse.step` (11 Druckteil-Komponenten, 12 Körper), 12 STL in `print/stl/` (bytegleich mit Version 14 die vier Querlenkerböcke)
- **Stand:** 2026-12-12 (Version 16)

> **Review 1 der Fassung 2 (2026-12-12), eingearbeitet in Version 16:** Lippe am Lagerbock fehlte in Version 15 im Modell (nur als Prüfmaß gerechnet) und ist jetzt modelliert; Einsatzbohrung für die Lagerbock-Schrauben 7,5 statt 6 mm tief (M3 × 35 stieß auf); Schraubenachse auf Z 32,2 gehoben (vorher 0,9 mm Wand unter dem Einsatz); STEP mit allen 12 Körpern; Radstand-Test wiederholt; Knochen-Einstecktiefe genau gerechnet; Festlager einseitig (Nutzerentscheidung 2026-12-12).

> **Fassung 2 (2026-12-11/12):** Die vorläufigen Maße sind durch die Messwerte des Bausatzes ersetzt ([`messwerte-bausatz.md`](messwerte-bausatz.md), Skelett v19). Geändert: Getriebegehäuse (Diff Ø 26,6 × 30,2, Tellerrad rechts, Kegelritzel Ø 16,8, E2-Lager 22,7 mm auseinander, neuer Ritzelhals, breitere Füße), Lagerbock (23 mm vor dem Gehäuse, langer Fuß mit Längsschienen, Lippe vorne als Festlager nach vorne, Verrundung), Radachse und Rad (Becher 18, Felge innen 52, Lage der Radachse geschätzt), Federweg 41 mm, Dämpfer 95 / 68 mm (unteres Auge 42,72 mm auf dem Querlenker), äußere Querlenkerplatte 3,5 mm, Knochen-Prüfung mit den gemessenen Grenzen. Der Zahnradraum ist nicht mehr offen: **18,7 mm frei, GB3 + GB5 brauchen 18,7 mm.**

Die Hinterachse des 2WD-Prototyps besteht aus einem zweiteiligen Getriebe- und Differentialgehäuse für das TT-02B-Hinterachsdiff und die Kegelritzelwelle E2, einem abnehmbaren Lagerbock für das vordere E2-Lager, vier Querlenkerböcken auf der Grundplatte, zwei unteren Querlenkern, zwei Radträgern für die Radachsen N1 und einer Dämpferbrücke an der Rückseite des Gehäuses. Wie beim TT-02B führt oben eine einstellbare Sturzstange vom Radträger zur Brücke. Die CVA-Dämpfer sitzen **hinter** der Brücke und sind oben nach innen geneigt. Zwischen den beiden E2-Lagern sitzen wie im Bausatz der Mitnehmer GB3 und das Hauptzahnrad GB5.

![Hinterachse isometrisch](images/hinterachse-iso.png)

*Von vorne rechts oben. Gelb: Getriebegehäuse (zwei Hälften) mit dem Lagerbock E2 vorne (langer Fuß mit Längsschienen), weiß: Querlenkerböcke, rot: Querlenker und Dämpfer, grün: Radträger und Sturzstangen, grau: Dämpferbrücke, blau: Antriebswellen N3, Diff-Becher N2, Radachsen N1 und E2 (Hüllkörper), durchscheinend: Hauptzahnrad GB5 und der freie Raum zwischen den E2-Lagern, hellgrau: Räder. Dazu die Grundplatte (hinterer Teil) und das Oberdeck (schwarz).*

![Hinterachse von hinten](images/hinterachse-hinten.png)

*Von hinten in Konstruktionslage. Die Dämpferbrücke trägt hinten die Dämpfer und vorne (verdeckt) die Kugelköpfe der Sturzstangen.*

![Hinterachse von oben](images/hinterachse-oben.png)

*Von oben, vorne ist oben.*

## Ergebnis

| Teil | Komponente / Körper | Abmessung X × Y × Z (mm) | Lage X / Y / Z (mm) | Masse PETG 100 % | Datei |
|---|---|---|---|---|---|
| Getriebegehäuse links | `hinterachse-getriebegehaeuse` / `getriebegehaeuse-links` | 51,7 × 22,5 × 63,0 | −156,75…−105,1 / 0…22,5 / 29…92 | 29,8 g | `print/stl/hinterachse-getriebegehaeuse-links.stl` |
| Getriebegehäuse rechts | `hinterachse-getriebegehaeuse` / `getriebegehaeuse-rechts` | 51,7 × 22,5 × 63,0 | −156,75…−105,1 / −22,5…0 / 29…92 | 30,3 g | `print/stl/hinterachse-getriebegehaeuse-rechts.stl` |
| Lagerbock E2 | `hinterachse-getriebegehaeuse-lagerbock` / `lagerbock` | 28,4 × 36,6 × 35,2 | −109,25…−80,9 / ±18,3 / 29…64,15 | 8,1 g | `print/stl/hinterachse-getriebegehaeuse-lagerbock.stl` |
| Querlenkerbock (4 ×) | `hinterachse-querlenkerbock-links-hinten`, `-links-vorne`, `-rechts-hinten`, `-rechts-vorne` | 10 × 16 × 19 | X −156…−146 bzw. −120…−110 / ±27…±43 / 29…48 | je 3,3 g | `print/stl/hinterachse-querlenkerbock-*.stl` |
| Querlenker links/rechts | `hinterachse-querlenker-links`, `-rechts` | 42,3 × 64,2 × 22,6 | −162,75…−120,5 / ±31,5…±95,7 / 20,9…43,5 | je 8,5 g | `print/stl/hinterachse-querlenker-links.stl`, `-rechts.stl` |
| Radträger links/rechts | `hinterachse-radtraeger-links`, `-rechts` | 16,5 × 33,6 × 47,6 | −141,3…−124,9 / ±73,3…±106,9 / 21,0…68,5 | je 6,5 g | `print/stl/hinterachse-radtraeger-links.stl`, `-rechts.stl` |
| Dämpferbrücke | `hinterachse-daempferbruecke` | 6,0 × 117,4 × 86,3 | −162,75…−156,75 / ±58,7 / 31,0…117,3 | 33,3 g | `print/stl/hinterachse-daempferbruecke.stl` |
| **Summe Druckteile** | | | | **144,6 g** (≤ 150 g) | |

Masse = Volumen aus Fusion × 1,27 g/cm³ (PETG, 100 % Füllung, obere Grenze). In Prusament PC (1,20 g/cm³) sind es 136,6 g. Volumen gesamt 113,87 cm³ (Version 16). Gegenüber Fassung 1 (141,4 g) sind Brücke (+2,1 g, Dämpfer länger) und Lagerbock (+4,6 g, langer Fuß) schwerer, das Gehäuse (zusammen −2,3 g, schmaler) und die Querlenker (je −1,2 g, dünnere Platte) leichter.

Hüllkörper (kein Druckteil, nur für Kollisions- und Bewegungsprüfung): `hinterachse-diff` (Diff-Gehäuse Ø 26,6 × 18,4 mit Naben Ø 7,9 bis Y ±15,1 und den Lagern 8x12x3,5), `hinterachse-tellerrad` (GB4, Ring Ø 39,5 / 26,6 × 4, rechts), `hinterachse-kegelritzelwelle` (E2 Ø 5 vom Becher bis zum Wellenende mit Kegelritzel GB2 Ø 16,8 × 9,2 und den Lagern 5x11x4), `hinterachse-diffbecher` (N2 Ø 17 × 17,4), `hinterachse-antriebswelle-*` (N3), `hinterachse-radachse-*` (N1), `hinterachse-rad-*`, `hinterachse-sturzstange-*`, `hinterachse-daempfer-*`, `hinterachse-hauptzahnrad` (`drehraum` = freier Raum zwischen den E2-Lagern bis r 23,6, `hauptzahnrad` = GB5 mit Nabe, Kopfkreis Ø 43,2 × 9).

## Aufbau in Fusion

- **Ableitungen:**
  - Vom Skelett **v19**, nach dem Radstand-Test **v21** (maßgleich mit v19): alle Favoriten-Parameter, die 8 Bezugsebenen und alle 38 Hüllkörper außer `chassis-grundplatte`.
  - Von der Grundplatte **v12**: die Körper `chassis-grundplatte` (Druck und Alu), `chassis-oberdeck`, `chassis-mittelstuetze`, die vier Akkuanschläge und `chassis-fussflaechen`.
  - **Ableitung neu angelegt (Fassung 2):** Die alte Ableitung vom Skelett hatte die Verknüpfung zum Quelldokument verloren („Verknüpfung mit dem Quelldokument konnte nicht hergestellt werden“, `DeriveFeature.documentReference`: „reference not found“). Weder `Document.updateAllReferences()` noch „Alle aktuellen Versionen abrufen“ noch „Ableitungselement bearbeiten“ hoben sie von v14 auf v19. Deshalb ist sie gelöscht und durch eine neue Ableitung von v19 mit denselben 46 Elementen und den Favoriten ersetzt. Alle 210 Ausdrücke, die Skelett-Parameter nutzen, sind umgeschrieben; Zeitleiste dabei ohne Fehler.
  - **Namen der abgeleiteten Parameter:** Fusion hat bei der Neuanlage die Parameter, die es schon in v14 gab, `<name>_Ref1` genannt (Namenskonflikt beim Übergang) und erlaubt kein Umbenennen („parameter is read only“). Neue Skelett-Parameter aus v19 heißen `<name>_Ref`. In diesem Dokument stehen Skelett-Parameter ohne Zusatz. Die Ableitung heißt in der Zeitleiste „Abgeleitet von open-rc-car-skelett v19“, zeigt aber auf v21 (Radstand-Test: v20 und v21 über `Document.updateAllReferences()` übernommen, die neue Verknüpfung funktioniert).
  - **Grundplatten-Schnittstellenmaße als Kopie (Nutzerentscheidung 2026-11-01):** Die Grundplatte hat keine Favoriten-Parameter. Die Schnittstellenmaße sind hier als eigene Parameter `ha_ql_*`, `ha_gp_*`, `ha_od_*` angelegt; ändert sich die Grundplatte, wird die Hinterachse von Hand nachgezogen. Mit Grundplatte v12 (Überstand hinten) sind sie unverändert gültig (gemessen, siehe [Schnittstellen](#schnittstellen-zur-grundplatte-mech-hac-003-mech-hac-007)).
- **Komponenten:** je Teil eine Komponente nach der Dateikonvention, Druckausrichtung in der Beschreibung.
- **Aufbau der Körper:** aus voll bestimmten Skizzen im Komponentenursprung (Rechteck mittig zum Ursprung oder Kreis um den Ursprung), symmetrischer Extrusion und einer Verschiebung bzw. Drehung mit Ausdrücken. Durchbrüche, Lagersitze und Einsatzbohrungen sind Werkzeugkörper, die mit „Kombinieren“ abgezogen werden. Das Getriebegehäuse wird an der Ebene Y = 0 geteilt.
- **Prüfskripte (Version 16):** 175 Skizzen, alle voll bestimmt. Zeitleiste 641 Elemente, ohne Fehler und Warnungen. 265 Benutzerparameter, alle mit Präfix `ha_` und Kommentar. Feste Zahlen in Features nur bei Winkeln von 0° (Verjüngung) und der Tangentengewichtung; in einem Benutzerparameter (`ha_lb_fuss_z`) steht −0,1 mm als Sicherheitszuschlag (Kommentar).
- **Kinematik im Modell:** Die Aufhängung ist über `ha_ql_dphi` beweglich (Drehung des Querlenkers gegen die Konstruktionslage). Lage und Drehung von Radträger, Rad, Radachse, Antriebswelle, Sturzstange und Dämpfer berechnen Ausdrücke aus dem Viergelenk Querlenker/Sturzstange. Die Prüfstellungen `ha_dphi_aus` = −14,7495° und `ha_dphi_ein` = +26,8042° sind per Prüfskript so bestimmt, dass `ha_radhub` genau −`ausfederweg_h` (−13,667 mm) bzw. +`einfederweg_h` (+27,333 mm) ergibt.
- **Rechts = links gespiegelt:** gleiche Ausdrücke, umgekehrtes Vorzeichen in Y und bei den Drehungen um X und Z. Ausnahme: das Tellerrad sitzt nur rechts.

## Getriebe- und Differentialgehäuse (MECH-HAC-002, -004, -005)

![Linke Gehäusehälfte von der Teilungsebene](images/hinterachse-getriebe-schnitt.png)

*Linke Hälfte, Blick von der Teilungsebene Y = 0: Zahnraum um Tellerrad und Diff (Ø 42,5 mm), in der Mitte der Sitz des Diff-Lagers 8x12x3,5 mit der Durchführung des Diff-Abtriebs, rechts der Ritzelraum (Ø 19,8) im neuen Ritzelhals (Ø 24,8) und davor der hintere Lagersitz 5x11x4 der Kegelritzelwelle E2. In den Ecken die Bohrungen der Verschraubung der Hälften (unten in den breiteren Füßen). Rechts in Seitenansicht der Lagerbock mit langem Fuß; zwischen Gehäuse und Lagerbock läuft das Hauptzahnrad GB5.*

| Größe | Wert | Parameter |
|---|---|---|
| Diff-Achse | X −133,0 / Z **56,60** | `achse_x`, `antrieb_z` |
| Diff (gemessen) | Gehäuse GB1 Ø 26,6, Nabenende bis Nabenende 30,2, Naben Ø 7,9 × 5,9; Stirnseite bzw. Rückseite Tellerrad bei Y ±9,2 | `ha_diff_d`, `ha_diff_l`, `ha_diff_nabe_*`, `ha_diff_koerper_y` |
| Diff-Lager 8x12x3,5 | auf den Naben, Mitte Y ±12,45 (Y 10,7…14,2), Sitz Ø 12,1 × 3,5, außen **1,9 mm Lippe** mit Durchführung Ø 9 bis Y ±16,1 | `ha_diff_lager_y` = `ha_diff_koerper_y` + `ha_diff_spalt` + b/2, `ha_diff_lippe` (Prüfmaß) |
| Distanz Diff ↔ Lager | **1,5 mm je Seite** (Passscheiben 8 mm, Pos. 63) | `ha_diff_spalt` |
| Diff-Becher N2 (gemessen) | Rand Y ±34,0, Boden Y ±16,6, Kreuzstift Y ±27,44 | Skelett `n2_rand_y`, `n2_l`, `diff_abtrieb_y` |
| Gehäuse quer | Y ±16,1 = Boden N2 − 0,5 mm Luft; Füße Y ±22,5 | `ha_gh_y`, `ha_gh_fuss_y` |
| Tellerrad GB4 (gemessen) | Ø 39,5, **rechts**, Rückseite Y −9,2, Zähne zum Diff-Gehäuse | `ha_tellerrad_d`, `ha_tellerrad_y0` |
| Zahnraum | Ø 42,5 (Tellerrad + 2 × 1,5 mm), Y ±10,7 (Tellerrad-Rückseite + 1,5 mm) | `ha_zahnraum_d`, `ha_zahn_luft` |
| Kegelritzelwelle E2 (gemessen) | Y **0** / Z **56,60**; Becheröffnung X −64,6, Becher bis −80,4, Schulter Ø 7 × 2 bis −82,4; vorderes Lager **X −86,4…−82,4** (im Lagerbock), hinteres Lager **X −109,1…−105,1** (im Gehäuse), **Lagerabstand 22,7 mm**; Kegelritzel GB2 Ø 16,8 × 9,2 X −118,3…−109,1 | `ha_e2v_x`, `ha_e2_einbau` = 25,9, `ha_e2_lagerabstand` |
| Zahnradraum zwischen den Lagern | X −105,1…−86,4 = **18,7 mm**; Bedarf GB3 + GB5 (gemessen, ohne Luft) **18,7 mm**, `ha_hz_fehl` = **0** | `ha_hz_raum`, `ha_hz_bedarf` |
| Hauptzahnrad GB5 | Zahnebene X −99,1, Zähne X −102,1…−96,1, Nabe bis −105,1 | Skelett `ritzel_x`, `ha_gb5_l` |
| Luft Tellerrad ↔ hinteres E2-Lager | 4,15 mm in X | `ha_e2_tr_luft` |
| Ritzelhals | Ø 24,8 von der Diff-Achse bis X −105,1 (Ritzelraum Ø 19,8 + 2,5 mm Wand) | `ha_gh_ritzelhals_d` |
| Becheröffnung E2 / Kardanwelle | X **−64,6**, `kardan_spiel` = 0,00 mm (Skelett) | Skelett |
| Außenmaße | Gehäuse X −156,75…−105,1, Y ±22,5 (Füße) bzw. ±16,1, Z 29…92, Trommel Ø 47,5; mit Lagerbock bis X −80,9 | `ha_gh_*`, `ha_lb_*` |

- **Zahneingriff einstellbar (MECH-HAC-002):** Die Lage von E2 ist gemessen (`ha_e2_einbau` folgt aus `getriebe_eingang`, `e2_lager_h_ab` und der Lagerbreite). Eingestellt wird mit Passscheiben: `ha_e2_scheibe` (Kegelritzel ↔ hinteres Lager, im Bausatz keine, 0 mm) und `ha_diff_spalt` (Diff ↔ Lager je Seite, 1,5 mm); `ha_diff_versatz` verschiebt Diff-Lagersitze und Zahnraum quer. 🔧 Probelauf von Hand.
- **Tellerrad rechts:** Die Querlage des Diffs ist aus dem Foto der Original-Wanne bestimmt (E2 ≈ Diff-Mitte ±1 mm, `messwerte-bausatz.md` § 3); die Feinjustage geht über `ha_diff_spalt` je Seite. Die Breite des Tellerrads ist nicht gemessen (`ha_tellerrad_b` 4 mm, nur Hüllkörper). Das Gehäuse hängt nicht davon ab.
- **Teilung** in der Fahrzeugmitte (Y = 0): Jede Hälfte trägt ein Diff-Lager, die Lagerschale des hinteren E2-Lagers ist halbiert. Verschraubt mit 4 × M3 quer, Kopf in der linken Hälfte versenkt, Gewindeeinsatz in der rechten:
  - hinten unten (X −153 / Z 42) und vorne unten (X −112 / Z 41): M3 × 25; Bohrung und Senkung reichen seit Fassung 2 bis an die Außenseite der Füße (Y 22,5), sonst lag der Kopf im verbreiterten Fuß eingeschlossen (Prüfung „geschlossen“, siehe unten)
  - hinten oben im Turm (X −153 / Z 74): M3 × 20
  - vorne oben hinter der Oberdeck-Auflage (X −120,2 / Z 79,8): M3 × 14 (seit Version 14)
- **Geschlossen (MECH-HAC-004), Prüfskript Version 15, in Version 16 wiederholt (gleiches Ergebnis):** Beide Gehäusehälften vereinigt, dazu Stopfen in den beiden Diff-Lagersitzen samt Durchführung und im hinteren E2-Lagersitz bis zur Vorderkante des Lagerhalses: Es bleibt **genau ein eingeschlossener Hohlraum** (X −154,2…−109,1, Y ±10,7, Z 35,4…77,8 = Zahnraum mit Ritzelraum). Gegenprobe: Ohne den E2-Stopfen bzw. ohne die Diff-Stopfen ist er offen. Offen sind also nur die Wellendurchführungen (Diff-Abtriebe Ø 9, E2 durch den Lagersitz Ø 11,1, den das Lager ausfüllt). Es gibt keine Lüftungs- oder Erleichterungsöffnung. Kleinste Wand zwischen Bohrungen bzw. Einsätzen und Zahn- oder Ritzelraum (mit Ø 4 gerechnet): Verschraubung hinten unten 1,51, vorne unten 2,91, hinten oben 3,26, vorne oben 3,25 mm; Einsätze Brücke 3,94, Oberdeck 4,87, Lagerbock 7,34, Grundplatte 8,48 mm (alle ≥ 1,2).
- **Befund beim Umbau (behoben):** Mit dem gemessenen Einbaumaß (25,9 statt 23 mm) reichte der Ritzelraum (Ø 19,8) vorne aus der Trommel und trennte den Lagersitz des hinteren E2-Lagers vom Gehäuse ab (eigener Körper von 164,6 mm³ je Hälfte). Behoben mit dem **Ritzelhals** Ø 24,8 bis zur Vorderkante des Lagerhalses: jede Hälfte ist wieder ein Körper, Wand um den Lagersitz 6,85 mm.
- **Wellendurchführungen und Becher:** Die Seitenwand endet 0,5 mm vor dem drehenden Diff-Becher N2 (`ha_n2_luft`, gemessen 0,50 mm). Die Becher N2 liegen wie beim TT-02B außerhalb des Gehäuses.

### E2-Lagerung und Lagerbock (Nutzerentscheidung 2026-12-11)

![Lagerbock E2](images/hinterachse-lagerbock.png)

*Lagerbock vor dem Getriebegehäuse (von vorne rechts oben): Lagerring mit Lippe vorne und dem vorderen E2-Lager (blau), Steg 14 × 5,5 mm, flacher Fuß auf der Grundplatte mit zwei Schraubenaugen und den Längsschienen außen. Dahinter der Ritzelhals des Gehäuses mit dem hinteren Lager. Dazwischen läuft das Hauptzahnrad GB5 (nicht dargestellt).*

![Hüllkörper im Getriebe](images/hinterachse-getriebe-huellen.png)

*Linke Gehäusehälfte mit den Hüllkörpern, Blick von rechts: Diff mit Tellerrad (das Tellerrad sitzt rechts, also vor der Teilungsebene, im Bild vorne), Kegelritzelwelle E2 mit Kegelritzel und beiden Lagern, durchscheinend GB5 und der freie Raum zwischen den Lagern, vorne der Becher der Kardanwelle (Skelett).*

- **Reihenfolge auf E2 wie TT-02B** (gemessen, `messwerte-bausatz.md` § 1): Becher (X −64,6…−80,4) – Schulter Ø 7 – vorderes Lager BB2 im Lagerbock (−82,4…−86,4) – Mitnehmer GB3 mit Stift MA10 – Hauptzahnrad GB5 (Zähne −96,1…−102,1, Nabe bis −105,1) – hinteres Lager BB2 im Gehäuse (−105,1…−109,1) – Kegelritzel GB2 (−109,1…−118,3, Wellenende bündig). Der Stapel der Innenringe liegt ohne Luft zwischen Schulter und Kegelritzel.
- **Festlager vorne (Vorgabe Review 3, umgesetzt in Version 16):** Der Lagerbock hat vorne eine **Lippe 1,5 mm** (`ha_lb_lippe`, X −82,4…−80,9) mit Durchführung Ø 8 (`ha_e2_durchf_d`); der Lagersitz Ø 11,1 ist nur 4 mm tief von hinten geschnitten. Geprüft mit `pointContainment`: Material bei r 4,5 von X −82,3 bis −81,0, frei bei r 3,5 (Durchführung) und hinter X −82,4 (Sitz). In Version 15 ging der Sitz durch (Review 1 Fassung 2, 🔴 1). Sie liegt nur am Außenring an (Außenring innen ca. Ø 9, Innenring außen ca. Ø 7); durch die Durchführung läuft die Becherschulter Ø 7 mit 0,5 mm Luft. Die Axialkraft des Kegelritzels zeigt nach vorne (weg von der Kegelspitze) und läuft über Kegelritzel → Innenring hinten → GB5/GB3 → Innenring vorne → Außenring vorne → Lippe. Das hintere Lager ist Loslager (`ha_e2h_spiel` = Spielpassung). Die Lippe am Gehäuse bleibt weg (`ha_e2_lippe` = 0); die beiden Lippen haben damit getrennte Parameter (Vorgabe Review 3 🔵 1). **Einseitig (Nutzerentscheidung 2026-12-12):** Gegen eine Bewegung nach hinten hält nur die Reibung der Außenringe in den Sitzen; die Kegelrad-Axialkraft zeigt immer nach vorne, nach hinten wirken nur Stöße. Ein Anschlag hinter dem hinteren Außenring würde nur passen, wenn der runde Ansatz des Kegelritzels dünner als ca. Ø 8,5 ist (nicht gemessen). Im Probelauf wird 40 N nach vorne abgenommen und 40 N nach hinten zur Information gemessen (Messpunkt 6).
- **Becherschulter (Review 3 🔵 4):** gemessen Ø 7 × 2 mm, liegt am Innenring an (≤ Außendurchmesser Innenring ca. 7), keine Distanzscheibe nötig. 🔧 Am Lager prüfen, ob die Schulter nicht am Außenring streift.
- **Lagerbock (Nutzerentscheidung 2026-12-11: langer Fuß am Gehäuse):** eigene Komponente `hinterachse-getriebegehaeuse-lagerbock`. Lagerring Ø 15,1 × 5,5 mm (X −86,4…−80,9: Sitz 4 mm + Lippe 1,5 mm), Vorderseite 0,5 mm hinter dem drehenden Becher (`ha_e2v_spalt`). Steg 14 × 5,5 mm (`ha_lb_steg_b`, schmaler als bisher 18, damit der Motor frei bleibt). Fuß von der Gehäusevorderseite (X −109,25) bis zum Steg, **28,35 mm lang** (`ha_lb_l`), Y ±15,3, bis Z 31,9 (`ha_lb_fuss_z`), darauf zwei Schraubenaugen Ø 5,6 (Y ±12,5 / Z 32,2, `ha_lb_s_z`, `ha_lb_auge_d`) und Querstege bis Z 33,0. **Längsschienen** außen am Fuß (Y ±15,3…±18,3, bis Z 37,3, `ha_lb_schiene_*`) machen den langen Fuß biegesteif. Alle Oberkanten halten genau **3,0 mm zum Kopfkreis von GB5** (MECH-SKE-014, Prüfskript: 3,00 mm). **Verrundung** r 1,5 mm (`ha_lb_r`) an den Kanten Steg ↔ Querstege in der YZ-Ebene (Vorgabe Review 3 🔵 3).
- **Befestigung:** 2 × M3 × 35 Zylinderkopf von vorne durch die Schraubenaugen (28,35 mm) in Gewindeeinsätze in den Gehäusefüßen (Y ±12,5 / Z 32,2). Einsatzbohrung Ø 4 × **7,5 mm** (`ha_lb_einsatz_t`, X −116,75…−109,25): die Schraube ragt 6,65 mm hinein, 0,85 mm Reserve bis zum Grund (Version 15: 6 mm tief, die Schraube stieß 0,65 mm vor dem Anliegen auf). Wände um den Einsatz: nach unten zur Gehäuseunterseite **1,2 mm** (`ha_lb_einsatz_wand`; Version 15: 0,9 mm), zum senkrechten Grundplatten-Einsatz (−114 / ±18) 1,5 mm, hinter dem Bohrungsgrund zur Rückseite des Fußes 1,5 mm. Der Kopf liegt auf dem Auge Ø 5,6 (Kopf Ø 5,5).
- **Abnehmbar:** Die zwei Schrauben lösen, dann lässt sich der Lagerbock zusammen mit E2 herausnehmen, wenn das Gehäuse geöffnet ist. Auf E2 ist er gefangen (vorne der Becher Ø 11,5 vor der Lippe Ø 8, hinten GB5 und Kegelritzel); zum Abnehmen müssen Kegelritzel, hinteres Lager, GB5 und GB3 nach hinten herunter (siehe Wartung).
- **Abstände:** Becher der Kardanwelle 0,50 mm, Motor (Skelett, 25Z) 2,95 mm, Motorritzel 13,6 mm, Oberdeck 20,1 mm, GB5 3,00 mm; Grundplatte und Gehäuse Berührung (Auflage bzw. Anlage).
- **Kipp- und Lagerlast:** siehe [Lasten](#lasten-mech-hac-016).

### Hüllkörper im Getriebe

| Hüllkörper | Maße | Lage | Parameter | kleinster Abstand |
|---|---|---|---|---|
| Diff-Gehäuse mit Naben | Ø 26,6 × 18,4 (Y ±9,2), Naben Ø 7,9 bis Y ±15,1 | Diff-Achse | `ha_diff_d`, `ha_diff_l`, `ha_diff_nabe_*` | Gehäuse: Lagersitze (Berührung), sonst ≥ 1,5 |
| Diff-Lager 8x12x3,5 (2) | Ring Ø 12/8 × 3,5, Y ±(10,7…14,2) | in den Sitzen | `ha_diff_lager_*` | Sitz (Berührung, gewollt) |
| Tellerrad GB4 | Ring Ø 39,5/26,6 × 4, Y −9,2…−5,2 (rechts) | am Diff | `ha_tellerrad_*` | Gehäuse 1,50 mm (Zahnraumwand), Kegelritzel: Überschneidung 141,7 mm³ (Zahneingriff, gewollt) |
| Kegelritzelwelle E2 mit Kegelritzel GB2 | Welle Ø 5 X −118,3…−80,4, Kegelritzel Ø 16,8 × 9,2 | Y 0 / Z 56,6 | `ha_e2_welle_d`, `ha_ritzel_*`, `ha_e2_scheibe` | Gehäuse: Lagersitz (Berührung), Ritzelraum 1,5 mm radial |
| E2-Lager 5x11x4 (2) | Ring Ø 11/5 × 4 | X −109,1…−105,1 und −86,4…−82,4 | `ha_e2_lager_*`, `ha_e2v_x` | Sitze (Berührung, gewollt) |
| **Drehraum** zwischen den Lagern (`drehraum`) | Ring Ø 47,2 (`rk_d`) / Ø 5 × 18,7 | X −105,1…−86,4 | `ha_hz_x0`, `ha_hz_raum_pruef` | Gehäuse, Lagerbock, Lager: 0,00 (Berührung an den Stirnseiten, keine Überschneidung) |
| **Hauptzahnrad** GB5 mit Nabe (`hauptzahnrad`) | Ring Ø 43,2 (`hz_d`, Kopfkreis 70Z rechnerisch; gemessen Ø 42,6) / Ø 5 × 9 | X −105,1…−96,1 | `ha_hz_x0`, `ha_gb5_l` | Lagerbock 3,00 mm (mit dem gemessenen Ø 42,6 ca. 3,3 mm); Gehäuse 0 an der Stirnseite (die Nabe liegt am Innenring des hinteren Lagers an, die Zähne halten 3,0 mm zum Lagerhals; Nabendurchmesser nicht gemessen, Messpunkt 1) |

Der Mitnehmer GB3 (Ø 12 × 11,6, X −86,1…−97,7) ist nicht als eigener Hüllkörper modelliert: Er liegt im Drehraum, innerhalb des Kopfkreises von GB5 und hat zu keinem Teil weniger Abstand als GB5.

### Schnittstelle zum Mittelantrieb (MECH-HAC-005)

- Nach vorne reicht das Gehäuse mit dem Ritzelhals bis X −105,1 (Vorderkante des hinteren E2-Lagers, `ha_hals_l` = 0 zum Bauraum der Rutschkupplung im Skelett). Davor liegt der Zahnradraum (18,7 mm), dann der Lagerbock.
- **Interferenz mit `mittelantrieb-*` (Skelett-Hüllen, alle gewollt):**
  - Lagerbock ↔ Zahnradabdeckung: 758,8 mm³. Der lange Fuß liegt unter GB5 in der Hülle der Abdeckung (Nutzerentscheidung 2026-12-11; die Abdeckung umschließt ihn, Vorgabe an „Mittelantrieb“).
  - Hüllkörper E2 (Welle) ↔ Rutschkupplung / Zahnradabdeckung: 255,3 / 294,5 mm³ (Bauraum umschließt E2).
  - `drehraum` ↔ Rutschkupplung / Zahnradabdeckung / Motorritzel: 22491,4 / 25951,6 / 306,5 mm³; `hauptzahnrad` ↔ Rutschkupplung / Zahnradabdeckung: je 13015,0 mm³, ↔ Motorritzel 53,5 mm³ (Zahneingriff).
  - `drehraum` ↔ Motor: 459,7 mm³. Der Skelett-Motor (Flansch X −88,1) ragt 1,7 mm in den Raum zwischen den Lagern, der bis r 23,6 als frei gilt. Dort liegt in Wirklichkeit nur der Mitnehmer GB3 (Ø 12); GB5 hält 8 mm zum Motor. Der Drehraum ist der Bauraum für eine spätere Rutschkupplung (v1 ohne).
- **`rk_luft`:** Mitnehmer GB3 (11,6 mm) und eine Rutschkupplung (Bauraum 22 mm im Skelett) brauchen 33,6 mm, frei sind 18,7 mm: `ha_rk_luft` = **−14,9 mm** (Skelett `rk_luft` −9 mm). v1 fährt ohne Rutschkupplung (Nutzerentscheidung Mittelantrieb 2026-11-01).
- **Zahnebene und Motor:** Mit den Messwerten liegt die Zahnebene bei X −99,1 (Skelett v19), der Motorflansch bei X −88,1; `motor_welle_reserve` = 0,0 mm (Skelett). Die Werte der Fassung 1 (X −105,5, Motor 16,5 mm nach hinten) gelten nicht mehr.
- **Kopien der Mittelantriebs-Werte (`ha_ma_*`) und Freischnitt Ritzel:** Sie stammen aus Mittelantrieb Version 9 (alte Zahnebene) und sind noch nicht nachgezogen. Der Freischnitt `freischnitt-ritzel` (X −107,1…−103,1 bei r ≥ 18,3 um E2) schneidet bei der neuen Lage nichts mehr aus der Trommel (sie endet bei X −109,25). Er bleibt bis zum PR „Mittelantrieb“ stehen; dort werden die `ha_ma_*` neu gesetzt oder der Freischnitt entfernt.

## Querlenkerböcke (MECH-HAC-007)

- Je Bock: Fußfläche 10 × 16 mm genau auf der reservierten Fläche (X −156…−146 bzw. −120…−110, Y ±27…±43), oben rund (Ø 16 um die Achse). Höhe bis Z 48, 4 mm über die reservierte Höhe (Z 44) hinaus, erlaubt laut MECH-HAC-007, weil dort nichts kollidiert. Unverändert gegenüber Fassung 1 (STL bytegleich).
- 2 × M3 × 8 Senkkopf von unten in Gewindeeinsätze (Ø 4 × 6) auf den Lochpaaren Y ±30,5 / ±39,5.
- Querlenkerachse: **Zylinderstift ISO 2338 3 m6 × 40** je Seite in Sacklöchern Ø 3,1 × 7,25 mm; bei verschraubten Böcken axial gefangen (0,25 mm Luft je Ende). Querlenkerrohr Ø 3,2 mm, 0,5 mm Axialspiel je Seite.
- **Lösbar von unten (MECH-CHA-018):** Alle Bockschrauben kommen von unten; über den Böcken liegen weder Gehäuse noch Brücke noch Oberdeck.
- **Abstände:** Skelett-Körper (Elektronik, Mittelantrieb) ≥ 4,9 mm, Wellenräume 8,79 mm, Gehäuse 4,5 mm, Diff-Becher N2 7,11 mm.

## Querlenker, Radträger, Sturzstange (MECH-HAC-006, -008, -009)

- **Querlenker:** innen Platte 5 mm (`ha_ql_dicke`), 25 mm breit mit Rohr Ø 7 um den Stift; außen eine Platte **3,5 mm** (`ha_ql_dicke_aussen`, Fassung 2) mit der Gabel 18,4 mm breit und Schlitz für die Lasche des Radträgers (0,2 mm Spiel je Seite). Die Unterseite der äußeren Platte liegt wie bisher 4,5 mm unter der Querlenkerebene (`ha_ql_platte_z` = −2,75 mm Mitte). Grund für die dünnere Platte: Der Becher N1 sitzt nach der Messung 3,7 mm weiter innen und lag voll ausgefedert auf der Platte (3,0 mm³). Tiefer legen ging nicht (Bodenfreiheit < 20 mm), die innere Querlenkerachse tiefer (39 / 38 mm) brachte keinen Freigang. Jetzt 0,72 mm Luft. Bolzen außen M3 × 25 mit Stoppmutter, parallel zu X. Nach hinten führt eine Lasche (8 × 8 mm) zum unteren Dämpferauge, 2 mm unter der Querlenkerebene (`ha_ql_dl_z`), mit Gewindeeinsatz für M3 × 14.
- **Radträger:** Lagernabe Ø 16,1 mit 2 Lagern 5x11x4 (Sitze Ø 11,1), Lagerabstand Mitte–Mitte **7,7 mm** (`ha_radlager_abstand`; gemessen: Becherende N1 bis Innenseite Sechskant B4 11,7 mm = Abstand + Lagerbreite). Die Lager stehen 0,5 mm über die Nabe vor (`ha_rt_spalt`), so laufen Becher N1 und Sechskant B4 am Innenring. Unten eine Lasche Ø 8 × 8 mit Bolzen M3 zum Querlenker, 16,5 mm unter der Radmitte; oben ein Block 8 × 8 × 8 mit Gewindeeinsatz für den Kugelkopf der Sturzstange (Kugelmitte 10 mm hinter, 27 mm innerhalb und 22,5 mm über der Radmitte). Die Nabe liegt in der Felge (Felge innen Ø 52, gemessen).
- **Radachse N1 im Rad (gemessen, Lage geschätzt):** Radmitte 8,6 mm außerhalb des Becherendes (`ha_u_rad`), Becherrand 26,6 mm innerhalb der Radmitte (`ha_n1_rand_abst`); das enthält die geschätzte Verschiebung `radachse_lage_schaetzung` = 2,5 mm (Skelett, Nutzerentscheidung 2026-12-11).
- **Vorspur fest:** Die Lagernabe ist um `ha_vorspur` = 2,0° gedreht. Gemessen `ha_vorspur_ist` = **2,000°**.
- **Sturzstange:** Spannschloss Tamiya 54539 mit Kugelpfannen auf Kugelköpfen 5 mm (Zukauf, der Bausatz hat hinten starre Lenker). Innen an der Vorderseite der Dämpferbrücke (Kugelmitte X −150,75 / Y ±29 / Z 78), außen am Radträger (X −143 / Y ±77,4 / Z 64,5). Kugelmitte bis Kugelmitte **50,85 mm**.

### Geometrie in Konstruktionslage (MECH-HAC-008, -009)

| Maß | Wert gemessen | Soll |
|---|---|---|
| Radmitte | Y **±104,00** / Z **41,50** (`ha_w_y`, `ha_w_z`) | ±104 / 41,5 |
| `radachse_h_spiel` (Skelett) | 0,00 mm | 0 ± 0,5 |
| Gelenkabstand N3 (Kreuzstift zu Kreuzstift, gleiche Einstecktiefe wie im Skelett) | 58,430 mm (`ha_gelenk_dl` = −0,07 mm durch Sturz und Vorspur) | 58,5 |
| Becherränder N2 ↔ N1 | 45,83 mm, Summe der Einstecktiefen 13,19 mm | 5,3…15,8 |
| Vorspur | **2,000°** je Rad | `ha_vorspur` = 2° |
| Sturz | **−0,999°** | `ha_sturz` = −1° |
| Querlenker | Achse innen Y ±35 / Z 40, Bolzen außen Y ±91,71 / Z 25,21, Länge 58,61 mm, Winkel −14,61° | |
| Dämpfer | unten X −166,25 / Y ±75,83 / Z 27,29, oben X −166,25 / Y ±51,70 / Z 110,28, Augenabstand 86,43 mm, oben 16,2° nach innen geneigt | |

**Sturz einstellen (MECH-HAC-009):** Die Sturzstange dreht den Radträger um den unteren Bolzen. Gerechnet mit dem Viergelenk in Konstruktionslage (Radmitte auf Z 41,5):

| Δ Länge Sturzstange (mm) | −3 | −2 | −1 | **−0,57** | **0** | +0,5 | +1 | **+1,2** | +2 | +3 |
|---|---|---|---|---|---|---|---|---|---|---|
| Sturz | +4,51° | +2,57° | +0,74° | **0°** | **−1,00°** | −1,84° | −2,66° | **−3°** | −4,27° | −5,82° |

Für −3° bis 0° braucht es also +1,2 bis −0,57 mm. Ein Spannschloss mit ca. ±3 mm Verstellweg (`ha_sturzstange_verstell`, vorläufig) reicht für ca. −5,8° bis +4,5°.

**Sturz-Grenzlagen über den Federweg** (`ha_sturz` −3° bzw. 0° mit den Prüfstellungen, die für −1° bestimmt sind; der Radhub weicht deshalb um bis zu 0,2 mm ab). Interferenz über alle Teile der Hinterachse und die Grundplatte (ohne die Skelett-Hüllen, deshalb weniger Paare als die 22 der Gesamtprüfung): je Stellung 8 Überschneidungen, alle gewollt (Knochen in den Bechern, Radachse im Rad, Zahneingriff, Drehraum/Hauptzahnrad), **0 ungewollt**.

| Sturz eingestellt | Stellung | Radhub | Sturz ist | Querlenker ↔ Rad | Sturzstange ↔ Rad | Querlenker ↔ Becher N1 |
|---|---|---|---|---|---|---|
| −3° | Konstruktionslage | 0 | −3,00° | 2,97 mm | 2,43 mm | 4,56 mm |
| −3° | ausgefedert | −13,69 mm | −2,41° | 2,50 mm | 1,69 mm | 1,54 mm |
| −3° | eingefedert | +27,12 mm | −1,83° | **0,81 mm** | 2,58 mm | 4,56 mm |
| 0° | Konstruktionslage | 0 | 0,00° | 3,02 mm | 2,18 mm | 4,29 mm |
| 0° | ausgefedert | −13,65 mm | +1,82° | 2,77 mm | 1,75 mm | **0,25 mm** |
| 0° | eingefedert | +27,44 mm | +0,59° | 1,23 mm | 2,65 mm | 4,56 mm |

**Modellvereinfachung:** `ha_sturz` stellt im Modell die Lage des unteren Bolzens neu ein und ändert damit auch die Querlenkerlänge. Physikalisch ändert nur die Sturzstange ihre Länge. Die Werte sind Näherungen; sie zeigen, dass der Einstellbereich ohne Kollision nutzbar ist. Am knappsten ist 0° Sturz voll ausgefedert (Querlenker ↔ Becher N1 0,25 mm).

## Federweg und Kinematik (MECH-HAC-010, -011, -012, -014)

Bewegungsprüfung in Fusion über `ha_ql_dphi` in drei Stellungen. Je Stellung: Zeitleiste neu berechnet, `analyzeInterference` über alle Körper (ohne die ersetzten Skelett-Hüllen, siehe [Interferenz](#interferenz-und-abstände)), Mindestabstände der bewegten Teile.

![Ausgefedert](images/hinterachse-federweg-aus.png)

*Ausgefedert (Radhub −13,67 mm), von hinten. Der Dämpfer ist voll ausgezogen (95,0 mm).*

![Eingefedert](images/hinterachse-federweg-ein.png)

*Eingefedert (Radhub +27,33 mm), von hinten. Der Dämpfer ist bis auf 68,15 mm eingefahren (Hub 26,85 von 27 mm).*

| Stellung | Radhub | Querlenkerwinkel | Radmitte Y / Z | Becherränder N2 ↔ N1 | Summe Einstecktiefen | Reserve Block / raus | Wellenwinkel | Vorspur | Sturz | Dämpfer (Augenabstand) | ungewollt |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ausgefedert (`ha_dphi_aus` = −14,75°) | −13,667 mm | −29,36° | 97,98 / 27,83 | 47,29 mm | 13,47 mm | **2,33** / 8,17 mm | **29,77°** | 2,000° | +0,35° | **95,00 mm** (Endanschlag) | **0** |
| Konstruktionslage | 0 | −14,61° | 104,00 / 41,50 | 45,83 mm | 13,19 mm | 2,61 / 7,89 mm | 14,62° | 2,000° | −1,00° | 86,43 mm | **0** |
| eingefedert (`ha_dphi_ein` = +26,80°) | +27,333 mm | +12,19° | 104,35 / 68,83 | 45,48 mm | 13,43 mm | 2,37 / 8,13 mm | −12,21° | 2,000° | −0,20° | **68,15 mm** (Hub 26,85) | **0** |

- **Den Federweg begrenzt der Dämpfer (MECH-HAC-010):** Der obere Dämpferpunkt ist so berechnet (`ha_du_z`), dass der Dämpfer bei −13,67 mm genau ausgezogen ist (95 mm, gemessen). Bei +27,33 mm sind 26,85 mm des Hubs von 27 mm verbraucht (`ha_daempfer_reserve` = 0,15 mm, ca. 0,23 mm Radhub). In beiden Endlagen schlägt kein Querlenker, Radträger und keine Welle an.
- **Hebelverhältnis Rad : Dämpfer:** `ha_hebel` = 41 / 26,85 = **1,53** über den Federweg gemittelt, Soll ≥ 1,5 (`ha_hebel_min`, Nutzerentscheidung 2026-12-10). Dafür sitzt das untere Dämpferauge 42,72 mm von der Querlenkerachse (`ha_ql_dl`, Fassung 1: 36 mm). Gegenüber Fassung 1 (Hebel 1,76 mit dem vorläufigen Dämpfer) wird die Federrate am Rad mit denselben Federn um (1,76 / 1,53)² ≈ 1,3 härter.
- **Untere Dämpferaufnahme (MECH-HAC-014):** Bolzen M3 × 14 durch das Dämpferauge (Bohrung 4, Breite 4, gemessen) mit 1,5 mm Distanz (`ha_d_spalt`, Scheiben) in den Gewindeeinsatz der Querlenkerlasche. Die Distanz ist neu: Das gemessene Auge ist nur 4 mm breit, und der Stiel am Auge (Ø 6, vorläufig) lag sonst an Brücke und Lasche an (6,3 bzw. 3,1 mm³). Oben ebenso mit M3 × 20 + Stoppmutter und 1,5 mm Distanz an der Brücke.
- **Antriebswelle N3 bleibt im Eingriff (MECH-HAC-011):** Geprüft wird jetzt mit den gemessenen Grenzen des Knochens (Skelett): Die Summe der Einstecktiefen beider Kreuzstifte muss zwischen 5,3 mm (ganz draußen) und 15,8 mm (Block, gemessen 2026-12-11) liegen. Gerechnet in der echten Kinematik mit den Kreuzstiften auf den Becherachsen (N2 entlang Y, N1 entlang der Radachse), gleich tief in beiden Bechern und im Abstand 58,5 mm (`ha_kn_*`, `ha_kn_t`, quadratische Gleichung; Review 1 Fassung 2 🔵 8, vorher Näherung 58,5 − Randabstand): Summe **13,47 / 13,19 / 13,43 mm** (aus / 0 / ein). Reserven `ha_knochen_block` ≥ **2,33 mm** (ausgefedert), `ha_knochen_raus` ≥ **7,89 mm**. Gegenprobe außerhalb von Fusion: Kreuzstiftabstand mit `ha_kn_t` = 58,500 mm. Das Skelett rechnet mit senkrecht geführtem Rad gröber (Reserve bis Block dort 0,7 mm). Der Wellenwinkel ist ausgefedert **29,8°** (am Bausatz geprüft 27°, 🔧 30° offen). Die Lage der Radachse ist geschätzt (`radachse_lage_schaetzung`); 🔧 beim ersten Zusammenbau prüfen.
- **Spuränderung (MECH-HAC-012):** Querlenkerachse und unterer Bolzen sind parallel zu X; die Vorspur bleibt über den ganzen Federweg **2,000°** (Änderung < 0,001°, gefordert ≤ 0,5°). Sturz: +0,35° ausgefedert, −1,00° statisch, −0,20° eingefedert (Änderung ≤ 1,35°, in beiden Richtungen zu weniger negativem Sturz).

**Kleinste Abstände der bewegten Teile** (links = rechts; gewollte Spalte in Klammern):

| Paar | ausgefedert | Konstruktionslage | eingefedert |
|---|---|---|---|
| Querlenker ↔ Becher N1 | **0,72** | 4,56 | 4,56 |
| Querlenker ↔ Antriebswelle N3 | 2,66 | 6,15 | 9,82 |
| Querlenker ↔ Diff-Becher N2 | 4,66 | 4,66 | 4,66 |
| Querlenker ↔ Grundplatte | 1,69 | 5,37 | 7,50 |
| Querlenker ↔ Rad | 2,70 | 3,00 | **1,10** |
| Radträger ↔ Antriebswelle N3 | 6,00 | 8,89 | 10,01 |
| Sturzstange ↔ Rad | 1,68 | 2,26 | 2,63 |
| Sturzstange ↔ Getriebegehäuse | 6,74 | 7,33 | 7,34 |
| Dämpfer ↔ Rad | 1,61 | 3,92 | 4,17 |
| Dämpfer ↔ Grundplatte | 13,30 | 19,17 | 30,65 |
| Antriebswelle ↔ Getriebegehäuse | 9,13 | 10,20 | 10,39 |
| Antriebswelle ↔ Lagerbock | 27,31 | 27,39 | 27,81 |
| gewollt: Radträger ↔ Gabel Querlenker | (0,2) | (0,2) | (0,2) |
| gewollt: Radträger ↔ Becher N1 / Sechskant | (0,5) | (0,5) | (0,5) |
| gewollt: Querlenkerrohr ↔ Bock | (0,5) | (0,5) | (0,5) |
| gewollt: Dämpfer (Stiel) ↔ Brücke / Querlenkerlasche | (0,5) | (0,5) | (0,5) |
| gewollt: Pfanne ↔ Kugelkopfblock / Brücke | (0,87) | (0,87) | (0,87) |

Die knappsten Werte (Querlenker ↔ Becher N1 0,72 mm ausgefedert, ↔ Rad 1,10 mm eingefedert) hängen an der geschätzten Lage der Radachse und an der Felgenkontur (Hüllkörper Ø 52 innen). 🔧 Beim Zusammenbau prüfen.

## Dämpferbrücke (MECH-HAC-013)

- Platte 6 mm (`ha_db_dicke`) quer an der Rückseite des Getriebegehäuses (X −162,75…−156,75), wie der Halter A4 des TT-02B. 4 × M3 × 10 Zylinderkopf von hinten in Gewindeeinsätze im Gehäuse (Y ±10 / Z 36 und Z 86 im Turm).
- Vorne die Kugelköpfe der Sturzstangen (Gewindeeinsatz, Y ±29 / Z 78), hinten die Dämpferaugen (M3 × 20 + Stoppmutter, Y ±51,7 / Z 110,28). Der obere Dämpferpunkt liegt mit dem längeren Dämpfer 8,4 mm höher als in Fassung 1; die Brücke reicht bis Z 117,3 (vorher 108,9).
- **Fräsgerecht:** Prüfskript 2,5D (Version 15): nur Ebenen parallel oder senkrecht zu den Achsen, nur Zylinder parallel zu X, keine anderen Flächentypen, kleinster Zylinderradius 1,6 mm. Innenecken 2,0 mm (`ha_db_r`).
- **Abstände:** Brücke ↔ Grundplatte **2,00 mm**, ↔ Oberdeck 34,75 mm, ↔ Skelett-Körper ≥ 51,6 mm. Interferenz 0.

## Schnittstellen zur Grundplatte (MECH-HAC-003, MECH-HAC-007)

| Prüfung | Ergebnis (gemessen am Modell, Grundplatte v12) |
|---|---|
| Gewindeeinsätze Gehäuse unten | (−152,0 / ±18,0) und (−114,0 / ±18,0), Z 29…35 = Lochbild Grundplatte; Füße Y ±22,5 (Wand 2,5 mm um den Einsatz) |
| Oberdeck-Auflage | Einsätze (−115,0 / ±5,0), Auflagefläche **Z 84,200** = Unterkante Oberdeck |
| Gehäuse unter Z 44 | innerhalb Y ±22,5 (< ±24,86), Fußflächen der Böcke frei (Abstand 4,5 mm) |
| Einsätze Böcke | (−151,0 / ±30,5; ±39,5) und (−115,0 / ±30,5; ±39,5) = Lochbild Grundplatte |
| Lagerbock | steht auf der Platte (X −109,25…−80,9), keine eigenen Löcher in der Grundplatte (Nutzerentscheidung 2026-12-11) |
| Interferenz Gehäuse, Lagerbock ↔ Grundplatte, Fußflächen, Oberdeck | 0 (nur Berührung an Auflagen) |
| Interferenz Böcke ↔ Fußflächen | gewollt: Der Bock steht in der reservierten Fläche (2166,7 mm³ je Bock) |

## Interferenz und Abstände

Fusion `analyzeInterference` über alle Körper des Designs ohne `grundplatte-alu` und ohne die Skelett-Hüllen, die diese Baugruppe ersetzt: `antrieb-getriebe-hinten`, `fahrwerk-daempfer-hl/-hr`, `fahrwerk-rad-hl/-hr`, `antrieb-radachse-hl/-hr`, `antrieb-antriebswelle-hl/-hr`, `fahrwerk-radraum-hl/-hr`, `antrieb-wellenraum-hl/-hr`. Gezählt werden die Paare mit einem Teil der Hinterachse. Ergebnis in allen drei Stellungen (Version 16, nach dem Radstand-Test erneut): **22 Überschneidungen, alle gewollt, 0 ungewollt**; in allen drei Stellungen dieselben Paare. Zeitleiste ohne Fehler.

| Überschneidung | Anzahl | Volumen je Fall | Begründung |
|---|---|---|---|
| Lagerbock ↔ Zahnradabdeckung (Skelett) | 1 | 758,8 mm³ | Fuß unter GB5 in der Hülle der Abdeckung (MECH-HAC-005, Nutzerentscheidung 2026-12-11) |
| Drehraum ↔ Hauptzahnrad | 1 | 13015,0 mm³ | zwei Hüllkörper für denselben Raum (frei bzw. GB5) |
| Drehraum ↔ Rutschkupplung / Zahnradabdeckung / Motorritzel / Motor | 4 | 22491,4 / 25951,6 / 306,5 / 459,7 mm³ | Hüllkörper im Bauraum; Motor siehe [Schnittstelle Mittelantrieb](#schnittstelle-zum-mittelantrieb-mech-hac-005) |
| Hauptzahnrad ↔ Rutschkupplung / Zahnradabdeckung / Motorritzel | 3 | 13015,0 / 13015,0 / 53,5 mm³ | im Bauraum; Zahneingriff Ritzel ↔ GB5 |
| Kegelritzelwelle ↔ Rutschkupplung / Zahnradabdeckung | 2 | 255,3 / 294,5 mm³ | Bauraum umschließt E2 |
| Tellerrad ↔ Kegelritzelwelle | 1 | 141,7 mm³ | Zahneingriff |
| Querlenkerbock ↔ reservierte Fußfläche | 4 | 2166,7 mm³ | Bock steht in seiner Fußfläche |
| Diff-Becher N2 ↔ Antriebswelle | 2 | 431,3 mm³ (aus 480,3, ein 426,9) | Knochen im Becher |
| Radachse N1 ↔ Antriebswelle | 2 | 429,8 mm³ (aus 482,2, ein 427,7) | Knochen im Becher |
| Radachse N1 ↔ Rad | 2 | 192,2 mm³ | Achse im Sechskant-Mitnehmer der Felge |

Nicht mehr dabei gegenüber Fassung 1: Lagerhals ↔ Rutschkupplung (der Hals endet jetzt am Bauraum) und Hauptzahnrad-Bedarf ↔ Lagerbock / vorderes Lager (Fehlbetrag 3,0 mm, jetzt 0).

**Befunde beim Umbau und aus Review 1 (alle behoben):** Lippe am Lagerbock fehlte; Lagerbock-Schraube stieß auf; 0,9 mm Wand unter dem Lagerbock-Einsatz; STEP nur mit 4 Körpern. Querlenker ↔ Becher N1 ausgefedert 3,0 mm³ (äußere Platte 3,5 mm); Dämpfer ↔ Brücke 6,3 mm³ und ↔ Querlenker 3,1 mm³ (Distanz 1,5 mm); Hauptzahnrad-Hülle (18,7 mm lang) ↔ Motor 354,7 mm³ (Hülle auf GB5 mit Nabe gekürzt); Lagerbock ↔ GB5 2,43 mm < 3 mm (Fuß, Querstege und Augen tiefer).

Mindestabstände in Konstruktionslage (`measureMinimumDistance`):

| Prüfung | kleinster Abstand | Soll |
|---|---|---|
| Böcke ↔ Skelett-Körper (Elektronik, Mittelantrieb) | 4,9 mm | ≥ 1 |
| Böcke ↔ Wellenräume (Skelett) | 8,79 mm | ≥ 3 |
| Böcke ↔ Getriebegehäuse, Diff-Becher | 4,5 / 7,11 mm | ≥ 1 |
| Brücke ↔ Grundplatte, Oberdeck, Skelett | **2,00** / 34,75 / 51,65 mm | ≥ 1 |
| Getriebe ↔ Kardanwelle, Motorritzel | 24,7 / 4,23 mm | |
| Getriebe ↔ Tellerrad (Zahnraumwand) | 1,50 mm | `ha_zahn_luft` |
| Lagerbock ↔ Kardanwelle (Becher), Motor, Motorritzel, Oberdeck | **0,50** / 2,95 / 13,6 / 20,05 mm | ≥ 0,5 (`ha_e2v_spalt`) |
| Lagerbock ↔ Hauptzahnrad GB5 | **3,00 mm** (Hülle Ø 43,2; gemessen Ø 42,6: ca. 3,3) | ≥ 3 (MECH-SKE-014) |
| Lagerbock ↔ Grundplatte, Getriebegehäuse | 0 (Auflage bzw. Anlage, keine Überschneidung) | gewollt |
| Getriebe ↔ Diff-Becher N2 (drehend) | 0,50 mm | gewollt (`ha_n2_luft`) |
| Tiefster Punkt außer Rad und Radachse (MECH-HAC-020) | Querlenker **20,86 mm**, Radträger 20,98 mm | ≥ 20 |

## Lasten (MECH-HAC-016)

Gerechnet mit der Geometrie von Version 15; die Änderungen von Version 16 am Lagerbock (Augen 0,3 mm höher, Lippe) ändern die Rechnung nicht nennenswert (Fuß-Querschnitt neu überschlagen: W ca. 120 mm³). Annahmen aus dem Anforderungsdokument: 2,0 kg, Sprung 5 g, 60 % hinten → **30 N senkrecht je Rad**; Seitenstoß **50 N je Rad**. Werkstoff: PETG ca. 47 MPa, Prusament PC ca. 60 MPa. Gerechnet als Biegebalken σ = M / W, Geometrie aus dem Modell in Konstruktionslage (Version 15).

| Teil, Stelle | Last | Moment | Querschnitt | σ | Sicherheit PETG (PC) |
|---|---|---|---|---|---|
| **Querlenker, äußere Platte am Dämpferpunkt** (Sollbruchstelle) | 30 N am Bolzen, Hebel 58,61 − 42,72 = 15,89 mm | 477 N·mm | 18,4 × 3,5 mm, W 37,6 mm³ | 12,7 MPa | **3,7** (4,7) |
| Querlenker, Dämpferlasche | Dämpferkraft 42,8 N (30 N × 58,61 / 42,72, Neigung 15,8°), Lasche ab Platte X −142,2 bis Auge X −166,25 | 1029 N·mm | 8 × 8 mm, W 85,3 mm³ | 12,1 MPa | 3,9 (5,0) |
| Dämpferbrücke, Steg oben am Mittelteil | 42,8 N, Hebelarm 34,6 mm | 1480 N·mm | 14 × 6 mm, W 196 mm³ | 7,6 MPa | 6,2 |
| Radträger, unterer Steg | 30 N, Hebel ca. 13 mm | 390 N·mm | 8 × 8 mm | 4,6 MPa | 10 |
| Querlenkerbock | ca. 12 N je Bock, Hebel 11 mm | 132 N·mm | 10 × 16 mm | 0,3 MPa | > 100 |
| Getriebegehäuse, Turm | 2 × 42,8 N, 9,5 mm hinter der Rückwand | 813 N·mm | 10 × 32 mm, W 533 mm³ | < 1,6 MPa | > 25 |

- **Seitenstoß 50 N** am Aufstandspunkt (25 mm unter dem unteren Bolzen): Kraft in der Sturzstange ca. 37 N, Querlenker auf Druck ca. 50 N (unkritisch). Kugelkopf-Auge der Brücke 2,4 MPa, Kugelblock am Radträger 2,6 MPa.
- **Ergebnis:** Kleinste Sicherheit **3,7 an der äußeren Querlenkerplatte** (≥ 1,5 gefordert), knapp dahinter die Dämpferlasche (3,9). Gehäuse, Böcke, Brücke, Radträger und Lagerbock haben eine höhere Sicherheit (≥ 5,0). Bei Überlast bricht also zuerst der Querlenker (Sollbruchstelle). 🔧 Sprungtest am Prototyp.

**Kegelritzelwelle E2 und Lagerbock (mit Stoßfaktor 3):**

- **Moment auf E2:** Haftung der Hinterräder 2,0 kg × 9,81 × 60 % × μ 1,0 = 11,8 N, × 41,5 mm = 0,49 N·m an den Rädern, durch die Diff-Übersetzung 2,6 → 0,19 N·m an E2, mit Stoßfaktor 3 **0,56 N·m**.
- **Zahnkräfte:** Kegelritzel (15 Z, Ø 16,8, mittlerer Radius ca. 6,2 mm, Eingriffswinkel 20°, Teilkegelwinkel 21°): tangential 90,9 N, radial 30,9 N, axial 11,9 N (nach vorne). Hauptzahnrad 70Z (Teilkreis r 21 mm): tangential 26,8 N, radial 9,8 N.
- **Lagerkräfte** (alle Kräfte ungünstig gleichgerichtet; Lagerabstand **22,7 mm**, Kegelritzel ca. 7,4 mm hinter dem hinteren Lager, GB5 8,0 mm davor): vorderes Lager (Lagerbock) R_B = (96,1 × 7,4 + 11,9 × 6,2 + 28,6 × 8,0) / 22,7 = **44,6 N**, hinteres Lager R_A ≈ 96,1 + 44,6 + 28,6 = **169 N**. Ohne Stoßfaktor 15 N bzw. 56 N. Fassung 1 (Lagerabstand 9 mm) hatte 105 / 240 N. Statische Tragzahl Lager 685 ca. 0,27 kN: mit Stoß S0 ≈ 1,6.
- **Lagerbock (PETG, mit Stoßfaktor):**

| Stelle | Last | Moment | Querschnitt | σ | Sicherheit PETG (PC) |
|---|---|---|---|---|---|
| Steg, quer (Y) | 44,6 N, Hebel Lagermitte ↔ Fuß 24,7 mm | 1102 N·mm | 5,5 (X) × 14 (Y) mm, W 180 mm³ | 6,1 MPa | 7,7 (9,8); mit Kerbfaktor 1,3 an der Verrundung 5,9 |
| Steg, längs (X, Axialkraft über die Lippe) | 11,9 N, Hebel 24,7 mm | 293 N·mm | 14 × 5,5 mm, W 70,6 mm³ | 4,2 MPa | 11 (14) |
| **Fuß an der Gehäusefront** (Kraft vorne nach oben, Fuß hängt an den zwei Schrauben) | 44,6 N, Hebel 25,6 mm | 1142 N·mm | Fuß 30,6 × 2,9 mm mit Augen, Querstegen und Längsschienen 3 × 8,3 mm, W ca. 120 mm³ | ca. 9,5 MPa | **ca. 5,0** (6,3) |
| Lippe vorne (Scherung am Außenring, seit Version 16 im Modell) | 11,9 N auf Ring Ø 9…11 × 1,5 mm | | | < 0,5 MPa | > 50 |

  Ohne die Längsschienen hätte der lange Fuß nur W 32 mm³ und die Sicherheit 1,3 (PC 1,7), weniger als der Querlenker; deshalb die Schienen. Nach unten stützt sich der Lagerbock auf die Grundplatte ab. Im Lastfall der Radlasten trägt der Lagerbock nichts.

## Druckhinweise (MECH-HAC-015)

| Teil | Lage auf dem Bett | Stützen | Hinweis |
|---|---|---|---|
| Getriebegehäuse links/rechts | **Teilungsfläche (Y = 0) auf dem Bett** | **nur im Zahnraum** (Support-Enforcer unter der Decke) | Die Decke des Zahnraums bei \|Y\| 10,7 ist eine Ringfläche Ø 42,5 mit Loch Ø 12,1, darüber sitzt der Diff-Lagersitz Ø 12,1 × 3,5. Ohne Stützen hängt sie durch. Die Stützen stehen im Zahnraum auf dem Bett und sind von der offenen Teilungsseite aus entfernbar; Kontaktabstand 0,2 mm. Ritzelhals, Lagerschale des hinteren E2-Lagers und Querbohrungen werden als Bogen gedruckt (Überhang am Scheitel unkritisch). Lagersitze nach dem Druck mit dem Lager prüfen. STL in Fahrzeuglage: im Slicer um 90° um X drehen. |
| Lagerbock E2 | **Unterseite (Z 29) auf dem Bett** | keine | Fuß, Schienen und Augen liegen flach; Steg und Lagerring stehen senkrecht, der Lagersitz (Achse in X) wird als Bogen gedruckt, die Lippe (Ø 8, 1,5 mm) ebenso. Alternative für einen runderen Lagersitz: Vorderseite (X −80,9) auf dem Bett, dann brauchen Fuß und Schienen Stützen (28 mm hoch). 🔧 Probedruck entscheidet. STL in Fahrzeuglage. |
| Querlenkerbock (4 ×) | Seitenfläche (X) auf dem Bett, Sackloch nach oben | keine | Profil liegt flach. |
| Querlenker | Unterseite der äußeren Platte auf dem Bett | wenig (unter innerer Platte, Rohr und Lasche) | Die innere Platte (5 mm) und die Lasche liegen tiefer bzw. höher als die äußere Platte (3,5 mm); Stützen unter dem Rohr und der inneren Platte. |
| Radträger | äußere Stirnfläche der Lagernabe auf dem Bett | wenig (unter Stegen und Kugelkopfblock) | Lagersitze rund und maßhaltig. |
| Dämpferbrücke | flach (X-Fläche) auf dem Bett | keine | 2,5D-Platte |

- **Bauraum (MECH-FZG-003):** größtes Teil Dämpferbrücke 117,4 × 86,3 × 6 mm, alle Teile ≤ 256 mm. 🔧 Slicer-Prüfung durch den Nutzer.
- **Wandstärken** (Soll ≥ 1,2 mm, an Lagersitzen ≥ 2 mm): Diff-Lager radial ≥ 9 mm, axiale Lippe **1,9 mm** (`ha_diff_lippe`); hinteres E2-Lager radial 6,85 mm (Ritzelhals); vorderes E2-Lager im Lagerbock radial 2,0 mm, Lippe 1,5 mm; Radlager radial 2,5 mm; Gehäusewand um den Zahnraum 2,5 mm, um den Ritzelraum 2,5 mm; Bohrungen und Einsätze zum Zahnraum ≥ 1,51 mm (siehe oben); Schraubenaugen Lagerbock 1,2 mm um die Bohrung; Wand unter den Lagerbock-Einsätzen im Gehäuse 1,2 mm, zum Grundplatten-Einsatz 1,5 mm; Querlenkerplatte außen 3,5 mm.
- **Toleranzen:** Bohrungen M3 Ø 3,2 (`ha_bohrung`). Lagersitze Nennmaß + `ha_lager_spiel` = 0,1 mm (vorläufig), 🔧 per Probedruck einstellen. Der hintere E2-Sitz (`ha_e2h_spiel`) ist Loslager. Stift im Bock Ø 3,1, im Querlenker Ø 3,2. Gewindeeinsätze MP-JET M3 kurz (Pos. 30), Bohrung Ø 4 × 6 vorläufig.
- **Material:** PETG für den Test, Prusament PC für das fertige Modell.

## Montagefolge und Wartung (MECH-HAC-019)

1. Gewindeeinsätze einschmelzen: Gehäuse 16 (4 unten, 2 oben, 4 hinten, 4 in der rechten Hälfte für die Verschraubung, 2 vorne für den Lagerbock), Böcke je 2, Querlenker je 1, Radträger je 1, Brücke 2.
2. E2 vormontieren: vorderes Lager von hinten in den Lagerbock drücken, bis der Außenring an der Lippe anliegt. E2 von vorne durch Lippe und Lager stecken (die Becherschulter Ø 7 passt durch die Durchführung Ø 8), bis die Schulter am Innenring anliegt. Dann von hinten Mitnehmer GB3 mit Stift MA10, Hauptzahnrad GB5, hinteres Lager und Kegelritzel aufsetzen. Diff mit 2 Lagern 8x12x3,5 und je 1,5 mm Passscheiben zwischen Diff und Lager sowie E2 in die rechte Hälfte legen, Zahneingriff mit Passscheiben (Pos. 63) einstellen, linke Hälfte aufsetzen, 4 × M3 quer verschrauben.
3. Gehäuse mit 4 × M3 × 8 Senkkopf von unten auf die Grundplatte schrauben, Lagerbock mit 2 × M3 × 35 Zylinderkopf von vorne an die Gehäusefüße schrauben. **Akku dafür herausnehmen:** Vor der linken Schraube liegt der Akku (ab X −69,0, also nur 11,9 mm vor dem Schraubenauge); ohne Akku ist der Weg bis zum Akkuanschlag 51 mm frei (Schraube 35 mm + Kopf + Inbus passen). Die rechte Schraube ist auch mit Motor frei (Motor erst ab Z 38,6).
4. Dämpferbrücke mit 4 × M3 × 10 an die Gehäuserückseite, Kugelköpfe vorne einschrauben, Dämpfer oben mit M3 × 20 + Distanz 1,5 mm + Stoppmutter.
5. Radträger: Lager einpressen, Radachse N1 durchstecken, Kugelkopf einschrauben, mit M3 × 25 + Stoppmutter in die Gabel des Querlenkers.
6. Querlenker mit Stift 3 × 40 zwischen die beiden Böcke, Böcke mit je 2 × M3 × 8 Senkkopf von unten verschrauben.
7. Antriebswelle N3 zwischen Diff-Becher und Becher N1, Sturzstange einhängen, Dämpfer unten mit M3 × 14 und Distanz 1,5 mm an die Querlenkerlasche, Sturz einstellen.

**Wartung:**
- **Querlenker, Radträger oder Bock tauschen:** Dämpfer unten lösen, Sturzstange abziehen, die 4 Bockschrauben von unten lösen. Getriebegehäuse, Brücke und Oberdeck bleiben montiert.
- **Diff ausbauen:** Akku herausnehmen, Oberdeck-Schrauben (2), Brücke (4) und Lagerbock (2) lösen, Gehäuse von unten (4) lösen, abnehmen, Hälften trennen. Die Grundplatte wird dabei nicht zerlegt.
- **Hauptzahnrad tauschen:** wie beim Diff das Gehäuse abnehmen und öffnen, E2 mit Lagerbock herausnehmen, Kegelritzel und hinteres Lager nach hinten abziehen, dann GB5 und GB3 nach hinten abziehen. Der Lagerbock bleibt dabei auf E2.

## Fräsbarkeit (MECH-HAC-013, MECH-HAC-022)

- **Dämpferbrücke:** 2,5D, fräsgerecht (siehe oben).
- **Querlenkerböcke:** Profil (YZ) in X extrudiert, Stiftloch in X, Innenradien ≥ 1,55 mm; Einsatzbohrungen von unten. Zwei Aufspannungen.
- **Lagerbock:** Prüfskript 2,5D: nur achsparallele Ebenen und Zylinder, kleinster Radius 1,6 mm (Verrundung 1,5 mm als Zylinder in X). Drei Aufspannungen (vorne, unten, hinten). Kein Alu-Teil vorgesehen.
- **Radträger:** **nicht 2,5D** (21 schräge Flächen durch Vorspur 2° in der Nabe). Grund: Vorspur fest im Radträger (MECH-HAC-008). Für Alu wäre die Nabe ohne Vorspur und die Vorspur über eine Scheibe denkbar (Phase 3).
- **Querlenker:** 2,5D in X, aber kein Alu-Teil vorgesehen (Sollbruchstelle).

## Parametrik für das Vorderachsgetriebe (MECH-HAC-023, KANN)

Das Getriebegehäuse hängt an `achse_x`, `antrieb_z`, den Skelett-Maßen des Antriebsstrangs (`n2_rand_y`, `n2_l`, `getriebe_eingang`, `e2_lager_*`, `kardan_*`) und den Parametern `ha_gh_*`, `ha_diff_*`, `ha_e2_*`, `ha_od_*`, `ha_gp_getriebe_*`. Für vorne (4WD, Phase 2): Gehäuse an der Ebene X = 0 spiegeln (alle Lagen über −`achse_x` → +`achse_x`), Ritzelhals zeigt nach hinten zur Kardanwelle, Turm für die Dämpferbrücke nach vorne. Vorne sitzt kein Zahnrad zwischen den Lagern; der Lagerbock entfällt dort bzw. wird zum kurzen Lagerhals. Das Tellerrad sitzt vorne gespiegelt (`ha_tellerrad_y0`).

## Messpunkte

Fast alle Maße sind seit dem 2026-12-10 gemessen. Offen:

1. **Tellerrad GB4 und Hauptzahnrad GB5:** Breite des Tellerrads quer (`ha_tellerrad_b`, Hüllkörper 4 mm); Durchmesser der Nabe von GB5 an der Seite zum hinteren Lager (liegt sie nur am Innenring an, ca. Ø ≤ 7?) und Durchmesser des runden Ansatzes am Kegelritzel GB2 (für einen späteren Anschlag nach hinten).
2. **Kugelköpfe, Pfannen, Spannschloss 54539:** Kugelhöhe (`ha_kugel_h`), Pfannen (`ha_pfanne_d`, `ha_pfanne_ueber`), Verstellweg (`ha_sturzstange_verstell`), Länge 50,85 mm Kugelmitte–Kugelmitte einstellbar?
3. **CVA-Dämpfer:** Stiel am Auge (`ha_d_stiel_d`, vorläufig Ø 6) und Augenmitte bis Körper (`ha_d_auge_l`, 10). Die Distanz `ha_d_spalt` 1,5 mm hängt davon ab.
4. **Gewindeeinsätze MP-JET M3 kurz:** Bohrung und Länge (`ha_einsatz_d`, `ha_einsatz_t`).
5. 🔧 **Probedruck:** Lagersitz-Passung (`ha_lager_spiel`).
6. 🔧 **Probelauf Getriebe von Hand:** Zahneingriff (Passscheiben `ha_e2_scheibe`, `ha_diff_spalt`). Festlager an der Lippe des Lagerbocks: E2 axial mit ca. 40 N **nach vorne** belasten, auch nach 24 h bei ca. 60 °C, Verschiebung ≤ 0,05 mm (Abnahme); 40 N **nach hinten** zur Information messen, das Festlager ist nach Nutzerentscheidung 2026-12-12 einseitig. Becherschulter streift nicht am Außenring.
7. 🔧 **Beim ersten Zusammenbau:** Knochen in Fahrlage und über den Federweg (Lage der Radachse geschätzt), Wellenwinkel 30° ausgefedert, Freigang Querlenker ↔ Becher N1 (0,72 mm) und ↔ Rad (1,10 mm).

## Vorgaben an die nächsten Baugruppen

> ⚠️ **Schutz vor drehenden Teilen:** Mitnehmer GB3 und Hauptzahnrad GB5 zwischen den E2-Lagern liegen außerhalb des Getriebegehäuses und sind erst mit der Zahnradabdeckung aus „Mittelantrieb“ geschützt. Die Hinterachse darf vorher **nicht angetrieben** werden (auch nicht im Tischtest).

- **Mittelantrieb:**
  - Zahnradraum zwischen den E2-Lagern X −105,1…−86,4 (18,7 mm), darin GB3 und GB5 (Zahnebene X −99,1). Kein Platz für eine Rutschkupplung (v1 ohne).
  - Der **Lagerbock** (X −109,25…−80,9, Y ±18,3, Z 29…64,15; Fuß und Schienen unter GB5 bis Z 37,3) liegt in der Hülle der Zahnradabdeckung. Die Abdeckung muss ihn umschließen oder integrieren, die zwei Schrauben M3 × 35 von vorne (Y ±12,5 / Z 32,2) zugänglich lassen und vor den Schraubenaugen einen Schrauben- und Werkzeugweg von ca. 40 mm in X freihalten (links ist dieser Weg nur ohne Akku frei, Vorgabe auch an „Elektronikhalter“: Akkuanschlag nicht näher als X −30) und darf ihn nicht berühren. Der Motor hält 2,95 mm zum Lagerring (Skelett-Lage, 25Z); bei kleineren Ritzeln wird es enger (Motor näher an E2), das prüft „Mittelantrieb“.
  - Die Rückwand der Abdeckung liegt am Ritzelhals (Ø 24,8, Vorderkante X −105,1) bzw. an der Trommel.
  - `ha_ma_*` und der Freischnitt Ritzel (aus Mittelantrieb Version 9) nachziehen oder entfernen.
  - Die Ableitung der Hinterachse im Mittelantrieb steht auf v12 und ist veraltet; sie muss wie hier neu angelegt werden.
- **Karosseriehalter und Rammschutz:** Dämpferbrücke jetzt bis Z 117,3 (vorher 108,9), Dämpfer X −175,3…−157,3 / |Y| 45,9…81,7 / Z 23,8…113,8 (vorher bis Z 109). Lochbilder Rammschutz und Karosseriehalter (X −169,35) liegen 6,6 mm hinter der Brücke (vorher 6,85). Karosseriehöhe über den Dämpfern prüfen.
- **Vorderachse:** gleiche Bauart möglich; das Getriebe lässt sich spiegeln, siehe oben.

## Parameterliste (Benutzerparameter)

265 Benutzerparameter mit Präfix `ha_`, jeder mit Kommentar (Quelle; „gemessen“, „belegt“, „vorläufig“, „geschätzt“ oder „abgeleitet“). Skelett-Parameter stehen ohne `_Ref`/`_Ref1`. Werte in Konstruktionslage, direkt aus Fusion ausgelesen (Version 16). Die `ha_kn_*` sind Hilfsgrößen der Knochen-Rechnung (ohne Einheit, Zahlenwert in mm). **Prüfmaße** (`ha_radhub`, `ha_gelenk_*`, `ha_rand_abstand`, `ha_knochen_*`, `ha_wellenwinkel`, `ha_vorspur_ist`, `ha_sturz_ist`, `ha_daempfer_reserve`, `ha_hebel`, `ha_hals_l`, `ha_rk_luft`, `ha_e2_tr_luft`, `ha_e2_lager_frei`, `ha_hz_raum`, `ha_hz_fehl`, `ha_diff_lippe`, `ha_lb_lippe`) steuern nichts im Modell. Kommentare aus Fassung 1 sind teilweise noch ohne Umlaute geschrieben.

| Parameter | Ausdruck | Wert | Kommentar |
|---|---|---|---|
| `ha_ql_y` | `35 mm` | 35,00 mm | Schnittstelle Grundplatte v11: Querlenkerbock Mitte Fussflaeche quer (= ql_y, Schnittstellenblatt), belegt durch Grundplatte; Wert uebernommen, weil die Grundplatte keine Favoriten-Parameter hat |
| `ha_ql_dx` | `18 mm` | 18,00 mm | Schnittstelle Grundplatte v11: Mitte Fussflaeche vor/hinter der Achse (= ql_dx), Stuetzweite 2*ha_ql_dx = 36 mm (MECH-HAC-006) |
| `ha_ql_fuss_l` | `10 mm` | 10,00 mm | Schnittstelle Grundplatte v11: Fussflaeche Querlenkerbock laengs (= ql_l) |
| `ha_ql_fuss_b` | `16 mm` | 16,00 mm | Schnittstelle Grundplatte v11: Fussflaeche Querlenkerbock quer (= ql_b) |
| `ha_gp_paar_d` | `9 mm` | 9,00 mm | Schnittstelle Grundplatte v11: Lochabstand Zweierlochbild (= gp_paar_d) |
| `ha_gp_getriebe_dx` | `19 mm` | 19,00 mm | Schnittstelle Grundplatte v11: Getriebe-Lochbild vor/hinter der Achse (= gp_getriebe_dx, X -152/-114) |
| `ha_gp_getriebe_y` | `18 mm` | 18,00 mm | Schnittstelle Grundplatte v11: Getriebe-Lochbild quer (= gp_getriebe_y) |
| `ha_od_luft` | `1 mm` | 1,00 mm | Schnittstelle Grundplatte v11: Oberdeck 1 mm ueber der Zahnradabdeckung (= od_luft) |
| `ha_od_z` | `antrieb_z + abdeckung_r + ha_od_luft` | 84,20 mm | abgeleitet: Unterkante Oberdeck = od_z Grundplatte (84,2 mm), Auflagehoehe der Gehaeuse-Pfosten (MECH-HAC-003) |
| `ha_od_dx` | `18 mm` | 18,00 mm | Schnittstelle Grundplatte v11: Oberdeck-Loecher 18 mm vor der Hinterachse (= od_getriebe_dx, X -115) |
| `ha_od_y` | `5 mm` | 5,00 mm | Schnittstelle Grundplatte v11: Oberdeck-Loecher quer (= od_loch_y) |
| `ha_bohrung` | `3.2 mm` | 3,20 mm | Bohrung M3 im Druck (+0,2 mm, MECH-HAC-015) |
| `ha_einsatz_d` | `4 mm` | 4,00 mm | Gewindeeinsatz M3 kurz (Stueckliste Pos. 30): Bohrung, vorlaeufig wie Grundplatte (akku_einsatz_d), bei Lieferung messen |
| `ha_einsatz_t` | `6 mm` | 6,00 mm | Gewindeeinsatz M3 kurz: Bohrtiefe, vorlaeufig wie Grundplatte (akku_einsatz_t), bei Lieferung messen |
| `ha_kopf_d` | `6 mm` | 6,00 mm | Senkung fuer M3-Zylinderkopf (dk 5,5 mm + Spiel) |
| `ha_lager_spiel` | `0.1 mm` | 0,10 mm | Passung Lagersitz: Zugabe auf den Durchmesser, vorlaeufig, per Probedruck einstellen (MECH-HAC-015) |
| `ha_lager_wand` | `2 mm` | 2,00 mm | Mindestwand an Lagersitzen (MECH-HAC-015: >= 2 mm) |
| `ha_diff_lager_d` | `12 mm` | 12,00 mm | Diff-Lager 8x12x3,5 (Stueckliste Pos. 14): Aussendurchmesser, belegt (Lindinger), am Teil pruefen |
| `ha_diff_lager_b` | `3.5 mm` | 3,50 mm | Diff-Lager 8x12x3,5: Breite 3,5 mm (Normlager, Datenblatt) |
| `ha_diff_lager_y` | `ha_diff_koerper_y + ha_diff_spalt + ha_diff_lager_b / 2` | 12,45 mm | abgeleitet: Diff-Lager Mitte quer; Lager auf der Nabe, ha_diff_spalt neben dem Diff-Gehäuse |
| `ha_diff_versatz` | `0 mm` | 0,00 mm | Zahneingriff: Verschiebung des Diffs quer (Distanzscheiben-Sitz, Tellerrad zum Kegelritzel), vorlaeufig 0, nach Probelauf einstellen (MECH-HAC-002) |
| `ha_diff_durchf_d` | `9 mm` | 9,00 mm | Durchfuehrung Diff-Abtrieb in der Seitenwand (Lippe vor dem Diff-Lager), vorlaeufig: Nabe 8 mm + Luft |
| `ha_tellerrad_d` | `39.5 mm` | 39,50 mm | Tellerrad GB4: Außendurchmesser 39,5 mm, 39 Z, gemessen 2026-12-10 [M1 § 2] |
| `ha_zahn_luft` | `1.5 mm` | 1,50 mm | Luft zwischen drehenden Zahnraedern und Gehaeusewand, Annahme |
| `ha_zahnraum_d` | `ha_tellerrad_d + 2 * ha_zahn_luft` | 42,50 mm | abgeleitet: Zahnraum um Tellerrad/Diff |
| `ha_gh_wand` | `2.5 mm` | 2,50 mm | Getriebegehaeuse: Wand um den Zahnraum (>= 1,2 mm Druck) |
| `ha_gh_trommel_d` | `ha_zahnraum_d + 2 * ha_gh_wand` | 47,50 mm | abgeleitet: Aussendurchmesser Diff-Trommel |
| `ha_n2_boden` | `n2_l - gelenk_becher` | 10,84 mm | abgeleitet: Diff-Becher N2, Kreuzstift bis Becherboden (Becherlänge 17,4 gemessen minus Kreuzstift unter dem Rand) |
| `ha_n2_d` | `gelenk_becher_d` | 17,00 mm | Diff-Becher N2: Außendurchmesser 17 mm, gemessen 2026-12-10 [M1] (= gelenk_becher_d Skelett) |
| `ha_n2_luft` | `0.5 mm` | 0,50 mm | Luft Gehaeuse-Seitenwand zum drehenden Becher N2, Annahme |
| `ha_gh_y` | `n2_rand_y - n2_l - ha_n2_luft` | 16,10 mm | abgeleitet: Außenfläche Gehäuse quer = Becherboden N2 (Rand Y 34 minus Länge 17,4, gemessen) minus ha_n2_luft |
| `ha_gh_x_hinten` | `-achse_x - ha_gh_trommel_d / 2` | −156,75 mm | abgeleitet: Rueckseite Getriebegehaeuse (Anlage Daempferbruecke) |
| `ha_gh_x_vorne` | `-achse_x + ha_gh_trommel_d / 2` | −109,25 mm | abgeleitet: Vorderseite Getriebegehaeuse (ohne Lagerhals) |
| `ha_gh_fuss_l` | `9 mm` | 9,00 mm | Getriebegehaeuse: Fuss laengs vorn und hinten um die Lochbilder (Einsatz + Wand) |
| `ha_gh_fuss_z` | `50 mm` | 50,00 mm | Getriebegehaeuse: Oberkante der Fuesse (verbindet Lochbild und Trommel) |
| `ha_e2_lager_d` | `11 mm` | 11,00 mm | Lager 5x11x4 (Pos. 14) fuer E2: Aussendurchmesser belegt (Lindinger), am Teil pruefen |
| `ha_e2_lager_b` | `e2_lager_b` | 4,00 mm | Lager 5x11x4: Breite 4 mm (Normlager, = e2_lager_b Skelett) |
| `ha_e2_einbau` | `getriebe_eingang - e2_lager_h_ab - ha_e2_lager_b / 2` | 25,90 mm | abgeleitet aus Messung: Diff-Achse bis Mitte hinteres E2-Lager (68,4 - 40,5 - 2 = 25,9 mm); Zahneingriff über Passscheibe ha_e2_scheibe einstellen (MECH-HAC-002) |
| `ha_e2_lagerabstand` | `ha_e2v_x + achse_x - ha_e2_einbau` | 22,70 mm | abgeleitet: Lagerabstand E2 Mitte-Mitte (hinteres Lager im Gehaeuse, vorderes im Lagerbock; dazwischen spaeter Hauptzahnrad/Rutschkupplung, Nutzerentscheidung 2026-11-01) |
| `ha_e2_lippe` | `0 mm` | 0,00 mm | Lippe zahnradseitig vor dem hinteren E2-Lager (Gehäuse): 0 = weggelassen (Nutzerentscheidung 2026-11-01 nach Review 2). Getrennt davon die Lippe vorne am Lagerbock (Festlager, ha_lb_lippe, Fassung 2). Wert > 0 kostet Zahnradraum |
| `ha_e2_durchf_d` | `8 mm` | 8,00 mm | Durchführung E2 in der Lippe vorne am Lagerbock: Ø 8 um die Becherschulter Ø 7 (gemessen), Lippe liegt nur am Außenring an; im Gehäuse wirkt sie nur bei ha_e2_lippe > 0 |
| `ha_ritzel_d` | `16.8 mm` | 16,80 mm | Kegelritzel GB2: Außendurchmesser 16,8 mm, 15 Z, gemessen 2026-12-10 [M1 § 1] |
| `ha_ritzel_raum_l` | `ha_e2_einbau - ha_e2_lager_b / 2` | 23,90 mm | abgeleitet: Ritzelraum von der Diff-Achse bis zum hinteren E2-Lager |
| `ha_gh_hals_d` | `ha_e2_lager_d + ha_lager_spiel + 2 * ha_lager_wand` | 15,10 mm | abgeleitet: Aussendurchmesser Lagerhals/Tunnel E2 |
| `ha_gh_hals_x` | `-achse_x + ha_e2_einbau + ha_e2_lager_b / 2 + ha_e2_lippe` | −105,10 mm | abgeleitet: Vorderkante Lagerhals E2 = Vorderseite hinteres E2-Lager + ha_e2_lippe (seit Review 2 ohne Lippe) |
| `ha_hals_l` | `ha_gh_hals_x - rk_x_hinten` | −0,00 mm | Pruefmass: Lagerhals (hinteres E2-Lager, ggf. mit Lippe) im Bauraum der Rutschkupplung (X ab rk_x_hinten) |
| `ha_rk_luft` | `ha_hz_raum - e2_mitnehmer_l - rk_l_bedarf` | −14,90 mm | Prüfmaß wie rk_luft im Skelett: Rutschkupplung mit Mitnehmer zwischen den E2-Lagern; negativ, v1 fährt ohne Rutschkupplung (Nutzerentscheidung Mittelantrieb 2026-11-01) |
| `ha_od_post_l` | `9 mm` | 9,00 mm | Oberdeck-Auflage: Laenge in X (Einsatz + Wand) |
| `ha_od_post_rand` | `2.5 mm` | 2,50 mm | Oberdeck-Auflage: Wand neben den Einsaetzen |
| `ha_od_post_z` | `60 mm` | 60,00 mm | Oberdeck-Auflage: Unterkante des Pfostenblocks (verbindet mit Trommel und Tunnel) |
| `ha_turm_l` | `10 mm` | 10,00 mm | Turm fuer die Daempferbruecke: Laenge in X ab Gehaeuserueckseite |
| `ha_turm_b` | `32 mm` | 32,00 mm | Turm fuer die Daempferbruecke: Breite quer |
| `ha_turm_z` | `92 mm` | 92,00 mm | Turm fuer die Daempferbruecke: Oberkante |
| `ha_vs_hx` | `20 mm` | 20,00 mm | Verschraubung der Gehaeusehaelften hinten: X hinter der Achse |
| `ha_vs_hz` | `42 mm` | 42,00 mm | Verschraubung hinten unten: Hoehe |
| `ha_vs_oz` | `74 mm` | 74,00 mm | Verschraubung oben im Turm (hinten): Hoehe; die Verschraubung vorne oben liegt seit Review 2 Mittelantrieb (B-N2) bei ha_vs_ovx / ha_vs_ovz |
| `ha_vs_vx` | `21 mm` | 21,00 mm | Verschraubung vorne unten: X vor der Achse |
| `ha_vs_vz` | `41 mm` | 41,00 mm | Verschraubung vorne unten: Hoehe |
| `ha_vs_senk` | `3 mm` | 3,00 mm | Verschraubung unten: Tiefe der Kopfsenkung (M3 x 25) |
| `ha_vs_senk_turm` | `2 mm` | 2,00 mm | Verschraubung im Turm: Tiefe der Kopfsenkung (M3 x 20) |
| `ha_vs_senk_post` | `1.2 mm` | 1,20 mm | Verschraubung vorne oben: Tiefe der Kopfsenkung (M3 x 14); 1,2 mm, damit die Senkung ha_vs_ov_wand Abstand zum Oberdeck-Einsatz haelt; Kopf steht 1,8 mm ueber dem Block, ausserhalb der Trommel (B-N2) |
| `ha_vs_einsatz_t` | `7 mm` | 7,00 mm | Verschraubung: Tiefe der Einsatzbohrung in der rechten Haelfte |
| `ha_db_sy` | `10 mm` | 10,00 mm | Daempferbruecke: Schrauben quer |
| `ha_db_sz_u` | `36 mm` | 36,00 mm | Daempferbruecke: untere Schrauben, Hoehe |
| `ha_db_sz_o` | `86 mm` | 86,00 mm | Daempferbruecke: obere Schrauben (Turm), Hoehe |
| `ha_sturz` | `-1 deg` | −1,00° | Sturz statisch, vorlaeufig -1 Grad (MECH-HAC-009), Einstellung ueber die Sturzstange |
| `ha_vorspur` | `2 deg` | 2,00° | Vorspur je Rad fest ueber den Radtraeger, vorlaeufig 2 Grad (MECH-HAC-008) |
| `ha_n1_becher_l` | `18 mm` | 18,00 mm | Radachse N1: Becherlänge 18 mm, gemessen 2026-12-10 [M1 § 5] |
| `ha_n1_becher_d` | `gelenk_becher_d` | 17,00 mm | Radachse N1: Becher-Außendurchmesser 17 mm, gemessen 2026-12-10 [M1 § 5] |
| `ha_n1_welle_d` | `5 mm` | 5,00 mm | Radachse N1: Wellendurchmesser 5 mm, belegt (Lager 5x11, 1:1-Zeichnung 4,98 mm) |
| `ha_n1_welle_l` | `14 mm` | 14,00 mm | Radachse N1: Wellenabschnitt Becherboden bis Gewinde, glatt ca. 14 mm, gemessen 2026-12-10 [M1 § 5] |
| `ha_n1_gewinde_d` | `4 mm` | 4,00 mm | Radachse N1: Gewinde M4 x 11 am Ende, gemessen 2026-12-10 [M1 § 5] |
| `ha_u_rad` | `rad_y - antriebswelle_h_y - ( ha_n1_becher_l - gelenk_becher )` | 8,60 mm | abgeleitet: Becherboden N1 bis Radmitte entlang der Achse |
| `ha_p_abst` | `ha_u_rad + ha_n1_becher_l - gelenk_becher` | 20,04 mm | abgeleitet: Radmitte bis Kreuzstift der Antriebswelle im Becher N1 |
| `ha_radlager_d` | `11 mm` | 11,00 mm | Radlager 5x11x4 (Pos. 14): Aussendurchmesser belegt, am Teil pruefen |
| `ha_radlager_b` | `4 mm` | 4,00 mm | Radlager 5x11x4: Breite 4 mm (Normlager, Datenblatt) |
| `ha_radlager_abstand` | `7.7 mm` | 7,70 mm | Radträger: Lagerabstand Mitte-Mitte; aus Messung: Becherende N1 bis Innenseite Sechskant B4 11,7 mm [M1 § 5] = Abstand + Lagerbreite (MECH-HAC-008) |
| `ha_radlager_steg_d` | `8 mm` | 8,00 mm | Radtraeger: Bohrung im Steg zwischen den Lagern (Welle 5 mm) |
| `ha_rt_spalt` | `0.5 mm` | 0,50 mm | Radtraeger: Lager steht 0,5 mm ueber die Nabe vor (Abstand zum drehenden Becher bzw. Mitnehmer) |
| `ha_rt_lager_wand` | `2.5 mm` | 2,50 mm | Radtraeger: Wand um die Lagersitze (>= 2 mm) |
| `ha_rt_boss_d` | `ha_radlager_d + ha_lager_spiel + 2 * ha_rt_lager_wand` | 16,10 mm | abgeleitet: Aussendurchmesser Lagernabe Radtraeger |
| `ha_u_nabe` | `ha_radlager_abstand + ha_radlager_b` | 11,70 mm | abgeleitet: Becherboden N1 bis Anlage Sechskant-Mitnehmer |
| `ha_rt_b_dy` | `-12 mm` | −12,00 mm | Radtraeger: unterer Anlenkpunkt (Bolzen zum Querlenker) quer zur Radmitte, im Radtraegersystem, aus Kinematikrechnung |
| `ha_rt_b_dz` | `-16.5 mm` | −16,50 mm | Radtraeger: unterer Anlenkpunkt Hoehe zur Radmitte (Freigang Querlenker zum Becher N1 beim Ausfedern) |
| `ha_rt_e_dx` | `-10 mm` | −10,00 mm | Radtraeger: Kugelmitte Sturzstange laengs zur Radmitte |
| `ha_rt_e_dy` | `-27 mm` | −27,00 mm | Radtraeger: Kugelmitte Sturzstange quer zur Radmitte (innerhalb der Felgeninnenseite) |
| `ha_rt_e_dz` | `22.5 mm` | 22,50 mm | Radtraeger: Kugelmitte Sturzstange Hoehe zur Radmitte, aus Kinematikrechnung |
| `ha_rt_lasche_d` | `8 mm` | 8,00 mm | Radtraeger: Lasche unten, Durchmesser um den Bolzen |
| `ha_rt_lasche_b` | `8 mm` | 8,00 mm | Radtraeger: Lasche unten, Breite in X |
| `ha_lasche_spalt` | `0.2 mm` | 0,20 mm | Spiel Lasche Radtraeger in der Gabel des Querlenkers je Seite |
| `ha_rt_steg_b` | `8 mm` | 8,00 mm | Radtraeger: Stege Breite in X |
| `ha_rt_e_lug` | `8 mm` | 8,00 mm | Radtraeger: Block fuer den Kugelkopf oben (Kantenlaenge) |
| `ha_felge_innen_d` | `52 mm` | 52,00 mm | Rad: Innendurchmesser Felge 52 mm (Raum für den Radträger), gemessen 2026-12-10 [M1 § 6] |
| `ha_kugel_h` | `6 mm` | 6,00 mm | Kugelkopf 5 mm (Tamiya): Kugelmitte ueber Auflageflaeche, vorlaeufig, am Teil messen |
| `ha_pfanne_d` | `9 mm` | 9,00 mm | Kugelpfanne/Sturzstange: Huellkoerper-Durchmesser, vorlaeufig |
| `ha_pfanne_ueber` | `4.5 mm` | 4,50 mm | Kugelpfanne: Ueberstand ueber die Kugelmitte, vorlaeufig |
| `ha_ql_z` | `40 mm` | 40,00 mm | Querlenkerachse innen: Höhe (Stift im Bock), aus Kinematikrechnung (Gelenkabstand N3 nahezu konstant); Fassung 2 geprüft: 39/38 mm bringen keinen Freigang zum Becher N1, bleibt 40 |
| `ha_stift_d` | `3 mm` | 3,00 mm | Querlenkerachse: Stahlstift ISO 2338 3 m6 (MECH-HAC-007) |
| `ha_stift_spiel_bock` | `0.1 mm` | 0,10 mm | Querlenkerachse: Spiel im Bock (Stift fest), per Probedruck einstellen |
| `ha_stift_l` | `40 mm` | 40,00 mm | Querlenkerachse: Stiftlaenge 40 mm (ISO 2338 3 x 40) |
| `ha_stift_luft` | `0.25 mm` | 0,25 mm | Querlenkerachse: Axialluft des Stifts je Ende im Sackloch |
| `ha_ql_axial` | `0.5 mm` | 0,50 mm | Querlenker: Axialspiel zwischen Rohr und Bock je Seite |
| `ha_ql_rohr_d` | `7 mm` | 7,00 mm | Querlenker: Rohr um die Achse innen |
| `ha_ql_rohr_l` | `2 * ha_ql_dx - ha_ql_fuss_l - 2 * ha_ql_axial` | 25,00 mm | abgeleitet: Rohrlaenge zwischen den Boecken |
| `ha_stift_t` | `( ha_stift_l + 2 * ha_stift_luft - ha_ql_rohr_l - 2 * ha_ql_axial ) / 2` | 7,25 mm | abgeleitet: Sacklochtiefe des Stifts je Bock |
| `ha_ql_dicke` | `5 mm` | 5,00 mm | Querlenker: Plattendicke (Sollbruchstelle, MECH-HAC-016) |
| `ha_ql_y1` | `20 mm` | 20,00 mm | Querlenker: breiter innerer Teil bis 20 mm vom Rohr |
| `ha_ql_wange` | `5 mm` | 5,00 mm | Querlenker: Wange der Gabel aussen |
| `ha_ql_gabel_b` | `ha_rt_lasche_b + 2 * ha_lasche_spalt + 2 * ha_ql_wange` | 18,40 mm | abgeleitet: Breite der Gabel aussen |
| `ha_ql_gabel_d` | `8 mm` | 8,00 mm | Querlenker: Gabel, Durchmesser um den Bolzen |
| `ha_ql_schlitz` | `7 mm` | 7,00 mm | Querlenker: Schlitz fuer die Radtraeger-Lasche, Tiefe ab Bolzenmitte |
| `ha_ql_bock_d` | `ha_ql_fuss_b` | 16,00 mm | Querlenkerbock: Rundung um den Stift (tangential an die Fussbreite) |
| `ha_db_dicke` | `6 mm` | 6,00 mm | Daempferbruecke: Plattendicke (MECH-HAC-013), Alu spaeter gleich |
| `ha_sl_c_y` | `29 mm` | 29,00 mm | Sturzstange: innere Kugelmitte quer (an der Daempferbruecke), aus Kinematikrechnung |
| `ha_sl_c_z` | `78 mm` | 78,00 mm | Sturzstange: innere Kugelmitte Hoehe, aus Kinematikrechnung |
| `ha_sl_c_x` | `ha_gh_x_hinten + ha_kugel_h` | −150,75 mm | abgeleitet: innere Kugelmitte laengs (Kugelkopf auf der Vorderseite der Bruecke) |
| `ha_ql_dl` | `42.72 mm` | 42,72 mm | Dämpfer unten: Lage auf dem Querlenker ab der Achse (bestimmt das Hebelverhältnis); Fassung 2: 42,72 mm, damit der gemessene Hub 27 mm den Federweg 41 mm begrenzt (Reserve ca. 0,15 mm, Hebel ca. 1,53) |
| `ha_ql_dl_z` | `-2 mm` | −2,00 mm | Dämpfer unten: Versatz senkrecht zur Querlenkerebene, -2 mm (Lasche tiefer, Freigang zum Becher N1 beim Ausfedern) |
| `ha_dl_lasche` | `8 mm` | 8,00 mm | Querlenker: Daempferlasche, Querschnitt |
| `ha_d_auge_d` | `daempfer_auge_d` | 7,00 mm | CVA-Dämpfer: Auge außen Ø 7 mm, gemessen 2026-12-10 [M1 § 7] (= daempfer_auge_d Skelett) |
| `ha_d_auge_b` | `4 mm` | 4,00 mm | CVA-Dämpfer: Auge Breite 4 mm, Bohrung 4 mm, gemessen 2026-12-10 [M1 § 7] |
| `ha_d_auge_l` | `10 mm` | 10,00 mm | CVA-Daempfer: Augenmitte bis Koerper/Federteller, vorlaeufig (Skelett: Augen 20 mm gesamt) |
| `ha_d_spalt` | `1.5 mm` | 1,50 mm | Dämpfer: Distanz zwischen Auge und Anlage (Scheiben bzw. Distanzhülse M3); 1,5 mm, weil das gemessene Auge nur 4 mm breit ist und der Stiel (Ø 6, vorläufig) sonst an Brücke und Querlenker anliegt |
| `ha_d_x` | `ha_gh_x_hinten - ha_db_dicke - ha_d_spalt - ha_d_auge_b / 2` | −166,25 mm | abgeleitet: Daempferebene laengs (hinter der Bruecke, wie TT-02B) |
| `ha_daempfer_l_aus` | `daempfer_aus` | 95,00 mm | CVA-Dämpfer hinten: Augenabstand ausgefedert 95 mm, gemessen 2026-12-10 [M1 § 7] (= daempfer_aus Skelett) |
| `ha_daempfer_hub` | `daempfer_hub` | 27,00 mm | CVA-Dämpfer hinten: Hub 27 mm (95 aus / 68 ein), gemessen 2026-12-10 [M1 § 7] (= daempfer_hub Skelett) |
| `ha_du_y` | `51.7 mm` | 51,70 mm | Daempfer oben: Lage quer an der Bruecke (oben nach innen geneigt wie TT-02B) |
| `ha_hebel_min` | `1.5` | 1,50 | Mindest-Hebelverhältnis Rad:Dämpfer 1,5 (Nutzerentscheidung 2026-12-10, MECH-HAC-010; vorher aus der Anleitung geschätzter TT-02B-Wert) |
| `ha_sturzstange_verstell` | `3 mm` | 3,00 mm | Sturzstange: Verstellweg je Richtung (Spannschloss, Gewinde), vorlaeufig, am Teil pruefen (MECH-HAC-009) |
| `ha_dphi_aus` | `-14.7495 deg` | −14,75° | Prüfstellung ausgefedert: Querlenkerwinkel, so bestimmt, dass ha_radhub = -ausfederweg_h (-13,67 mm, Prüfskript) |
| `ha_dphi_ein` | `26.8042 deg` | 26,80° | Prüfstellung eingefedert: Querlenkerwinkel, so bestimmt, dass ha_radhub = +einfederweg_h (+27,33 mm, Prüfskript) |
| `ha_ql_dphi` | `0 deg` | 0,00° | Stellung der Aufhaengung: Querlenkerdrehung gegen Konstruktionslage (0 = Konstruktionslage, ha_dphi_aus, ha_dphi_ein) |
| `ha_b0_y` | `rad_y + ha_rt_b_dy * cos(ha_sturz) - ha_rt_b_dz * sin(ha_sturz)` | 91,71 mm | abgeleitet: unterer Anlenkpunkt quer in Konstruktionslage |
| `ha_b0_z` | `rad_z + ha_rt_b_dy * sin(ha_sturz) + ha_rt_b_dz * cos(ha_sturz)` | 25,21 mm | abgeleitet: unterer Anlenkpunkt Hoehe in Konstruktionslage |
| `ha_ql_l` | `sqrt(( ha_b0_y - ha_ql_y ) ^ 2 + ( ha_b0_z - ha_ql_z ) ^ 2)` | 58,61 mm | abgeleitet: Querlenkerlaenge Achse innen bis Bolzen aussen |
| `ha_ql_phi0` | `atan(( ha_b0_z - ha_ql_z ) / ( ha_b0_y - ha_ql_y ))` | −14,61° | abgeleitet: Querlenkerwinkel in Konstruktionslage (negativ = aussen tiefer) |
| `ha_ql_phi` | `ha_ql_phi0 + ha_ql_dphi` | −14,61° | abgeleitet: Querlenkerwinkel in der aktuellen Stellung |
| `ha_b_y` | `ha_ql_y + ha_ql_l * cos(ha_ql_phi)` | 91,71 mm | abgeleitet: Bolzen aussen quer (Stellung) |
| `ha_b_z` | `ha_ql_z + ha_ql_l * sin(ha_ql_phi)` | 25,21 mm | abgeleitet: Bolzen aussen Hoehe (Stellung) |
| `ha_e0_y` | `rad_y + ha_rt_e_dy * cos(ha_sturz) - ha_rt_e_dz * sin(ha_sturz)` | 77,40 mm | abgeleitet: Kugel Radtraeger quer in Konstruktionslage |
| `ha_e0_z` | `rad_z + ha_rt_e_dy * sin(ha_sturz) + ha_rt_e_dz * cos(ha_sturz)` | 64,47 mm | abgeleitet: Kugel Radtraeger Hoehe in Konstruktionslage |
| `ha_sl_lp` | `sqrt(( ha_e0_y - ha_sl_c_y ) ^ 2 + ( ha_e0_z - ha_sl_c_z ) ^ 2)` | 50,25 mm | abgeleitet: Sturzstange, Laenge in der YZ-Ebene (fest ueber die Stellung) |
| `ha_rt_re` | `sqrt(( ha_rt_e_dy - ha_rt_b_dy ) ^ 2 + ( ha_rt_e_dz - ha_rt_b_dz ) ^ 2)` | 41,79 mm | abgeleitet: Abstand Bolzen - Kugel am Radtraeger |
| `ha_rt_brel` | `180 deg - atan(( ha_rt_e_dz - ha_rt_b_dz ) / ( ha_rt_b_dy - ha_rt_e_dy ))` | 111,04° | abgeleitet: Richtung Bolzen -> Kugel im Radtraegersystem (gilt fuer ha_rt_b_dy > ha_rt_e_dy) |
| `ha_bc_d` | `sqrt(( ha_sl_c_y - ha_b_y ) ^ 2 + ( ha_sl_c_z - ha_b_z ) ^ 2)` | 81,97 mm | abgeleitet: Abstand Bolzen - innere Kugel (Stellung) |
| `ha_bc_g` | `180 deg - atan(( ha_sl_c_z - ha_b_z ) / ( ha_b_y - ha_sl_c_y ))` | 139,91° | abgeleitet: Richtung Bolzen -> innere Kugel (Stellung) |
| `ha_rt_kappa` | `ha_bc_g - acos(( ha_rt_re ^ 2 + ha_bc_d ^ 2 - ha_sl_lp ^ 2 ) / ( 2 * ha_rt_re * ha_bc_d )) - ha_rt_brel` | −1,00° | abgeleitet: Drehung des Radtraegers um X (Stellung, Viergelenk Querlenker/Sturzstange) |
| `ha_w_y` | `ha_b_y - ha_rt_b_dy * cos(ha_rt_kappa) + ha_rt_b_dz * sin(ha_rt_kappa)` | 104,00 mm | abgeleitet: Radmitte quer (Stellung); Konstruktionslage = rad_y |
| `ha_w_z` | `ha_b_z - ha_rt_b_dy * sin(ha_rt_kappa) - ha_rt_b_dz * cos(ha_rt_kappa)` | 41,50 mm | abgeleitet: Radmitte Hoehe (Stellung); Konstruktionslage = rad_z |
| `ha_radhub` | `ha_w_z - rad_z` | 0,00 mm | Pruefmass: Radhub gegen Konstruktionslage (+ = eingefedert) |
| `ha_p_x` | `-achse_x - ha_p_abst * sin(ha_vorspur)` | −133,70 mm | abgeleitet: Kreuzstift N3 im Becher N1, laengs (Stellung) |
| `ha_p_y` | `ha_w_y - ha_p_abst * cos(ha_vorspur) * cos(ha_rt_kappa)` | 83,97 mm | abgeleitet: Kreuzstift N3 aussen, quer (Stellung) |
| `ha_p_z` | `ha_w_z - ha_p_abst * cos(ha_vorspur) * sin(ha_rt_kappa)` | 41,85 mm | abgeleitet: Kreuzstift N3 aussen, Hoehe (Stellung) |
| `ha_gelenk_l` | `sqrt(( ha_p_x + achse_x ) ^ 2 + ( ha_p_y - diff_abtrieb_y ) ^ 2 + ( ha_p_z - antrieb_z ) ^ 2)` | 58,43 mm | Pruefmass: Abstand der Kreuzstifte von N3 (Diff-Becher bis Becher N1) in der Stellung (MECH-HAC-011) |
| `ha_gelenk_dl` | `ha_gelenk_l - antriebswelle_h_l` | −0,07 mm | Prüfgröße: Abstand der Kreuzstifte bei gleicher Einstecktiefe wie im Skelett minus Knochenlänge (nur Information; Grenzen über ha_knochen_block / ha_knochen_raus) |
| `ha_wellenwinkel` | `asin(( antrieb_z - ha_p_z ) / ha_gelenk_l)` | 14,62° | Pruefmass: Neigung Antriebswelle N3 (aussen tiefer = positiv) |
| `ha_n3_wz` | `-atan(( ha_p_x + achse_x ) / ( ha_p_y - diff_abtrieb_y ))` | 0,71° | abgeleitet: Drehung Huellkoerper N3 um Z |
| `ha_vorspur_ist` | `atan(sin(ha_vorspur) / ( cos(ha_vorspur) * cos(ha_rt_kappa) ))` | 2,00° | Pruefmass: Vorspur in der Stellung (MECH-HAC-012) |
| `ha_sturz_ist` | `asin(cos(ha_vorspur) * sin(ha_rt_kappa))` | −1,00° | Pruefmass: Sturz in der Stellung (MECH-HAC-012) |
| `ha_e_x` | `-achse_x + ha_rt_e_dx` | −143,00 mm | abgeleitet: Kugel Radtraeger laengs |
| `ha_e_y` | `ha_b_y + ( ha_rt_e_dy - ha_rt_b_dy ) * cos(ha_rt_kappa) - ( ha_rt_e_dz - ha_rt_b_dz ) * sin(ha_rt_kappa)` | 77,40 mm | abgeleitet: Kugel Radtraeger quer (Stellung) |
| `ha_e_z` | `ha_b_z + ( ha_rt_e_dy - ha_rt_b_dy ) * sin(ha_rt_kappa) + ( ha_rt_e_dz - ha_rt_b_dz ) * cos(ha_rt_kappa)` | 64,47 mm | abgeleitet: Kugel Radtraeger Hoehe (Stellung) |
| `ha_sl_l` | `sqrt(( ha_e_x - ha_sl_c_x ) ^ 2 + ( ha_e_y - ha_sl_c_y ) ^ 2 + ( ha_e_z - ha_sl_c_z ) ^ 2)` | 50,85 mm | abgeleitet: Sturzstange Kugelmitte bis Kugelmitte (3D) |
| `ha_sl_wx` | `asin(( ha_e_z - ha_sl_c_z ) / ha_sl_l)` | −15,43° | abgeleitet: Drehung Huellkoerper Sturzstange um X |
| `ha_sl_wz` | `-atan(( ha_e_x - ha_sl_c_x ) / ( ha_e_y - ha_sl_c_y ))` | −9,10° | abgeleitet: Drehung Huellkoerper Sturzstange um Z |
| `ha_l_y` | `ha_ql_y + ha_ql_dl * cos(ha_ql_phi) - ha_ql_dl_z * sin(ha_ql_phi)` | 75,83 mm | abgeleitet: Daempfer unten quer (Stellung) |
| `ha_l_z` | `ha_ql_z + ha_ql_dl * sin(ha_ql_phi) + ha_ql_dl_z * cos(ha_ql_phi)` | 27,29 mm | abgeleitet: Daempfer unten Hoehe (Stellung) |
| `ha_l_aus_y` | `ha_ql_y + ha_ql_dl * cos(ha_ql_phi0 + ha_dphi_aus) - ha_ql_dl_z * sin(ha_ql_phi0 + ha_dphi_aus)` | 71,25 mm | abgeleitet: Daempfer unten quer, ausgefedert |
| `ha_l_aus_z` | `ha_ql_z + ha_ql_dl * sin(ha_ql_phi0 + ha_dphi_aus) + ha_ql_dl_z * cos(ha_ql_phi0 + ha_dphi_aus)` | 17,31 mm | abgeleitet: Daempfer unten Hoehe, ausgefedert |
| `ha_l_ein_y` | `ha_ql_y + ha_ql_dl * cos(ha_ql_phi0 + ha_dphi_ein) - ha_ql_dl_z * sin(ha_ql_phi0 + ha_dphi_ein)` | 77,18 mm | abgeleitet: Daempfer unten quer, eingefedert |
| `ha_l_ein_z` | `ha_ql_z + ha_ql_dl * sin(ha_ql_phi0 + ha_dphi_ein) + ha_ql_dl_z * cos(ha_ql_phi0 + ha_dphi_ein)` | 47,07 mm | abgeleitet: Daempfer unten Hoehe, eingefedert |
| `ha_du_z` | `ha_l_aus_z + sqrt(ha_daempfer_l_aus ^ 2 - ( ha_du_y - ha_l_aus_y ) ^ 2)` | 110,28 mm | abgeleitet: Daempfer oben Hoehe, so dass der Daempfer ausgefedert genau ha_daempfer_l_aus lang ist (Endanschlag begrenzt das Ausfedern) |
| `ha_daempfer_l_ein` | `sqrt(( ha_du_y - ha_l_ein_y ) ^ 2 + ( ha_du_z - ha_l_ein_z ) ^ 2)` | 68,15 mm | abgeleitet: Augenabstand eingefedert |
| `ha_daempfer_hub_bedarf` | `ha_daempfer_l_aus - ha_daempfer_l_ein` | 26,85 mm | Pruefmass: Daempferhub fuer den ganzen Federweg |
| `ha_daempfer_reserve` | `ha_daempfer_hub - ha_daempfer_hub_bedarf` | 0,15 mm | Pruefmass: Hub minus Bedarf, >= 0 und klein = Daempfer begrenzt den Federweg am Ende (MECH-HAC-010) |
| `ha_hebel` | `federweg_h / ha_daempfer_hub_bedarf` | 1,53 | Prüfmaß: Hebelverhältnis Rad:Dämpfer gemittelt über den Federweg hinten (federweg_h 41 mm), muss >= ha_hebel_min sein (MECH-HAC-010) |
| `ha_daempfer_l` | `sqrt(( ha_du_y - ha_l_y ) ^ 2 + ( ha_du_z - ha_l_z ) ^ 2)` | 86,43 mm | abgeleitet: Augenabstand in der Stellung |
| `ha_daempfer_w` | `90 deg + atan(( ha_l_y - ha_du_y ) / ( ha_du_z - ha_l_z ))` | 106,21° | abgeleitet: Drehung Huellkoerper Daempfer um X |
| `ha_daempfer_neig` | `90 deg - ha_daempfer_w` | −16,21° | Pruefmass: Neigung des Daempfers gegen die Senkrechte (oben nach innen = negativ) |
| `ha_d_stiel_d` | `6 mm` | 6,00 mm | CVA-Daempfer: Stiel/Kolbenstangenende am Auge, vorlaeufig |
| `ha_db_mitte_b` | `ha_turm_b` | 32,00 mm | Daempferbruecke: Breite des Mittelteils (= Turmbreite) |
| `ha_db_z_u` | `ha_db_sz_u - 5 mm` | 31,00 mm | Daempferbruecke: Unterkante (2 mm ueber der Grundplatte) |
| `ha_db_steg_h` | `14 mm` | 14,00 mm | Daempferbruecke: Breite der Stege zur Sturzstange und zum Daempfer |
| `ha_db_auge_d` | `14 mm` | 14,00 mm | Daempferbruecke: Rundung um Kugelkopf und Daempferbolzen |
| `ha_db_r` | `2 mm` | 2,00 mm | Daempferbruecke: Radius der Innenecken (fraesbar, >= 1,5 mm) |
| `ha_dl_bohr_t` | `ha_einsatz_t + 3 mm` | 9,00 mm | Querlenker: Bohrtiefe Daempferlasche (Einsatz + Freiraum fuer M3 x 14) |
| `ha_ql_platte_z` | `-2 mm - ( ha_ql_dicke - ha_ql_dicke_aussen ) / 2` | −2,75 mm | Querlenker: äußere Platte unter die Querlenkerebene versetzt (Unterseite 4,5 mm unter der Ebene wie bisher, tiefster Punkt >= 20 mm); mit dünnerer Platte entsprechend tiefer gerechnet |
| `ha_rt_verb_kurz` | `1 mm` | 1,00 mm | Radtraeger: Verbindungsstege je Seite kuerzer als die Nabe (Abstand zu Becher N1 und Mitnehmer trotz Vorspur) |
| `ha_durch` | `2 mm` | 2,00 mm | Modellierhilfe: Zugabe fuer durchgehende Schnitte und Ueberlappungen beim Vereinen (keine Wirkung auf die Bauteilmasse) |
| `ha_e2_tr_luft` | `ha_e2_einbau - ha_e2_lager_b / 2 - ha_tellerrad_d / 2` | 4,15 mm | Pruefmass: Luft Tellerrad-Aussenkreis bis hinteres E2-Lager in X, muss >= ha_zahn_luft sein (MECH-HAC-002, Review 1) |
| `ha_e2v_spalt` | `0.5 mm` | 0,50 mm | Lagerbock E2: Luft Vorderseite Lagerbock (Lippe) bis drehender Becher E2 |
| `ha_e2v_x` | `kardan_hinten_x - e2_lager_v_ab - ha_e2_lager_b / 2` | −84,40 mm | abgeleitet aus Messung: Mitte vorderes E2-Lager (Becherrand -64,6 - 17,8 - 2 = -84,4); zwischen Becher und Lager die Schulter Ø 7 x 2 von E2 |
| `ha_lb_d` | `ha_e2_lager_d + ha_lager_spiel + 2 * ha_lager_wand` | 15,10 mm | abgeleitet: Lagerbock E2, Außendurchmesser Lagerring (Wand 2 mm um den Lagersitz) |
| `ha_lb_dicke` | `ha_lb_x_vorne - ( ha_e2v_x - ha_e2_lager_b / 2 ) + ha_e2_lippe` | 5,50 mm | abgeleitet: Lagerbock E2, Dicke in X = Lippe vorne (ha_lb_lippe) + Lagersitz; zahnradseitig ha_e2_lippe |
| `ha_lb_x_vorne` | `ha_e2_becher_x - ha_e2v_spalt` | −80,90 mm | abgeleitet: Vorderseite Lagerbock (Lippe), ha_e2v_spalt hinter dem drehenden Becher E2; zwischen Lippe und Becher läuft die Becherschulter Ø 7 |
| `ha_lb_xm` | `ha_lb_x_vorne - ha_lb_dicke / 2` | −83,65 mm | abgeleitet: Mitte Lagerring und Steg des Lagerbocks in X |
| `ha_lb_steg_b` | `14 mm` | 14,00 mm | Lagerbock E2: Breite des senkrechten Stegs (quer); 14 mm, damit der Motor (Skelett, 25Z) frei bleibt; Biegesicherheit mit 5,5 mm Dicke höher als vorher 18 x 3,5 (Lastrechnung docs/hinterachse.md) |
| `ha_lb_s_y` | `12.5 mm` | 12,50 mm | Lagerbock E2: Schrauben M3 quer (zwischen den Gewindeeinsätzen der Grundplatte bei +-18 und unter GB5) |
| `ha_lb_s_z` | `platte_oben + ha_einsatz_d / 2 + ha_lb_einsatz_wand` | 32,20 mm | abgeleitet: Lagerbock E2, Achse der Schrauben M3 und der Einsatzbohrungen, 1,2 mm Wand unter dem Einsatz zur Gehäuseunterseite (32,2 mm) |
| `ha_lb_auge_d` | `ha_bohrung + 2 * ha_lb_einsatz_wand` | 5,60 mm | abgeleitet: Lagerbock E2, Schraubenauge Ø 5,6 (Bohrung + 2 x 1,2 mm Wand; Kopf Ø 5,5 liegt auf), hält 3 mm zu GB5 |
| `ha_lb_fuss_y` | `ha_lb_s_y + ha_lb_auge_d / 2` | 15,30 mm | abgeleitet: Lagerbock E2, Fuss halbe Breite quer |
| `ha_lb_fuss_h` | `ha_lb_fuss_z - platte_oben` | 2,90 mm | abgeleitet: Lagerbock E2, Fußhöhe auf der Grundplatte (unter GB5) |
| `ha_lb_l` | `ha_lb_x_vorne - ha_gh_x_vorne` | 28,35 mm | abgeleitet: Lagerbock E2, Fußlänge von der Vorderseite des Getriebegehäuses bis zur Vorderseite des Lagerbocks (Fassung 2: 28,35 mm, langer Fuß unter GB5, Nutzerentscheidung 2026-12-11) |
| `ha_e2_lager_frei` | `ha_e2_lagerabstand - ha_e2_lager_b` | 18,70 mm | Pruefmass: Abstand der E2-Lager innen (Innenring zu Innenring), Platz fuer Mitnehmer und Hauptzahnrad/Rutschkupplung |
| `ha_hz_raum` | `ha_lb_x_vorne - ha_lb_dicke - ha_gh_hals_x` | 18,70 mm | Prüfmaß: freie Länge auf E2 zwischen hinterem Lager (Lagerhals) und Rückseite Lagerbock/vorderes Lager für Mitnehmer GB3 und Hauptzahnrad GB5 (Fassung 2: 18,7 mm) |
| `ha_diff_d` | `26.6 mm` | 26,60 mm | Diff-Gehäuse GB1: Durchmesser 26,6 mm, gemessen 2026-12-10 [M1 § 2] |
| `ha_diff_nabe_d` | `7.9 mm` | 7,90 mm | Diff: Naben außen Ø 7,9 mm, gemessen 2026-12-10 [M1 § 2] (Innenring Lager 8x12x3,5) |
| `ha_tellerrad_b` | `4 mm` | 4,00 mm | Hüllkörper Tellerrad GB4: Breite quer vorläufig 4 mm (nicht gemessen; nur für die Interferenzprüfung, das Gehäuse hängt nicht davon ab), am Teil messen |
| `ha_tellerrad_y0` | `-ha_diff_koerper_y` | −9,20 mm | Tellerrad: Rückseite quer, RECHTS (negativ) wie im Bausatz (gemessen: Rückseite 5,9 mm vom Nabenende); Hüllkörper reicht von hier ha_tellerrad_b nach innen |
| `ha_ritzel_l` | `9.2 mm` | 9,20 mm | Kegelritzel GB2: Länge 9,2 mm (2,9 rund + 6,3 D-Loch), gemessen 2026-12-10 [M1 § 1] |
| `ha_e2_welle_d` | `5 mm` | 5,00 mm | Kegelritzelwelle E2: Wellendurchmesser 5 mm, belegt durch Lager 5x11x4 |
| `ha_e2_hinten_x` | `-achse_x + ha_e2_einbau - ha_e2_lager_b / 2 - ha_e2_scheibe - ha_ritzel_l` | −118,30 mm | abgeleitet: hinteres Ende Kegelritzel/E2 (Huellkoerper) |
| `ha_e2_becher_x` | `kardan_hinten_x - kardan_becher_l` | −80,40 mm | abgeleitet: Hinterkante Becher E2 (Huelle Kardanwelle im Skelett), Ende Welle E2 im Huellkoerper |
| `ha_e2_scheibe` | `0 mm` | 0,00 mm | Passscheibe zwischen Kegelritzel GB2 und hinterem E2-Lager: gemessen keine im Bausatz (0 mm); Zahneingriff im Probelauf ggf. mit Passscheibe einstellen (Stückliste Pos. 63) |
| `ha_diff_spalt` | `1.5 mm` | 1,50 mm | Distanz Stirnseite Diff-Gehäuse bis Innenring Diff-Lager je Seite (Passscheiben 8 mm, Stückliste Pos. 63), 1,5 mm: Lager sitzt auf der Nabe, Tellerrad-Rückseite hält ha_zahn_luft zur Zahnraumwand; im Probelauf einstellen |
| `ha_lb_rk_luft` | `0.5 mm` | 0,50 mm | Lagerbock E2: Luft der Querstege zum Bauraum der Rutschkupplung (Skelett rk_d) |
| `ha_lb_quer_z` | `antrieb_z - sqrt(( hz_d / 2 + abdeckung_abstand ) ^ 2 - ( ha_lb_steg_b / 2 ) ^ 2)` | 33,02 mm | abgeleitet: Lagerbock E2, Oberkante der Querstege zwischen Steg und Schraubenaugen, 3 mm unter dem Kopfkreis GB5 (MECH-SKE-014) |
| `ha_hz_bedarf` | `e2_lager_h_ab - e2_lager_v_ab - e2_lager_b` | 18,70 mm | Bedarf auf E2 zwischen den Lagern für Mitnehmer GB3 + Hauptzahnrad GB5, gemessen: Stapel ohne Luft 21,8 bis 40,5 mm ab Becherrand = 18,7 mm [M1 § 1] |
| `ha_hz_fehl` | `ha_hz_bedarf - ha_hz_raum` | −0,00 mm | Prüfmaß: Fehlbetrag Zahnradraum = Bedarf GB3+GB5 - ha_hz_raum; muss <= 0 sein (MECH-HAC-005) |
| `ha_hz_raum_pruef` | `( ha_hz_raum + abs(ha_hz_raum) ) / 2` | 18,70 mm | Pruefmass mit Schutz: = ha_hz_raum fuer ha_hz_raum > 0, sonst 0; steuert die Breite des Huellkoerpers hinterachse-hauptzahnrad/drehraum, eine Extrusion mit 0 mm schlaegt fehl, so wird ein Zahnradraum <= 0 als Fehler in der Zeitleiste sichtbar (Review 2) |
| `ha_hz_x0` | `ha_gh_hals_x` | −105,10 mm | abgeleitet: Beginn des Zahnradraums auf E2 = Vorderseite hinteres E2-Lager bzw. Lagerhals (Huellkoerper hinterachse-hauptzahnrad) |
| `ha_e2h_spiel` | `ha_lager_spiel` | 0,10 mm | Passung hinterer E2-Lagersitz: = ha_lager_spiel; seit Fassung 2 Loslager (Festlager ist das vordere Lager an der Lippe des Lagerbocks) |
| `ha_ma_winkel` | `15 deg` | 15,00° | Schnittstelle Mittelantrieb (Kopie, von Hand nachziehen): Motorachse um E2 nach oben gedreht (= ma_winkel), Freiraum zum Querlenkerbock rechts vorne |
| `ha_ma_a_min` | `26.5 mm` | 26,50 mm | Schnittstelle Mittelantrieb (Kopie, von Hand nachziehen): kleinster Achsabstand Ritzel/GB5 (20Z - 0,5 mm Reserve, = ma_a_min) |
| `ha_ma_a_max` | `29 mm` | 29,00 mm | Schnittstelle Mittelantrieb (Kopie, von Hand nachziehen): groesster Achsabstand Ritzel/GB5 (25Z + 0,5 mm Reserve, = ma_a_max) |
| `ha_ma_ritzel_r` | `8.1 mm` | 8,10 mm | Schnittstelle Mittelantrieb (Kopie, von Hand nachziehen): Kopfkreisradius groesstes Ritzel 25Z Modul 0,6 (= ma_ritzel_r_max) |
| `ha_ma_fs_luft` | `2 mm` | 2,00 mm | Freischnitt Ritzel an der Gehaeusetrommel: Luft zum drehenden Ritzel (MECH-MAN-008: bewegte Teile >= 2 mm, MECH-MAN-012) |
| `ha_ma_fs_x` | `ha_hz_x0 - ha_ma_fs_luft` | −107,10 mm | abgeleitet: Hinterkante Freischnitt Ritzel (Ritzel-Hinterkante = ha_hz_x0 minus Luft) |
| `ha_vs_ov_wand` | `1.2 mm` | 1,20 mm | Verschraubung vorne oben (Review 2 Mittelantrieb, B-N2): Mindestwand um Bohrung, Einsatz und Senkung (MECH-HAC-015) |
| `ha_vs_ovx` | `ha_od_dx - ha_einsatz_d - ha_vs_ov_wand` | 12,80 mm | abgeleitet: Verschraubung vorne oben, X vor der Achse; hinter dem Oberdeck-Einsatz mit ha_vs_ov_wand Wand zum Einsatz M3 der Verschraubung (B-N2, vorher X = ha_od_dx) |
| `ha_vs_ovz` | `antrieb_z + sqrt(( ha_gh_trommel_d / 2 + ha_kopf_d / 2 ) ^ 2 - ha_vs_ovx ^ 2)` | 80,09 mm | abgeleitet: Verschraubung vorne oben, Hoehe; Kopfbohrung (ha_kopf_d) liegt ganz ausserhalb der Trommel, Kopf (Durchmesser 5,5) auf dem Einschraubweg 0,25 mm ueber der Trommel (B-N2, vorher ha_vs_oz) |
| `ha_vs_ov_spalt` | `0.15 mm` | 0,15 mm | Verschraubung vorne oben: Block hinter der Oberdeck-Auflage endet so weit unter dem Oberdeck (Auflageflaeche unveraendert, MECH-HAC-003) |
| `ha_diff_l` | `30.2 mm` | 30,20 mm | Diff GB1 mit Tellerrad GB4: Nabenende bis Nabenende 30,2 mm, gemessen 2026-12-10 [M1 § 2] |
| `ha_diff_nabe_l` | `5.9 mm` | 5,90 mm | Diff: Nabenlänge 5,9 mm (= Nabenende bis Rückseite Tellerrad), gemessen 2026-12-10 [M1 § 2] |
| `ha_diff_koerper_y` | `ha_diff_l / 2 - ha_diff_nabe_l` | 9,20 mm | abgeleitet: Stirnseite Diff-Gehäuse bzw. Rückseite Tellerrad quer ab Fahrzeugmitte (9,2 mm) |
| `ha_diff_lippe` | `ha_gh_y - ( ha_diff_lager_y + ha_diff_lager_b / 2 )` | 1,90 mm | Prüfmaß: Lippe außen vor dem Diff-Lager (Seitenwand), muss >= 1,2 mm sein (MECH-HAC-015) |
| `ha_gh_fuss_y` | `ha_gp_getriebe_y + ha_einsatz_d / 2 + ha_gh_wand` | 22,50 mm | abgeleitet: Getriebegehäuse, Füße halbe Breite quer (Einsatz Grundplatte Y 18 + Wand); seit Fassung 2 breiter als das Gehäuse (ha_gh_y 16,1), innerhalb Y 24,86 (MECH-HAC-003) |
| `ha_gh_ritzelhals_d` | `ha_ritzel_d + 2 * ha_zahn_luft + 2 * ha_gh_wand` | 24,80 mm | abgeleitet: Ritzelhals von der Diff-Achse bis zur Vorderkante des hinteren E2-Lagers (Kegelritzel + Luft + Wand); seit Fassung 2: das Lager sitzt gemessen 25,9 mm vor der Diff-Achse, ohne den Hals rägte der Ritzelraum vorne aus der Trommel und trennte den Lagersitz ab |
| `ha_n1_rand_abst` | `ha_u_rad + ha_n1_becher_l` | 26,60 mm | abgeleitet: Radmitte bis Becherrand N1 entlang der Radachse (26,6 mm) |
| `ha_r_x` | `-achse_x - ha_n1_rand_abst * sin(ha_vorspur)` | −133,93 mm | abgeleitet: Mitte Becherrand N1, längs (Stellung) |
| `ha_r_y` | `ha_w_y - ha_n1_rand_abst * cos(ha_vorspur) * cos(ha_rt_kappa)` | 77,42 mm | abgeleitet: Mitte Becherrand N1, quer (Stellung) |
| `ha_r_z` | `ha_w_z - ha_n1_rand_abst * cos(ha_vorspur) * sin(ha_rt_kappa)` | 41,96 mm | abgeleitet: Mitte Becherrand N1, Höhe (Stellung) |
| `ha_rand_abstand` | `sqrt(( ha_r_x + achse_x ) ^ 2 + ( ha_r_y - n2_rand_y ) ^ 2 + ( ha_r_z - antrieb_z ) ^ 2)` | 45,83 mm | Prüfgröße: Abstand der Becherränder N2 (Diff) und N1 (Radachse) in der Stellung |
| `ha_knochen_summe` | `2 * ha_kn_t` | 13,19 mm | Prüfgröße: Summe der Einstecktiefen beider Kreuzstifte von N3 in der Stellung; Kreuzstifte auf den Becherachsen, gleich tief (Review Fassung 2; vorher Näherung 58,5 - Randabstand) |
| `ha_knochen_block` | `2 * knochen_einsteck_max - ha_knochen_summe` | 2,61 mm | Prüfmaß: Reserve bis der Knochen auf Block geht (Block 15,8 mm gemessen), muss in allen Stellungen >= 0 sein (MECH-HAC-011) |
| `ha_knochen_raus` | `ha_knochen_summe - knochen_einsteck_min` | 7,89 mm | Prüfmaß: Reserve bis der Knochen ganz draußen ist (5,3 mm), muss in allen Stellungen >= 0 sein (MECH-HAC-011) |
| `ha_gb5_l` | `e2_lager_h_ab - e2_hz_mitte_ab + hz_b / 2` | 9,00 mm | abgeleitet aus Messung: Hauptzahnrad GB5 mit Nabe, vom hinteren E2-Lager bis zur Vorderseite der Zähne (40,5 - 34,5 + 3 = 9 mm); Hüllkörper hinterachse-hauptzahnrad, Mitnehmer GB3 (Ø 12) davor ist nicht modelliert |
| `ha_ql_dicke_aussen` | `3.5 mm` | 3,50 mm | Querlenker: Dicke der äußeren Platte (Gabel bis innerer Teil); 3,5 mm, Unterseite wie mit ha_ql_dicke (ha_ql_platte_z), damit der Becher N1 voll ausgefedert frei bleibt (Fassung 2: Becher 3,7 mm weiter innen); Festigkeit docs/hinterachse.md |
| `ha_lb_r` | `1.5 mm` | 1,50 mm | Lagerbock E2: Verrundung Steg zu Querstegen in der YZ-Ebene (Review 3 Hinterachse, verbindlich; fräsbar >= 1,5 mm) |
| `ha_lb_schiene_b` | `3 mm` | 3,00 mm | Lagerbock E2: Längsschienen außen am Fuß, Breite quer (Biegesteifigkeit des langen Fußes, Lastrechnung docs/hinterachse.md) |
| `ha_lb_schiene_z` | `antrieb_z - sqrt(( hz_d / 2 + abdeckung_abstand ) ^ 2 - ha_lb_fuss_y ^ 2)` | 37,34 mm | abgeleitet: Lagerbock E2, Oberkante der Längsschienen, an der Innenkante 3 mm unter dem Kopfkreis GB5 (MECH-SKE-014) |
| `ha_lb_lippe` | `ha_lb_x_vorne - ( ha_e2v_x + ha_e2_lager_b / 2 )` | 1,50 mm | Prüfmaß: Lippe vorne am Lagerbock (formschlüssiges Festlager für E2, Vorgabe Review 3), liegt am Außenring des vorderen Lagers an; Durchführung ha_e2_durchf_d um die Becherschulter Ø 7 |
| `ha_lb_fuss_z` | `antrieb_z - hz_d / 2 - abdeckung_abstand - 0.1 mm` | 31,90 mm | abgeleitet: Lagerbock E2, Oberkante Fuß = Kopfkreis GB5 minus 3 mm (MECH-SKE-014) minus 0,1 mm (31,9 mm) |
| `ha_lb_einsatz_wand` | `1.2 mm` | 1,20 mm | Lagerbock E2: Mindestwand unter dem Gewindeeinsatz im Gehäusefuß (MECH-HAC-015, Review 1 Fassung 2) |
| `ha_lb_einsatz_t` | `7.5 mm` | 7,50 mm | Lagerbock E2: Tiefe der Einsatzbohrung im Gehäuse; Schraube M3 x 35 ragt 6,65 mm hinein (35 - ha_lb_l), 0,85 mm Reserve (Review 1 Fassung 2) |
| `ha_kn_ax` | `( ha_r_x + achse_x ) / 1 mm` | −0,93 | Hilfsgröße Knochen (ohne Einheit, in mm): Vektor Becherrand N2 -> Becherrand N1, X |
| `ha_kn_ay` | `( ha_r_y - n2_rand_y ) / 1 mm` | 43,42 | Hilfsgröße Knochen (ohne Einheit, in mm): Vektor Becherrand N2 -> Becherrand N1, Y |
| `ha_kn_az` | `( ha_r_z - antrieb_z ) / 1 mm` | −14,64 | Hilfsgröße Knochen (ohne Einheit, in mm): Vektor Becherrand N2 -> Becherrand N1, Z |
| `ha_kn_bx` | `( -achse_x - ha_r_x ) / ha_n1_rand_abst` | 0,03 | Hilfsgröße Knochen (ohne Einheit, in mm): Becherachse N1 (Rand -> Radmitte) plus Becherachse N2 (Rand -> Diff), X |
| `ha_kn_by` | `( ha_w_y - ha_r_y ) / ha_n1_rand_abst + 1` | 2,00 | Hilfsgröße Knochen (ohne Einheit, in mm): Becherachse N1 plus Becherachse N2, Y |
| `ha_kn_bz` | `( ha_w_z - ha_r_z ) / ha_n1_rand_abst` | −0,02 | Hilfsgröße Knochen (ohne Einheit, in mm): Becherachse N1 plus Becherachse N2, Z |
| `ha_kn_ab` | `ha_kn_ax * ha_kn_bx + ha_kn_ay * ha_kn_by + ha_kn_az * ha_kn_bz` | 87,03 | Hilfsgröße Knochen (ohne Einheit, in mm): Skalarprodukt A*B |
| `ha_kn_bb` | `ha_kn_bx ^ 2 + ha_kn_by ^ 2 + ha_kn_bz ^ 2` | 4,00 | Hilfsgröße Knochen (ohne Einheit, in mm): B*B |
| `ha_kn_aa` | `ha_kn_ax ^ 2 + ha_kn_ay ^ 2 + ha_kn_az ^ 2` | 2100,39 | Hilfsgröße Knochen (ohne Einheit, in mm): A*A |
| `ha_kn_t` | `( -ha_kn_ab + sqrt(ha_kn_ab ^ 2 - ha_kn_bb * ( ha_kn_aa - ( antriebswelle_h_l / 1 mm ) ^ 2 )) ) / ha_kn_bb * 1 mm` | 6,60 mm | abgeleitet: Einstecktiefe je Kreuzstift (gleich in beiden Bechern); Kreuzstifte auf den Becherachsen im Abstand antriebswelle_h_l (Review Fassung 2) |

## Parametertest (MECH-HAC-001)

| Test | Ergebnis |
|---|---|
| Lagersitz: `ha_lager_spiel` 0,1 → 0,3 mm (Version 15, im Review wiederholt) | Zeitleiste (641 Elemente) **ohne Fehler**, Volumen Gehäuse + Lagerbock + Radträger 58,82 → 58,79 cm³ (Sitze werden größer). Zurück auf 0,1 mm: ohne Fehler, Volumen genau wie vorher. |
| Prüfstellungen und Sturz (`ha_ql_dphi`, `ha_sturz` −3° / 0°) | ohne Fehler (siehe Federweg und Sturz-Grenzlagen) |
| Varianten beim Umbau (Version 15, je zurückgesetzt): `ha_ql_platte_z` −2…−3,5, `ha_ql_dl_z` 0…−4, `ha_ql_dl` 36…44, `ha_ql_z` 38…40, `ha_ql_dicke_aussen` 3,5…5 mm | Zeitleiste jeweils **ohne Fehler**, Teile folgen |
| **Ableitung vom Skelett v14 → v19** (Fassung 2) | Die Hinterachse ist mit dem Wechsel auf die Messwerte einer echten Parameteränderung des Skeletts gefolgt: `rad_durchmesser` 82 → 83 (Radmitte Z 41 → 41,5), `diff_abtrieb_y` 31,86 → 27,44, `gelenk_becher` 9 → 6,56, `antriebswelle_h_l` 60 → 58,5, `getriebe_eingang` 49 → 68,4 (Becheröffnung X −84 → −64,6), `federweg_h` 41 (neu). Gehäuse, Lagerbock, Radträger, Wellen und Bewegungsprüfung folgen ohne Fehler in der Zeitleiste. Weil die Ableitung dafür neu angelegt werden musste (siehe [Aufbau](#aufbau-in-fusion)), ist zusätzlich geprüft: alle 210 Ausdrücke mit Skelett-Parametern zeigen auf die neue Ableitung, keine `_Ref`-Referenz ist offen. |
| **`radstand` 280 mm im Skelett → Ableitung aktualisieren** (Version 16, Nutzerfreigabe 2026-12-12) | **bestanden.** Skelett `radstand` = 280 mm: Zeitleiste des Skeletts (327 Elemente) ohne Fehler, `achse_x` 140 mm, gespeichert als **v20**. Hier `Document.updateAllReferences()`, `DeriveFeature.setSourceEntities(…)`, `Design.computeAll()`: die neue Ableitung zeigt auf v20, `radstand` 280 mm, Zeitleiste (641 Elemente) **ohne Fehler**. Alle Teile folgen der Achse um −7,0 mm in X (Gehäuse ab X −163,77, Böcke −127,0…−117,0, Querlenker −169,8…−127,5, Radträger −148,3…−131,9, Brücke −169,8…−163,7). Prüfmaße unverändert (Radmitte 104,00 / 41,50, Knochen 13,19 mm, Dämpfer-Reserve 0,15 mm, Hebel 1,53, `ha_hz_fehl` 0, Lippen 1,9 / 1,5 mm). Interferenz in drei Stellungen: die 22 gewollten Paare und zusätzlich Querlenker ↔ reservierte Fußfläche hinten der Grundplatte, weil die Grundplatte (eigene Ableitung v12) bei 266 mm stehen bleibt (gewollt, wie im Test von Version 6). Danach Skelett zurück auf 266 mm, ohne Fehler, gespeichert als **v21** (maßgleich mit v19); hier erneut aktualisiert: Ableitung auf v21, Zeitleiste ohne Fehler, in allen drei Stellungen genau die 22 Paare wie vorher, Prüfmaße wie vorher. Gespeichert als Version 16. |

![Parametertest mit radstand 280 mm](images/hinterachse-parametertest-280.png)

*Parametertest bei `radstand` 280 mm (Version 16, Skelett v20), von oben (vorne ist oben). Die Hinterachse ist mit der Achse 7 mm nach hinten gewandert; Grundplatte und Oberdeck stehen noch bei 266 mm.*

## Historie

- **Fassung 1** (2026-10-31 bis 2026-11-02, Version 5 bis 14, PR #9 und #10): Konstruktion mit vorläufigen Maßen aus der Anleitung. Zahnradraum zwischen den E2-Lagern nur 5 mm (Fehlbetrag 3,0 mm offen bis zur Messung), Lagerbock direkt vor dem Gehäuse, Federweg 35 mm, Dämpfer 80 / 20 mm vorläufig, Hebel 1,76. Version 12 bis 14: Freischnitt Ritzel, Favoriten und verlegte Verschraubung vorne oben für den Mittelantrieb.
- **Fassung 2** (2026-12-11/12, Version 15): Messwerte des Bausatzes (siehe Kopf).
- **Review 1 der Fassung 2** (2026-12-12, Version 16): Lippe am Lagerbock modelliert, Einsatzbohrung Lagerbock 7,5 mm, Schraubenachse Z 32,2, STEP vollständig, Radstand-Test mit Skelett v20/v21, genaue Knochen-Rechnung, Festlager einseitig (Nutzerentscheidung).
