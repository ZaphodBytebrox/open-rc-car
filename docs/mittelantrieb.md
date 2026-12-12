# Mittelantrieb

- **Anforderungen:** `docs/anforderungen/mittelantrieb.md` (Kürzel MAN), **Fassung 2**
- **Fusion:** Projekt „open-rc-car“, Design „open-rc-car-mittelantrieb“, **Version 21** (Version 17: Befunde aus Review 1, Version 18: Parameterkommentare, Version 19 und 20: Befunde aus Review 2, Version 21: Befunde aus Review 3). Abgeleitet von „open-rc-car-skelett“ **v21**, „open-rc-car-grundplatte“ **v12** und „open-rc-car-hinterachse“ **v17** (laut `DataFile.childReferences`).
- **Exporte (aus Version 21):**
  - `cad/fusion/mittelantrieb.f3d`
  - `cad/step/mittelantrieb.step`: 6 Druckteil-Komponenten, 8 Körper
  - 8 STL in `print/stl/`: `mittelantrieb-motorhalter`, `-motorplatte`, `-rahmen`, `-kragen`, `-blinddeckel`, `-zahnradabdeckung-oben`, `-zahnradabdeckung-unten-links`, `-zahnradabdeckung-unten-rechts`
- **Hinterachse:** Version 17 mit eigenen Exporten, siehe [Änderungen an der Hinterachse](#änderungen-an-der-hinterachse-mech-man-012).
- **Stand:** 2026-12-12

> **Fassung 2:** Die Bausatzmaße sind gemessen (`docs/messwerte-bausatz.md`). Die Hinterachse ist Fassung 2 mit dem Lagerbock unter GB5. Das Hauptzahnrad GB5 liegt jetzt mit gemessenen Maßen zwischen den E2-Lagern, die Zahnebene bei X −99,1.
>
> Der Motor liegt deshalb genau in der Skelett-Lage: Flansch X −88,1, Achse Z 56,6, keine Schwenkung mehr. Der drehende Becher von E2 liegt **vor** dem Lagerbock neben der Motordose. Er wird von einem eigenen **Rahmen** umschlossen (Nutzerentscheidung 2026-12-12).
>
> Alle Teile der Fassung 1 (Version 1 bis 9, PR #10) sind neu konstruiert. Die Historie steht in Git.

## Aufbau

Der Mittelantrieb des 2WD-Prototyps v1 treibt wie beim TT-02B direkt das Hinterachsgetriebe an. Das Motorritzel greift in das Hauptzahnrad GB5, das mit dem Mitnehmer GB3 zwischen den beiden Lagern der Kegelritzelwelle E2 sitzt. Es gibt **keine Rutschkupplung** und **keine Kardanwelle E1** (Nutzerentscheidungen 2026-11-01).

| Teil | Aufgabe |
|---|---|
| **Motorhalter** (PC, fräsgerecht) | Steht mit dem Fuß auf allen 3 Löchern des Lochbilds der Grundplatte und ist zugleich die **Vorderwand der Zahnradabdeckung** (X −92,1…−88,1, 3 mm vor Ritzel und GB5). Im **Fenster** gleitet der Sockel der Motorplatte quer (Zahnspiel). Er wird **von oben** über GB3 und den Lagerbock gesetzt, dafür hat er unter E2 einen Schlitz. Er trägt die Gewindeeinsätze für die Klemmschrauben. |
| **Motorplatte** (PC) | Trägt den Motor (2 × M3 Senkkopf). Der **Sockel** gleitet im Fenster. Der **Flansch** vor der Halterwand wird mit 2 Klemmschrauben in **Langlöchern** von vorne geklemmt; mit dem **Lappen unten** deckt er das Fenster in jeder Stellung ab. |
| **Zahnradabdeckung** (PETG Test / PC fertig) | Dreiteilig: Oberteil, Unterteil links, Unterteil rechts, um GB5, GB3 und Motorritzel. Hinten liegt sie an Ritzelhals, Getriebegehäuse und Lagerbock an. Den Boden bilden Fuß und Längsschienen des Lagerbocks. |
| **Rahmen** (PC) | Umschließt den drehenden **Becher von E2** und den Raum vor dem Lagerbock: obere Platte, linke Wand, Vorderwand mit E1-Öffnung, Boden und Schürze vor dem Lagerbock (rechts schließt dort Fuß 3 des Halters, über dem Kopf der rechten Lagerbock-Schraube sitzt ein Polster mit Sackloch). Obere Platte und Boden berühren die Motordose oben und unten mit 0,5 mm Fuge. Die **Motordose ist die Wand** zum Becher hin (Nutzerentscheidung 2026-11-01). Er wird von vorne eingeschoben. |
| **Kragen** (PC) | Geschlitzter Klemmring auf der Motordose. Er wandert beim Zahnspiel-Einstellen mit dem Motor und deckt den Ausschnitt der Rahmen-Vorderwand ab (Nutzerentscheidung 2026-12-12). Er passt zum eingebauten Ritzel: Zur E1-Seite ist er so beschnitten, dass er ≥ 1 mm neben der E1-Hülle bleibt; bei anderer Zähnezahl neu drucken (Nutzerentscheidung 2026-12-12 nach Review 1). |
| **Blinddeckel** | Verschließt die E1-Öffnung in der Vorderwand des Rahmens, für 4WD entfernbar. |

![Mittelantrieb isometrisch](images/mittelantrieb-iso.png)

*Von vorne rechts oben, Ritzel 25Z.*
- Gelb: Getriebegehäuse und Lagerbock der Hinterachse.
- Grau, von hinten nach vorne: Zahnradabdeckung, Motorhalter mit Fuß, Motorplatte mit Flansch und Langlöchern, Motor (Hüllkörper), Rahmen über und neben dem Motor, Kragen mit Klemmauge.

![Mittelantrieb von oben](images/mittelantrieb-oben.png)

*Von oben, vorne ist oben, rechts ist rechts.*

![Mittelantrieb von hinten rechts](images/mittelantrieb-hinten-rechts.png)

*Von hinten rechts: Rückwand der Abdeckung, Halterwand mit den Klemmaugen (Einsätze), Lasche rechts zwischen Oberteil und Unterteil.*

![Mittelantrieb von vorne links](images/mittelantrieb-vorne-links.png)

*Von vorne links: Rahmen mit linker Wand, Lasche links (unter der Schraube der Abdeckung oben links) und E1-Öffnung mit Blinddeckel.*

## Ergebnis

| Teil | Komponente / Körper | Hüllquader X × Y × Z (mm) | Lage X / Y / Z (mm) | Volumen | Masse PC 100 % | Datei |
|---|---|---|---|---|---|---|
| Motorhalter | `mittelantrieb-motorhalter` / `motorhalter` | 29,5 × 88,4 × 54,2 | −95,6…−66,1 / −56,1…32,3 / 29,0…83,2 | 12,73 cm³ | 15,5 g | `print/stl/mittelantrieb-motorhalter.stl` |
| Motorplatte (25Z) | `mittelantrieb-motorplatte` / `motorplatte` | 6,5 × 46,5 × 42,4 | −92,1…−85,6 / −59,5…−13,0 / 38,6…81,0 | 4,58 cm³ | 5,6 g | `print/stl/mittelantrieb-motorplatte.stl` |
| Rahmen | `mittelantrieb-rahmen` / `rahmen` | 27,0 × 71,8 × 47,6 | −88,1…−61,1 / −40,5…31,3 / 29,0…76,6 | 7,44 cm³ | 9,1 g | `print/stl/mittelantrieb-rahmen.stl` |
| Kragen (25Z) | `mittelantrieb-kragen` / `kragen` | 6,0 × 46,3 × 41,5 | −60,6…−54,6 / −53,0…−6,7 / 37,1…78,6 | 0,82 cm³ | 1,0 g | `print/stl/mittelantrieb-kragen.stl` |
| Blinddeckel | `mittelantrieb-blinddeckel` / `blinddeckel` | 1,5 × 13,5 × 13,5 | −62,6…−61,1 / um E2 | 0,21 cm³ | 0,3 g | `print/stl/mittelantrieb-blinddeckel.stl` |
| Abdeckung oben | `mittelantrieb-abdeckung` / `abdeckung-oben` | 16,0 × 80,4 × 26,6 | −108,1…−92,1 / −49,1…31,3 / 56,6…83,2 | 5,32 cm³ | 6,5 g | `print/stl/mittelantrieb-zahnradabdeckung-oben.stl` |
| Abdeckung unten links | `…` / `abdeckung-unten-links` | 16,0 × 31,3 × 27,6 | −108,1…−92,1 / 0…31,3 / 29,0…56,6 | 1,57 cm³ | 1,9 g | `print/stl/mittelantrieb-zahnradabdeckung-unten-links.stl` |
| Abdeckung unten rechts | `…` / `abdeckung-unten-rechts` | 16,0 × 49,1 × 27,6 | −108,1…−92,1 / −49,1…0 / 29,0…56,6 | 2,59 cm³ | 3,2 g | `print/stl/mittelantrieb-zahnradabdeckung-unten-rechts.stl` |
| **Summe** | | | | **35,3 cm³** | **43,0 g** (PETG 44,8 g; Soll ≤ 60 g) | |

- **Masse:** Volumen aus Fusion × 1,22 g/cm³ (Prusament PC) bzw. × 1,27 g/cm³ (PETG), 100 % Füllung als obere Grenze.
- **Hüllkörper (kein Druckteil):**
  - `mittelantrieb-huelle-motor`: Motor Ø 36 × 52 mit Welle Ø 3,175 × 15.
  - `mittelantrieb-huelle-ritzel`: Kopfkreis des eingebauten Ritzels × 8 mm.
  - `mittelantrieb-huelle-hauptzahnrad`: GB5 Ø 43,2 × 6, GB3 Ø 12 × 11,6 und Becher von E2 Ø 11,5 × 15,8, gemessen.
- **Ausgeblendete Skelett-Hüllen:** `mittelantrieb-motor`, `-motorritzel`, `-zahnradabdeckung` und `-rutschkupplung` werden durch diese Baugruppe ersetzt. Sie sind ausgeblendet und von den Prüfungen ausgenommen.
- **Weitere ausgenommene Hüllen:** `fahrwerk-daempfer-hr` (Skelett, X −118…−100; der echte Dämpfer der Hinterachse sitzt bei X −175, ≥ 48 mm entfernt), `antrieb-getriebe-hinten` (Skelett-Hülle des Getriebes, ersetzt durch das Getriebegehäuse der Hinterachse) und `hinterachse-hauptzahnrad/drehraum` (Bauraum-Zylinder der Hinterachse um GB3 und GB5, in dem Halterwand und Motorplatte stehen müssen). Geprüft werden stattdessen die echten Teile der Hinterachse.

## Aufbau in Fusion

- **Ableitungen:** Die drei Ableitungen der Fassung 1 hatten ihre Verknüpfung verloren und sind neu angelegt.
  - Skelett v21: alle Favoriten-Parameter (`*_Ref`) und alle Hüllkörper.
  - Grundplatte v12: Körper.
  - Hinterachse v17: die Favoriten-Parameter (`ha_*_Ref`) und alle Komponenten.
  - Die Grundplatte hat keine Favoriten. Ihr Lochbild für den Motorhalter steht deshalb als Kopie da (`ma_gp_mh_x`, `ma_gp_mh_dy`, Kommentar „Schnittstelle Grundplatte v12 (Kopie)“).
- **Komponenten:** je Teil eine Komponente; Druckausrichtung und Material stehen in der Beschreibung.
- **Aufbau der Körper:**
  - Wie bei Skelett und Hinterachse: voll bestimmte Skizzen im Komponentenursprung (Kreis oder Rechteck mittig), symmetrische Extrusion und Verschiebung mit Ausdrücken.
  - Durchbrüche sind Werkzeugkörper, die mit „Kombinieren“ abgezogen werden.
  - Die Abdeckung wird mit den abgeleiteten Körpern von Getriebegehäuse, Lagerbock und Grundplatte geschnitten (Werkzeuge bleiben erhalten) und an den Ebenen Z = `antrieb_z` und Y = 0 geteilt.
  - Motorplatte, Kragen und Motor folgen `ma_a` (Achsabstand), Halter und Rahmen dem Verstellbereich `ma_a_min…ma_a_max`. Der Freischnitt des Kragens zur E1-Hülle liegt fest bei Y −`ma_reserve_a` und passt den Kragen so an das eingebaute Ritzel an.
- **Prüfskripte (Version 21):**
  - Zeitleiste 392 Elemente, ohne Fehler.
  - 113 eigene Skizzen, alle voll bestimmt. Nicht voll bestimmt sind nur 8 abgeleitete Skizzen der Skelett-Hüllkörper.
  - 109 Benutzerparameter, alle mit Präfix `ma_` und Kommentar, alle in Gebrauch.
  - Keine Modellparameter mit fester Zahl mehr (außer dem Tangentengewicht der Radien); feste Zahlen gibt es nur als kleine Zuschläge in Ausdrücken, z. B. „+ 2 mm“ an der Länge von Werkzeugkörpern.

## Zahnebene und Motorlage (MECH-MAN-002, -003)

| Größe | Wert | Parameter |
|---|---|---|
| Zahnebene (Mitte GB5 = Mitte Ritzel) | X −99,1 (gemessen über E2) | `ma_hz_x` = `ritzel_x` |
| GB5 | Zähne X −102,1…−96,1, Kopfkreis Ø 43,2 (rechnerisch; gemessen 42,6) | `ma_gb5_b`, `ma_gb5_d` |
| GB3 | Ø 12, X −86,4…−98,0 | `ma_gb3_d`, `ma_gb3_l`, `ma_gb3_x_vorne` |
| Motorritzel | X −103,1…−95,1 (8 mm, vorläufig) | `ma_ritzel_l` |
| **Überdeckung Ritzel ↔ GB5 in X** | **6,0 mm = volle Zahnbreite GB5** (gemessen an den Hüllkörpern, 20Z und 25Z) | |
| **Motorflansch** | **X −88,1** = Vorderseite der Halterwand (Skelett) | `ma_flansch_x` |
| Motorwelle 15 mm reicht bis | X −103,1 = Hinterkante Ritzel | `ma_welle_l` |
| **Wellenreserve** | **0,0 mm** (Soll ≥ 0); Madenschraube in Ritzelmitte (X −99,1) greift 4 mm vor dem Wellenende | |

**Lage der Motorachse:** Der Motor liegt rechts hinten, die Achse parallel zu X bei Z 56,6, die Welle zeigt nach hinten. Gegenüber Fassung 1 gibt es **keine Schwenkung** und **keine Abweichung vom Skelett**. Die Abdeckung endet hinten bei X −108,1 und bleibt damit vor X −109, also vor dem Querlenkerbock rechts vorne.

| Ritzel | Achsabstand `ma_a` | Motorachse Y | Motor X | Motordose ↔ Becher E2 | Motordose ↔ Lagerbock |
|---|---|---|---|---|---|
| 25Z (Startwert) | 28,5 mm | −28,5 | −88,1…−36,1 | **4,75 mm** | **2,95 mm** |
| 20Z | 27,0 mm | −27,0 | −88,1…−36,1 | **3,25 mm** | **1,45 mm** |
| Enden der Verstellreserve | 26,5 / 29,0 mm | −26,5 / −29,0 | | 2,75 / 5,25 mm | 0,95 / 3,45 mm |

Geprüft werden die Stellungen 20Z und 25Z jeweils im Soll und ± 0,5 mm (bewegte Kopien von Motor, Motorplatte, Kragen und Ritzel). Das deckt den ganzen Verstellweg 26,5…29,0 mm ab und passt zum Kragen, der zum eingebauten Ritzel gehört.

Motordose ↔ Lagerbock ist bei jedem zulässigen Ritzel ≥ 1 mm (MECH-MAN-003). Erst am inneren Ende der 0,5-mm-Reserve, unterhalb von 20Z, sind es 0,95 mm.

## Zahnspiel-Einstellung (MECH-MAN-004)

- **Bauart:**
  - **Sockel:** Die Motorplatte hat einen 4 mm dicken Sockel im Fenster der Halterwand. Er ist ein Kreis r 18, um 2,5 mm von E2 weg versetzt (`ma_sockel_r`, `ma_sockel_e`): zur E2-Seite r 15,5, außen r 20,5. Spiel 0,3 mm je Seite (`ma_spiel`).
  - **Flansch:** Davor liegt ein 2,5 mm dicker Flansch an der Halterwand an. Er reicht von r 18,5 (0,5 mm Fuge zur Motordose) bis r 31 (`ma_flansch_ra`; Wand am äußeren Ende der Langlöcher ≥ 2,2 mm, der Kopf Ø 5,5 der Klemmschraube liegt in jeder Stellung ganz auf), nur auf der Seite weg von E2 weiter als 5 mm von der Motorachse (`ma_flansch_c`, ≥ 1 mm zum Rahmen) und zwischen Z 45,0 (1 mm über dem Empfänger) und 81,0.
  - **Lappen unten:** Unter dem Flansch reicht die Platte auf der Seite weg von E2 bis Z 38,6 (`ma_flansch_u_z`, 0,5 mm über Boden und Lasche des Rahmens, damit Motor und Platte beim Ritzelwechsel frei nach vorne gleiten; der Fensterrand liegt bei Z 38,3). Zum Empfänger ist der Lappen mit 1 mm Abstand ausgespart (Hülle `mp-empf-frei`, gilt bei `ma_a_max`). Ohne ihn blieb vor dem Fenster der Halterwand bei 20Z unter dem Flansch ein Spalt bis ca. 2 mm offen (Review 2; vorher vom Prüfskript verdeckt, siehe unten).
  - **Klemmung:** 2 × M3 × 8 Zylinderkopf von vorne durch **Langlöcher** im Flansch in Gewindeeinsätze im Halter. Lage der Schrauben: r 26 um die Achse in Mittelstellung, oben 50°, unten 17° unter der Waagerechten (`ma_klemm_*`).
- **Verstellweg:** Achsabstand **26,5…29,0 mm**, also 20Z (27,0) − 0,5 mm bis 25Z (28,5) + 0,5 mm (`ma_a_min`, `ma_a_max`). Die Verstellung läuft waagerecht quer zur Fahrtrichtung, Langlöcher und Fenster 2,5 mm (`ma_a_weg`).
- **Messung im Modell:**
  - Achsabstand Ritzel ↔ GB5 aus den Hüllkörpern: **20Z 27,000 mm, 25Z 28,500 mm** = Soll.
  - An beiden Enden: Zeitleiste ohne Fehler, keine ungewollte Überschneidung.
- **Interferenz Ritzel ↔ GB5:** nur der Zahneingriff (Kopfkreise überschneiden sich), sonst nichts.
- **Erreichbarkeit:** Werkzeugweg geprüft mit Zylinder Ø 5,5 (Kopf) ab Kopfauflage in +X.
  - Obere Klemmschraube: 80 mm frei.
  - Untere Klemmschraube: 45 mm frei, dann der Regler (Skelett-Lage).
  - Halter und Abdeckung bleiben montiert.
- **Motorschrauben:** Die beiden Schrauben Motor ↔ Motorplatte (Senkkopf, Ansenkung Ø 6 × 1,7 im Sockel) liegen auf der Zahnradseite. Sie werden auf der Werkbank angezogen, mit Schraubensicherung mittelfest (Pos. 67); so ist es nach Nutzerentscheidung 2026-11-01 (B1) vereinbart. Die Länge wird nach dem Messen der Gewindetiefe festgelegt (Messpunkt 3).

![Schnitt am Becher, Ritzel 20Z](images/mittelantrieb-ritzel-20z.png)

*Schnitt bei X −75 (Becher von E2), Blick von vorne, rechts im Bild ist die linke Fahrzeugseite. Ritzel 20Z, Achsabstand 27,0 mm.*
- Blau: Motordose.
- Orange: Becher von E2.
- Hell schraffiert: Rahmen mit oberer Platte, linker Wand und Boden.
- Rot: Halterfuß mit Fuß 3 (Y −46…−13), darauf der Boden des Rahmens.
- Dahinter in grau: Halterwand mit den Langlöchern der Motorplatte, Polster des Rahmens und Lagerbock mit dem linken Schraubenauge.

![Schnitt am Becher, Ritzel 25Z](images/mittelantrieb-ritzel-25z.png)

*Wie oben mit Ritzel 25Z (Achsabstand 28,5 mm). Motor, Motorplatte und Kragen wandern quer; Rahmen, Halter und Abdeckung bleiben gleich. Obere Platte und Boden des Rahmens berühren die Dose in jeder Stellung mit 0,5 mm Fuge.*

## Schutz vor drehenden Teilen (MECH-MAN-006, -007, -019)

![Schnitt in der Zahnebene](images/mittelantrieb-schnitt-zahnebene.png)

*Schnitt in der Zahnebene X −99,1, Blick von vorne. Abdeckung (blau) um GB5 (hell orange, Welle E2 rot) und Ritzel (weiß). Den Boden bilden Fuß, Augen und Schienen des Lagerbocks (gelb); die Unterteile der Abdeckung enden über den Schienen, die Rillen zwischen Auge und Schiene gehören zum Zahnradraum. Links im Bild der Querlenkerbock rechts vorne (hell), rechts die Augen für die Schrauben der Abdeckung, oben das Oberdeck (türkis).*

![Schnitt vor dem Lagerbock](images/mittelantrieb-schnitt-lagerbock.png)

*Schnitt bei X −84, Blick von vorne. Der Lagerbock (gelb) mit dem Sockel des vorderen E2-Lagers steht im Raum zwischen Halterwand und Rahmen. Der Rahmen umschließt ihn oben und links, links steht seine Wand auf der Längsschiene. Rechts schließt die Motordose (blau), unten links der Halterfuß (rot).*

![Mittelantrieb offen](images/mittelantrieb-offen.png)

*Ohne Oberteil der Abdeckung und ohne Rahmen: GB5 (durchscheinend), Ritzel, Motorplatte im Fenster der Halterwand, Unterteile der Abdeckung auf dem Lagerbock.*

- **Zahnradraum:** Die Abdeckung umschließt GB5, GB3 und das Ritzel.
  - **Abstände** in jeder Stellung (20Z und 25Z, je Soll und ± 0,5 mm):

    | Paar | Abstand |
    |---|---|
    | GB5 ↔ Abdeckung | 3,00 mm |
    | GB5 ↔ Halter | 4,00 mm |
    | Ritzel ↔ Abdeckung und Motorplatte | 3,00 mm |
    | GB3 ↔ Halter | 2,00 mm |
    | GB3 ↔ Motorplatte | ≥ 5,0 mm |

  - Vorne schließt der Motorhalter, in seinem Fenster der Sockel.
  - Unten bilden Fuß und Schienen des Lagerbocks den Boden (MECH-MAN-007).
  - Die Rückwand der Abdeckung reicht bis auf den Lagerbock und schließt die beiden Rillen zwischen Auge und Längsschiene, die sonst unter der Abdeckung nach hinten ins Freie liefen. Zwischen Rückwand und Halterwand liegen die Rillen offen im Zahnradraum: Die Unterteile enden über den Schienen (`ma_abd_keil_y`, Restwand an der Unterkante ca. 1,25 mm), dünne Keile gibt es nicht mehr. Wo das Auge die Schiene berührt, bleibt in der Rückwand ein Zwickel 0,3 × 0,6 mm.
- **Becher von E2** (X −80,4…−64,6, dreht mit) ist vom Rahmen umschlossen:
  - Vorderwand 2,0 mm vor dem Becher, E1-Öffnung r 6,75 mit Blinddeckel.
  - Abstände: Becher ↔ Rahmen 2,24 mm, Becher ↔ Blinddeckel 2,0 mm.
  - Zwischen Motor und Becher ist die **Motordose die Wand**: Rahmen ↔ Motordose und Kragen ↔ Rahmen je **0,5 mm** Fuge in jeder Stellung (MECH-MAN-006: ≤ 1 mm).
  - Spalt Motordose ↔ Becher netto ≥ 2,75 mm (MECH-MAN-006: ≥ 1,0).
- **Raum vor dem Lagerbock:** Zwischen Halterwand und Rahmen-Vorderwand liegt der Lagerbock mit dem Sockel des vorderen E2-Lagers.
  - Den Raum schließen der Boden des Rahmens (Z 36,6…38,1), die **Schürze** vor dem Lagerbock-Fuß (X −80,9…−79,4) und rechts davon **Fuß 3** des Halters (0,5 mm vor der Stirnseite des Lagerbocks).
  - Der linke Kopf der Lagerbock-Schrauben steckt im Durchgang Ø 6,5 der Schürze, der rechte in der Aussparung von Fuß 3 und im Sackloch Ø 6,5 des Rahmenpolsters; Ringspalt 0,5 mm, axial 0,5 mm. Fuß 3 ↔ Polster 0,5 mm.

![Schnitt durch Fuß 3](images/mittelantrieb-fuss3.png)

*Schnitt bei Z 33 (Mitte der Lagerbock-Schrauben), Blick von oben, vorne ist oben, rechts ist rechts. Rot: Motorhalter mit Fuß und Fuß 3, den 3 Einsätzen auf dem Lochbild und dazwischen (zwischen Fuß 1 und 2) dem waagerechten Einsatz der Rahmenschraube. Unten links gelb: Lagerbock mit Auge und Bohrung der rechten Lagerbock-Schraube (Schraube nicht modelliert), davor die Aussparung von Fuß 3 (R 1,5) und das Polster des Rahmens mit dem Sackloch für den Kopf. Oben: Lasche des Rahmens mit der Bohrung für die Rahmenschraube M3 × 10.*
  - Links steht die Rahmenwand auf der Längsschiene des Lagerbocks, mit Querwand und Boden links davor.
- **Prüfskript „geschlossen“:**
  - **Verfahren:** Hüllquader X −112…−56, Y −52…34, Z 29,5…85 abzüglich aller Körper. Gezählt wird, ob der Luftkörper um GB5, Ritzel und Becher ein eigener abgeschlossener Körper ist.
  - **Stopfen:** Gestopft werden nur Fugen bis 0,5 mm:
    - Motordose ↔ Rahmen;
    - Kragen ↔ Vorderwand (gestopft mit der echten Kragenform, also mit Freischnitt E1);
    - Fenster der Halterwand: Gestopft wird das ganze Fenster. Das ist zulässig, weil eine eigene Rasterprüfung (0,025 mm an Ober- und Unterkante der Dose, sonst 0,05 mm, unmittelbar vor der Wand; größter einbeschriebener Kreis) über den ganzen Verstellweg 26,5…29,0 mm zeigt: Was Sockel, Flansch mit Lappen und Motor nicht abdecken, sind nur Schlitze bis Ø 0,47 (bei 26,5 mm, sonst ≤ 0,44);
    - Halter und Boden ↔ Lagerbock-Schienen;
    - Fuß 3 ↔ Stirnseite des Lagerbocks und Fuß 3 ↔ Rahmenpolster;
    - Zwickel in der Rückwand der Abdeckung (0,3 mm).
  - **Nicht modellierte Teile:** Die Lagerbock-Schrauben (Kopf mit 0,5-mm-Ringspalt, Schaft in der Bohrung) sind als Körper eingesetzt.
  - **Ergebnis:**
    - In allen sechs Stellungen (20Z und 25Z, je Soll und ± 0,5 mm) abgeschlossen, Luftkörper 53,3…55,8 cm³.
    - Gegenprobe ohne Stopfen: offen.
    - Die Suche mit einem 1-mm-Raster (Flutung von GB5 aus) erreicht den Rand nicht. Ein Prüfdorn Ø 6 mm kommt nirgends hinein.
- **Keine Lüftungsöffnungen** zu den Zahnrädern.
- **Fugen (MECH-MAN-019):**

  | Stelle | Fuge |
  |---|---|
  | Motordose ↔ Rahmen | 0,5 mm |
  | Kragen ↔ Rahmen | 0,5 mm |
  | Sockel ↔ Fenster | 0,3 mm |
  | Fenster vor der Halterwand, nicht von Sockel, Flansch oder Motor abgedeckt | ≤ 0,47 mm (größter Kreis, bei 26,5 mm; sonst ≤ 0,44 mm) |
  | Rahmen bzw. Halter ↔ Lagerbock-Schiene | 0,5 mm |
  | Köpfe der Lagerbock-Schrauben (Ringspalt) | 0,5 mm |
  | Fuß 3 ↔ Lagerbock, Fuß 3 ↔ Rahmenpolster | 0,5 mm |
  | Zwickel in der Rückwand der Abdeckung (Auge/Schiene) | 0,3 mm |
  | Abdeckung ↔ Gehäuse, Lagerbock, Halter und zwischen den Abdeckungsteilen | 0 (Anlage) |

  Am Rand der oberen Rahmenplatte (Y −30,5) wird die Fuge zur Dose bis 0,95 mm breit, die engste Stelle an der Berührlinie bleibt 0,5 mm. 🔧 Restspalt am Probedruck mit Fühlerlehre 0,5 mm prüfen.

## Interferenz und Abstände (MECH-MAN-005, -008, -009)

Fusion `analyzeInterference` (ohne Berührflächen), Mittelantrieb gegen sich selbst und gegen alle Nachbarn:
- Hinterachse: Gehäuse, Lagerbock, E2, Querlenkerböcke und Querlenker vorne.
- Chassis: Grundplatte, Oberdeck, Akkuanschläge, Mittelstütze.
- Elektronik: Akku, Akku-Entnahmeweg, Regler, Empfänger.
- Skelett-Hülle der Kardanwelle.

Geprüft in sechs Stellungen: 20Z und 25Z, je Soll und ± 0,5 mm.

- **Ungewollte Überschneidungen: keine.** Gewollt sind nur:
  - Ritzel ↔ GB5 (Zahneingriff);
  - Motorwelle ↔ Ritzel;
  - Blinddeckel ↔ Hülle Kardanwelle (verschließbare Öffnung, MECH-MAN-009).
- **Kleinste Abstände zu nicht verbundenen Teilen:**

  | Paar | Abstand |
  |---|---|
  | Abdeckung bzw. Halter ↔ Oberdeck | 1,00 mm |
  | Rahmen ↔ Akku | 1,00 mm |
  | Halter ↔ Empfänger | 1,00 mm |
  | Motorplatte ↔ Empfänger | 1,00 mm (in jeder Stellung; Flansch und Lappen unten) |
  | Motorplatte (Lappen unten) ↔ Lasche des Rahmens | 0,5 mm (Teile derselben Baugruppe, Gleitfuge beim Ritzelwechsel) |
  | Abdeckung unten rechts ↔ Querlenkerbock rechts vorne | 1,90 mm, nur in X; der Querlenker schwingt um X, der Abstand bleibt über den Federweg gleich |
  | Motor ↔ Regler | 2,00 mm |
  | Rahmen ↔ Kardanwelle (Skelett) | 2,24 mm |
  | Kragen ↔ E1-Hülle netto Ø 11,5 | 1,00 mm (am Ende −0,5 mm des Fensters), 1,46 mm (25Z Soll), 1,38 mm (20Z Soll) |
  | Kragen ↔ Skelett-Hülle Kardanwelle (Ø 8,8) | ≥ 2,35 mm |
  | Fuß 3 ↔ Kopf der rechten Lagerbock-Schraube | 0,79 mm (stehend, Aussparung mit R 1,5) |
  | Abdeckung ↔ Querlenker rechts | 12,4 mm, nur in X |

- **Gewollte Anlagen:** Halter auf Grundplatte und Abdeckung, Rahmen an Halter und Lagerbock, Motor am Sockel.
- **Kardanwelle E1 (MECH-MAN-009):**
  - `kardan_spiel` 0,00 mm (Becheröffnung X −64,6).
  - Die E1-Öffnung lässt die Hülle der Kardanwelle (Ø 8,8 an der Wand) mit 2,35 mm frei.
  - Die Motordose bleibt in jeder Stellung ≥ 2,75 mm neben der E1-Hülle (Ø 11,5 wie der Becher).
  - Der **Kragen** ist zur E1-Seite mit einem Zylinder r 6,75 (`ma_e1_r`) um Y −0,5 (`ma_kragen_e1_y`) beschnitten. Er passt damit zum eingebauten Ritzel: Im Fenster ± 0,5 mm um dessen Achsabstand bleibt er ≥ 1,00 mm neben der E1-Hülle und deckt den Ausschnitt der Vorderwand ab (Prüfskript „geschlossen“ mit der echten Kragenform). Über den ganzen Verstellweg 26,5…29,0 mm ginge beides zusammen nicht (Review 1, Befund B1); bei anderer Zähnezahl wird der Kragen neu gedruckt (Nutzerentscheidung 2026-12-12).

## Lasten (MECH-MAN-010)

**Annahmen** aus dem Anforderungsdokument:
- Motor 223 g mit 5 g Stoß in jeder Richtung = **10,9 N**.
- Spitzenmoment 60 A × kT (2,94 mN·m/A) = **0,176 N·m**.
- Zahnkraft (Teilkreis r = 0,6 · z / 2):
  - 25Z: 23,5 N tangential.
  - **20Z: 29,4 N** tangential, radial 10,7 N, resultierend 31,3 N.
- Prusament PC: Zugfestigkeit ca. 60 MPa, E ≈ 2,3 GPa.

| Stelle | Last | Moment / Kraft | Querschnitt | σ | Sicherheit PC |
|---|---|---|---|---|---|
| Halterwand rechts über dem Fuß, quer zur Wand (Stoß in X am Motor, 20 mm über dem Fuß) | 10,9 N | 218 N·mm | 4 × 37 mm, W 99 mm³ | 2,2 MPa | 27 (mit Kerbfaktor 2: 13) |
| dieselbe Stelle, Stoß senkrecht (Hebel 26 mm vor der Wand) | 10,9 N | 283 N·mm | wie oben | 2,9 MPa | 21 (Kerbe: 10) |
| Halterwand in ihrer Ebene (Zahnkraft 20Z + Stoß) | 42,2 N × 20 mm | 844 N·mm | 4 × 60 mm, W 2400 mm³ | 0,4 MPa | > 100 |
| Klemmung Motorplatte (2 × M3 in Einsätzen, Vorspannung angenommen 300 N je Schraube, μ 0,3) | 42,2 N | Reibkraft 180 N | | | **4,3** (Rutschen) |
| Flansch am Langloch (Stoß in X, Hebel 6 mm, je Schraube die Hälfte; tragend nur die Stege innen 4,6 und außen 2,2 mm neben dem Langloch) | 5,5 N | 33 N·mm | 6,8 × 2,5 mm, W 7,1 mm³ | 4,6 MPa | 13 (Kerbe: 6,5) |
| Motorschrauben (2 × M3 Senkkopf) | Stoßmoment 283 N·mm / 25 mm | 11 N je Schraube | | | unkritisch |

- **Kleinste Sicherheit 4,3** (Rutschen der Klemmung). Gefordert sind ≥ 2 und mehr als am Querlenker der Hinterachse (Sollbruchstelle, Sicherheit mit Kerbfaktor 2: 2,2). Bei Überlast bricht also zuerst der Querlenker.
- **Zahneingriff unter Last (≤ 0,1 mm am Ritzel):**
  - Motorwelle Ø 3,175 als Kragarm vom Flansch bis Ritzelmitte (11 mm): δ = 31,3 · 1331 / (3 · 210 000 · 4,99) = **0,013 mm**.
  - Verdrehen der Halterwand um Z unter der Radialkraft (10,7 N × 9 mm Hebel, Torsion einer 4-mm-Platte 60 × 28 mm, G 0,8 GPa): ca. 0,003 rad → **0,03 mm** am Ritzel.
  - Summe ca. **0,04 mm** ≤ 0,1 mm.
  - 🔧 Kriechen von PC unter der Klemmkraft: Klemmschrauben nach der ersten Fahrt nachziehen.
- **Schwächstes Glied ohne Rutschkupplung:** die **Zähne von GB5 bzw. der Kegelräder**, nicht die Druckteile.
  - Lastspitzen beim harten Anfahren und Landen mit Gas gehen ungedämpft über Ritzel, GB5 (Kunststoff) und die Kegelräder des Diffs.
  - Schonung über die Reglereinstellung (siehe [Reglereinstellungen](#reglereinstellungen-ohne-rutschkupplung-mech-man-017)). 🔧 Tischtest und erste Fahrt.

## Wärme (MECH-MAN-011)

- **Material:** Alle Teile mit Kontakt zum Motor sind aus **Prusament PC** (Tg ca. 110 °C): Motorhalter (Flanschfläche), Motorplatte (Sockel) und Kragen (Klemmring). Der Rahmen hat 0,5 mm Luft zur Dose und ist ebenfalls PC. Kein PETG-Teil berührt den Motor. Material je Teil in `bom/stueckliste.csv` (Pos. 49, 50, 65, 66, 90, 91).
- **Anteil der Mantelfläche:**
  - Innerhalb des Rahmens liegt die E2-seitige Hälfte der Dose auf 27 der 52 mm Länge: 27/52 × 50 % = **26 %**.
  - Der Kragen bedeckt zusätzlich einen 2 mm breiten Ring (4 %).
  - Zusammen **ca. 30 %** (Richtwert ≤ 30 %). Die Hälfte weg von E2 und die vorderen 23 mm sind frei angeströmt. Der Flansch liegt am Sockel bzw. an der Halterwand an, die Wärme geht in den Halter.
- 🔧 Motortemperatur nach Tischtest und erster Fahrt ≤ 80 °C (Infrarot-Thermometer).

## Fräsbarkeit Motorhalter (MECH-MAN-005)

**Prüfskript (Version 21):**
- Flächen: nur Ebenen und Zylinder (Achse X oder Z). Kleinster Zylinderradius **1,5 mm**.
- Die 9 konkaven Kanten parallel zu X haben **R 1,5** (`ma_r_innen`, ein Element „mh innenradien“). Das sind die Übergänge der Wandkontur zu den Augen und zwischen den Kreisen.
- **Fuß 3:** Die 2 senkrechten Innenkanten (Aussparung um den Kopf der rechten Lagerbock-Schraube und Übergang zum Fuß an Y −24) haben **R 1,5** („mh fuß 3 innenradien“), gefräst von oben bzw. unten.

**Konkave Kanten ohne Radius:**
- Unbedenklich:
  - Bodenkanten quer zur Werkzeugachse: Fuß ↔ Wand-Vorderseite, Boss ↔ Wand-Rückseite, Einsatzgründe.
  - Kreiskanten der Bosse.
- Bewusst ohne Radius:
  - Die zwei Ecken des Lagerbock-Ausschnitts (Y ±18,8 / Z 37,8). Ein Radius 1,5 käme der Schiene des Lagerbocks auf 0,09 mm nahe. Für die Alu-Version dort Freistiche („Dogbone“) vorsehen.
  - Kurze Kanten am Fuß (Z-Kanten 0,3 und 6,4 mm an Y −24 bzw. −46), beim Fräsen von unten.

**2,5D in drei Aufspannungen:**
- Vorderseite in X: Fenster, Durchgang, Schlitz, Ausschnitt, Einsätze.
- Rückseite in X: Klemmbosse.
- Unterseite in Z: Fuß mit Fuß 3, 3 Fuß-Einsätze, Aussparung von Fuß 3 (durchgehend in Z).

Keine Hinterschnitte. Abweichung von „einer Aufspannung“: Der Fuß steht senkrecht zur Wand, das ist bei einem Winkelhalter nicht vermeidbar.

## Druckhinweise (MECH-MAN-013)

| Teil | Lage auf dem Bett | Stützen | Hinweis |
|---|---|---|---|
| Motorhalter | Unterseite des Fußes (Z 29) | im Fenster oben (Bogen r 18,3), unter den Klemmbossen hinten | Die Halterwand steht senkrecht, die Lasten aus dem Motor liegen in ihrer Ebene bzw. am Übergang zum Fuß. Der linke Teil der Wand hängt nur über den Bogen über E2 am rechten (Schlitz unter E2). |
| Motorplatte | Rückseite des Sockels (X −92,1) | unter dem Flansch (2,5 mm, ragt bis 9 mm über den Sockel) | Ansenkungen der Motorschrauben auf dem Bett. |
| Rahmen | obere Platte (Z 76,6) | unter dem Boden und den Laschen | Wände wachsen senkrecht. Über dem Ausschnitt der Vorderwand liegt eine Brücke ca. 39 mm. Das Sackloch Ø 6,5 im Polster rechts ist waagerecht und nach unten offen (Bogen druckt als Brücke). |
| Kragen | Stirnseite (X −60,6) | keine | in X extrudiert; die STL gilt für 25Z, für ein anderes Ritzel neu exportieren |
| Abdeckung oben, unten links, unten rechts | Rückwand (X −108,1) | keine | Alle Teile sind in X extrudiert. Die Unterteile enden über den Schienen des Lagerbocks (Restwand an der Unterkante ca. 1,25 mm), dünne Keile gibt es nicht mehr. Alle STL sind mannigfaltig (Kantenprüfung: jede Kante an genau 2 Dreiecken). |
| Blinddeckel | flach | keine | Presssitz per Probedruck einstellen. |

- **Bauraum:** größtes Teil Motorhalter 29,5 × 88,4 × 54,2 mm, alle ≤ 256 mm.
- **Wandstärken (aus den Parametern):**

  | Stelle | Wand |
  |---|---|
  | Halterwand und Sockel | 4,0 mm |
  | Flansch | 2,5 mm |
  | Abdeckung | 2,0 mm |
  | Rahmen (Platten, Wände, Boden, Schürze) und Kragenring | 1,5 mm |
  | Lasche links | 4,5 mm |
  | Lasche unten | 5,0 mm |
  | Sackloch im Rahmenpolster, Wand vorne bzw. seitlich | 1,2 mm / 1,5 mm |
  | Abdeckung unten über der Schiene des Lagerbocks | ca. 1,25 mm (an der Unterkante) |
  | Einsatz der Rahmenschraube im Halterfuß | 1,8 mm nach oben und unten, 2,0 mm zu den Einsätzen von Fuß 1 und 2 |
  | Lasche unten unter der Bohrung | 2,2 mm |
  | um die Gewindeeinsätze | 1,5 mm (Augen Ø 7) |
  | zwischen Einsatz und Fenster im Halter | 3,5 mm oben, 2,1 mm unten (über den Verstellweg gerechnet) |
  | um die Langlöcher im Flansch | ≥ 2,2 mm (äußeres Ende unten 2,2, oben 2,6) |

- **Toleranzen:** Bohrungen M3 Ø 3,2 (+0,2), Gewindeeinsätze wie Pos. 30 (Ø 4 × 6, vorläufig), Gleitspiel Sockel 0,3 mm je Seite, Fuge zur Motordose 0,5 mm.
- 🔧 Slicer-Prüfung durch den Nutzer.

## Verschraubungen

| Verbindung | Schraube | Klemmlänge | Eingriff im Einsatz (Bohrung 6 mm) |
|---|---|---|---|
| Motorhalter → Grundplatte, alle 3 Löcher des Lochbilds (motor_y − 12, motor_y, motor_y + 12), von unten | 3 × M3 × 8 Senkkopf (Pos. 24) | Grundplatte | Einsätze im Fuß und in Fuß 3 |
| Motorplatte → Halter (Klemmung, Langlöcher) | 2 × M3 × 8 Zylinderkopf (Pos. 17) | 2,5 | 5,5 |
| Abdeckung unten links → Halter, von vorne | M3 × 8 Zylinderkopf (Pos. 17) | 4 | 4 |
| Abdeckung oben links + Rahmenlasche → Halter, von vorne | M3 × 14 Zylinderkopf (Pos. 19) | 4,5 + 4 | 5,5 |
| Abdeckung Lasche rechts, Oberteil → Unterteil rechts, von oben | M3 × 14 Zylinderkopf (Pos. 19) | 8,5 | 5,5 |
| Rahmen unten vorne → Halterfuß, von vorne (Y −34,5 / Z 32,8, zwischen den Einsätzen von Fuß 1 und 2; Kopf Ø 5,5 vor der Lasche, ≥ 2,18 mm neben dem Kragen) | M3 × 10 Zylinderkopf (Pos. 18) | 5 | 5 |
| Kragen (Klemmring) | M3 × 14 Zylinderkopf + Stoppmutter (Pos. 19, 28) | 7 | – |
| Motor → Motorplatte (Werkbank, Schraubensicherung) | 2 × M3 × 6 Senkkopf (Pos. 23), Länge nach dem Messen | 2,3 | – |

Fuß 3 auf dem dritten Loch (X −71 / Y −16,5) steht im Weg der rechten Lagerbock-Schraube. Sie ist deshalb nur bei ausgebautem Motorhalter zugänglich (MECH-MAN-007 geändert, Nutzerentscheidung 2026-12-12).

## Montagefolge, Ritzelwechsel und Wartung (MECH-MAN-007, -018)

**Erstmontage** (Oberdeck noch nicht montiert):
1. **Gewindeeinsätze einschmelzen:**
   - Halter 6: Fuß 3 von unten, Klemmung 2 von vorne, Rahmen 1 vorne im Fuß.
   - Abdeckung 3: Auge oben links, Auge unten links, Lasche unten rechts.
2. **Hinterachse montieren** mit Lagerbock, E2, GB3, GB5 und beiden Lagerbock-Schrauben M3 × 35 von vorne (`docs/hinterachse.md`); die linke Schraube vor dem Akku-Einbau, die rechte vor dem Motorhalter.
3. **Abdeckung:**
   - Unterteile links und rechts von vorne unter GB5 einschieben, bis sie an Gehäuse, Ritzelhals und Lagerbock anliegen. Die Rückwand legt sich auf Augen und Schienen.
   - Oberteil von oben aufsetzen, Lasche rechts mit M3 × 14 von oben.
4. **Motorhalter von oben** einsetzen: Der Schlitz unter E2 geht über GB3, der Ausschnitt über Fuß, Schienen und Augen des Lagerbocks.
   - Geprüft per Skript: 54 mm Hub frei gegen Lagerbock, Köpfe der Lagerbock-Schrauben, E2, GB3, GB5, Becher und Abdeckung. Die Aussparung von Fuß 3 geht von oben über den Kopf der rechten Lagerbock-Schraube.
   - Fuß mit 3 × M3 × 8 Senkkopf von unten an die Grundplatte; Abdeckung unten links mit M3 × 8 von vorne durch den Halter.
5. **Rahmen von vorne** einschieben (Blinddeckel eingedrückt). Die Schürze geht über den linken Kopf der Lagerbock-Schrauben, das Sackloch im Polster über den rechten; das Polster gleitet neben Fuß 3, die linke Wand auf der Längsschiene.
   - Geprüft: 27 mm Weg frei, bei 28 mm trifft er die Regler-Hülle (bei 32 mm den Akkuanschlag rechts). Nach 20…24 mm vorne ist der Weg nach links 80 mm frei. Mit eingesetztem Akku sind nur 10 mm frei, also vorher Akku heraus bzw. noch nicht eingesetzt.
   - Unten vorne M3 × 10 in den Fuß (Werkzeugweg ab Kopf ca. 24 mm bis zum Regler, also vor dem Regler montieren bzw. Regler zur Seite); oben links M3 × 14 durch Rahmenlasche und Halter in das Oberteil der Abdeckung.
6. Oberdeck montieren.
7. **Motor vorbereiten** auf der Werkbank:
   - Ritzel aufstecken, Hinterkante bündig mit dem Wellenende, Madenschraube mit Schraubensicherung.
   - Motor mit 2 × M3 Senkkopf an die Motorplatte, Schraubensicherung mittelfest.
8. **Motor mit Platte von vorne einsetzen** (Regler zur Seite): Dose durch den Ausschnitt der Rahmen-Vorderwand, Sockel ins Fenster, das Ritzel greift in GB5.
   - Zahnspiel einstellen (Papierstreifen-Methode), 2 Klemmschrauben M3 × 8 von vorne anziehen.
9. **Kragen** von vorne über die Dose schieben, bis 0,5 mm vor die Rahmen-Vorderwand (Fühlerlehre). Mit M3 × 14 und Stoppmutter klemmen.
10. Regler und Akku einsetzen.

**Ritzelwechsel** (ohne Oberdeck, Halter, Rahmen oder Abdeckung abzubauen). Geprüft per Skript: Kopien von Motor, Motorplatte, Ritzel und Kragen schrittweise verschoben, Interferenz mit allen Körpern.
1. Akku abstecken.
2. **Regler** (im Skelett 2 mm vor dem Motor) lösen und zur Seite legen.
3. 2 Klemmschrauben herausdrehen.
4. Motor mit Platte und Kragen **25 mm nach vorne** ziehen. Ohne Regler sind 32 mm frei (auch über der Lasche des Rahmens), bei 33 mm trifft der Motor die Mittelstütze.
5. Madenschraube von rechts lösen, Ritzel **9 mm nach hinten** von der Welle ziehen und **nach rechts** herausnehmen. Geprüft: frei bis 30 mm seitlich.
6. Neues Ritzel aufstecken, Madenschraube mit Schraubensicherung. Motor zurückschieben, Zahnspiel einstellen, klemmen, Regler zurück.

Bei einem Wechsel innerhalb 20Z–25Z bleiben alle Druckteile gleich, außer dem **Kragen**: Er wird passend zum neuen Ritzel neu exportiert und gedruckt (Nutzerentscheidung 2026-12-12). Zum Tausch des Kragens wird der Motor mit Platte ganz nach vorne herausgenommen (wie unter Wartung, Schritt 1), der alte Kragen vorne von der Dose gezogen und der neue aufgeschoben.

**Wartung** (Motorhalter ausbauen, MECH-MAN-018):
1. Akku heraus, Regler zur Seite, Kragen lösen, Motor mit Platte nach vorne heraus.
2. **Rahmen** lösen (2 Schrauben), **20…27 mm nach vorne** ziehen und **nach links durch den Akkuschacht** herausnehmen. Geprüft: nach 20…24 mm vorne 80 mm seitlich frei; nach rechts stößt er an den Empfänger.
3. 3 Schrauben des Fußes von unten und die Schraube Abdeckung unten links lösen.
4. **Oberdeck abnehmen** und den **Motorhalter nach oben** herausheben (54 mm Hub frei). Vor der Halterwand steht der Sockel des vorderen E2-Lagers, darunter der Lagerbock-Fuß; nach vorne und zur Seite ist kein Weg frei.

Das entspricht MECH-MAN-018 in der geänderten Fassung (Nutzerentscheidung 2026-12-12: Ausbau des Motorhalters mit abgenommenem Oberdeck zulässig).

**Lagerbock-Schrauben** (Werkzeugweg Ø 5,5 ab Kopf in +X):
- rechts: nur bei ausgebautem Motorhalter (und Rahmen), dann 60 mm frei bis zur Mittelstütze. Eingebaut steht Fuß 3 ca. 1 mm vor dem Kopf (geänderte Fassung von MECH-MAN-007, Nutzerentscheidung 2026-12-12). Der Lagerbock wird nur zum Ausbau des Diffs gelöst; dafür ist das Oberdeck ohnehin ab (`docs/hinterachse.md`).
- links: ohne Akku 80 mm frei, mit Akku 5 mm, „links ohne Akku“ wie gefordert.

## Änderungen an der Hinterachse (MECH-MAN-012)

**Version 17** von „open-rc-car-hinterachse“ (aus Version 16): Freischnitt Ritzel an der Gehäusetrommel und die Kopien `ha_ma_*` aus Fassung 1 sind **entfernt**.
- **Grund:** Sie gehörten zur alten Zahnebene X −105,5. Das Ritzel liegt jetzt bei X −103,1…−95,1 vor der Trommel; Ritzel ↔ Gehäuse rechts 6,2 mm ohne Freischnitt.
- **Geometrie:** Der Freischnitt lag in Version 16 nicht mehr im Material. Die STL der Gehäusehälften aus Version 17 sind deshalb bytegleich mit denen aus Version 16, nur `cad/fusion/hinterachse.f3d` und `cad/step/hinterachse.step` sind neu exportiert.
- **Nicht geändert:** Lagerung, Zahneingriff, Lagerbock und Aufhängung.
- **Schnittstellen:** Die Favoriten-Parameter (`ha_hz_*`, `ha_e2*`, `ha_lb_*`, `ha_gh_*` usw.) leitet der Mittelantrieb ab. Kopien gibt es keine mehr.
- **Nachweise der Hinterachse:** bleiben gültig, weil sich die Geometrie nicht ändert. Nachgezogen in `docs/hinterachse.md`.

## Parametertest (MECH-MAN-001)

Am Stand von Version 21 wiederholt, jeweils zurückgesetzt. Bei allen Tests Zeitleiste ohne Fehler, jeder Körper ein Stück, keine Überschneidung zwischen den Teilen des Mittelantriebs und dem Lagerbock.

| Test | Ergebnis |
|---|---|
| `ma_ritzel_zaehne` 25 → 20 | Zeitleiste ohne Fehler. Ritzel, Motor, Motorplatte und Kragen wandern auf 27,0 mm Achsabstand; Halter, Rahmen und Abdeckung bleiben (Bilder oben). |
| Motor, Motorplatte, Kragen und Ritzel ± 0,5 mm quer (Kopien, 20Z und 25Z; zusammen der ganze Verstellweg 26,5…29,0 mm) | keine ungewollte Überschneidung, Zahnradraum geschlossen, Kragen ↔ E1-Hülle ≥ 1,00 mm |
| `ma_gb5_b` 6 → 7 mm (Bausatzmaß +1 mm) | ohne Fehler. Die Rückwand der Abdeckung bleibt, weil das 8 mm breite Ritzel die Lage bestimmt (`max(ma_ritzel_l; ma_gb5_b)`). 3 mm Abstand bleiben. |
| `ma_gb5_d` +1 mm | ohne Fehler; Halter, Rahmenlasche und Abdeckung folgen, GB5 ↔ Abdeckung 3,0 mm |
| `ma_ritzel_l` +1 mm | ohne Fehler; die Abdeckung wird hinten länger |
| `ma_motor_loch_a` 25 → 26 mm | ohne Fehler, Bohrungen wandern |

## Prüfanleitung Tischtest (MECH-MAN-016)

**Ziel:** Das Heck lässt sich auf dem Tisch antreiben; der Failsafe stoppt den Motor.

**Vorbereitung** (vor dem ersten Anschließen des Akkus):
1. **Mechanik:** Hinterachse, Mittelantrieb mit Abdeckung, Rahmen, Blinddeckel und Kragen **vollständig montiert**. Zahnspiel eingestellt, das Ritzel dreht von Hand mit den Rädern ohne Klemmen.
2. **Heck aufbocken**, beide Hinterräder frei in der Luft, Fahrzeug gegen Wegrutschen sichern. Hände, Kabel und Werkzeug von Rädern und Antriebswellen fernhalten.
3. **Elektronik** provisorisch mit Klettband: Regler WP10BL60 G2, Empfänger HR7E, UBEC auf 6,0 V. **Rote Ader des Regler-Steuerkabels abziehen** (UBEC versorgt Empfänger und Servo, Entscheidung 2026-10-27).
4. **Regler einstellen** (Hobbywing-Anleitung): Akkutyp LiPo, **Unterspannung 3,4 V/Zelle**, Einstellungen gegen Lastspitzen nach [Reglereinstellungen](#reglereinstellungen-ohne-rutschkupplung-mech-man-017).
5. **Sender und Empfänger binden** (ELRS, Regulatory Domain EU_CE_2400). **Failsafe Kanal 1 (Lenkung) und Kanal 2 (Gas) = 1500 µs** einstellen (Entscheidung 2026-10-26) und ohne Motor prüfen: Sender aus → Servo geht in die Mitte.
6. Regler auf den Sender einmessen (Neutral, Vollgas, Vollbremse) nach Hobbywing-Anleitung.
7. Akku 2S in der LiPo-Schutztasche bereitlegen, Feuerlöschmittel bzw. Sand in Reichweite.

**Ablauf:**
1. Sender einschalten, Gas auf neutral. Akku anstecken, Regler einschalten. Prüfen: Motor steht.
2. Gas **langsam** erhöhen bis ca. 20 %, dann bis ca. 50 %. Drehrichtung prüfen (vorwärts), auf Geräusche (Zahneingriff, Schleifen an Abdeckung, Rahmen oder Kragen) und Vibrationen achten. Rückwärts und Bremse kurz prüfen.
3. **Failsafe:** Bei ca. 30 % Gas den **Sender ausschalten** → der Motor muss **≤ 1 s** stoppen (Stoppuhr bzw. Video mitlaufen lassen), die Lenkung geht in die Mitte.
4. Sender wieder einschalten, Gas neutral, Regler aus.
5. **Akku sofort abstecken**: Der Reglerschalter schaltet Empfänger und Servo nicht ab.
6. Nach dem Test: Motor- und Haltertemperatur messen (Infrarot-Thermometer, ≤ 80 °C), Klemmschrauben und Madenschraube nachziehen, Zahnspiel prüfen.

**Abnahme:**
- Motor steht ≤ 1 s nach Abschalten des Senders, Lenkung neutral.
- Zahnräder laufen ohne Klemmen und ohne Überspringen.
- Keine Berührung zwischen drehenden Teilen und Abdeckung oder Rahmen (Schleifspuren prüfen).

### Tischtest (vom Nutzer auszufüllen)

| Datum | Ritzel | Failsafe: Motor steht nach … s | Lenkung neutral | Zahnräder (Klemmen / Überspringen / Geräusch) | Motortemperatur | Bemerkung |
|---|---|---|---|---|---|---|
| | | | | | | |

## Reglereinstellungen ohne Rutschkupplung (MECH-MAN-017)

Ohne Rutschkupplung schützt nur der Regler den Antrieb vor Lastspitzen. Empfehlung für den Start; Bezeichnungen und Stufen laut Anleitung des Hobbywing QuicRun WP10BL60 G2 prüfen, Einstellung per Programmierkarte oder Tastenfolge:
- **Punch / Anfahrkraft:** niedrig (unterste bis zweite Stufe); erst nach der Erprobung erhöhen.
- **Maximale Bremskraft:** begrenzt, ca. 50 %. **Schleppbremse (Drag Brake):** 0 %.
- **Rückwärts:** auf ca. 50 % begrenzen, Modus „Vorwärts/Bremse/Rückwärts“ mit Verzögerung.
- **Unterspannung:** 3,4 V/Zelle (Pflicht, LiPo-Schutz).
- **Fahrweise:** nicht mit Vollgas landen, kein Vollgas aus dem Stand auf griffigem Untergrund.

## Messpunkte bei Lieferung

Danach Parameter ersetzen und die Prüfskripte wiederholen (Interferenz, Abstände, „geschlossen“). Erst dann drucken.
1. **Motorritzel 24Z/25Z (Pos. 13):** Länge, Zahnbreite, Bund (vorne oder hinten), Lage und Gewinde der Madenschraube (`ma_ritzel_l`). Das Ritzel muss GB5 voll überdecken, die Wellenreserve ≥ 0 bleiben.
2. **Motor 3652SL G2:** Wellenlänge (15 mm laut Datenblatt, `ma_welle_l`), Lochbild (`ma_motor_loch_a`, Annahme 25 mm), Gewindetiefe im Flansch (danach Länge der Senkschrauben Motor ↔ Platte festlegen: M3 × 6 greift nach dem jetzigen Modell nur ca. 2 mm, Ziel ≥ 3 mm, nicht bis zum Grund), Lagerbund am Flansch (`ma_motor_bund_d`, Annahme Ø 13), Kabelabgang (für Kabelführung und Reserve beim Ritzelwechsel).
3. **Gewindeeinsätze M3 kurz:** Bohrung und Länge (`ha_einsatz_d`, `ha_einsatz_t`, wirken auch hier).
4. **Probedruck:** Gleitspiel Sockel/Fenster (`ma_spiel`), Fuge Kragen und Rahmen zur Motordose, Presssitz Blinddeckel, Anlage der Abdeckung auf Augen und Schienen des Lagerbocks, Polster des Rahmens neben Fuß 3.

## 4WD und Parametrik (MECH-MAN-021, KANN)

Für 4WD wird nur der **Blinddeckel weggelassen**. Der Kragen hält ohnehin ≥ 1 mm zur E1-Hülle, weil er zum Ritzel passt.
- Die E1-Öffnung in der Rahmen-Vorderwand (r 6,75 = Becher-Hülle + 1 mm) lässt die Kardanwelle (Ø 8,8) mit 2,35 mm frei.
- Die Motordose bleibt in jeder Stellung ≥ 2,75 mm neben der E1-Hülle.
- Halter, Abdeckung und Motorplatte bleiben unverändert.

## Vorgaben an die nächsten Baugruppen

- **Elektronikhalter:**
  - **Regler:** Er liegt im Skelett 2 mm vor dem Motor. Für Ritzelwechsel und Motorausbau braucht der Motor 25 mm Weg nach vorne. Der Regler muss also abnehmbar sein (Klett) oder mindestens 25 mm weiter vorne liegen.
  - **Empfänger:** leicht abnehmbar.
  - **Klemmschrauben:** von vorne erreichbar halten (oben Y −44,5 / Z 76,5, unten Y −52,6 / Z 49,0).
  - **Motorkabel:** mit mindestens 40 mm Reserve verlegen. Die Kabelführung zum Regler darf keine drehenden Teile und nicht den Akku-Entnahmeweg kreuzen.
- **Spätere Rutschkupplung:** braucht ca. 30 mm auf E2 und damit eine eigene E2 oder ein längeres Getriebe.
- **4WD:** siehe oben; Blinddeckel weg, E1 einbauen.

## Entscheidungen in der Umsetzung (nicht im Anforderungsdokument vorgegeben)

- **Verstellung waagerecht quer**, keine Schwenkung um E2. Rahmenplatten oben und unten liegen an den Berührlinien der Dose, die Fuge bleibt beim Verstellen gleich (Nutzerentscheidung 2026-12-12, umgesetzt so).
- **Flansch der Motorplatte vor der Halterwand**, Gewindeeinsätze im Halter, Langlöcher im Flansch. Mit dem Flansch hinter der Wand ließe sich die Motorplatte nur vor dem Halter montieren. Der Rahmen wäre dann nicht mehr einzusetzen, weil sein Boden unter der Dose liegt.
- **Motorhalter von oben** mit Schlitz unter E2, **Boden und Schürze am Rahmen**. Vor der Halterwand steht der Sockel des vorderen E2-Lagers (Y ±6,5, Z 37…51). Der Halter passt deshalb weder von vorne noch von rechts; der Boden unter dem Becher geht nur von vorne.
- **Linke Rahmenwand hinten auf der Längsschiene** statt neben dem Becher. So bleibt der Raum über dem linken Auge des Lagerbocks innen, und der Rahmen lässt sich ohne Lösen der Lagerbock-Schraube nach vorne ausbauen.
- **Rückwand der Abdeckung bis auf den Lagerbock**: Sie schließt die Rillen zwischen Auge und Schiene, die sonst unter der Abdeckung ins Freie liefen.
- **Rahmenlasche links unter der Schraube der Abdeckung oben links**: Eine eigene Schraube oben hätte mit dem Kopf auf der oberen Rahmenplatte gesessen, und höher geht es wegen des Oberdecks nicht.
- **Kragen unten gekürzt** (ab Z 37,1, unter dem Ausschnitt der Vorderwand) und **Klemmauge 5 mm über der Achse**: Beides hält die Werkzeugwege der Rahmenschraube und der unteren Klemmschraube frei.
- **Fuß 3 mit nach oben offener Aussparung** um den Kopf der rechten Lagerbock-Schraube (Kopf + 1 mm für R 1,5), damit der Halter nach oben heraus geht. Den Raum über dem Kopf schließt ein **Polster am Rahmen** mit Sackloch (0,5 mm Ringspalt und axial, 1,2 mm Wand vorne); die Schürze endet rechts an Fuß 3.
- **Rahmenschraube zwischen Fuß 1 und Fuß 2** (Y −34,5, Z 32,8) ohne Senkung, M3 × 10: An der alten Stelle (Y −27,5) schnitt ihr Einsatz den Einsatz von Fuß 2, und unter der Senkung blieben 0,75 mm Wand (Review 2). Die Lasche reicht jetzt bis auf die Grundplatte. Der Kopf steht vor der Lasche unter dem gekürzten Kragen (≥ 2,18 mm Abstand).
- **Lappen unten an der Motorplatte**, mit 1 mm Abstand um den Empfänger ausgespart: deckt das Fenster der Halterwand unter dem Flansch ab (Review 2).
- **Flansch der Motorplatte r 31 statt 29,5 und ab 5 statt 6 mm neben der Motorachse** (Review 3): Am äußeren Ende der Langlöcher blieben nur 0,70 bzw. 1,08 mm Wand, jetzt ≥ 2,2 mm. Zur E2-Seite deckt der Flansch das Fenster der Halterwand weiter ab (Schlitze ≤ 0,47 mm) und hält 1 mm zum Rahmen.
- **Abdeckung unten ohne Keile:** Die Unterteile enden über den Schienen des Lagerbocks; die Rillen zwischen Auge und Schiene gehören zum Zahnradraum und sind hinten von der Rückwand geschlossen (Review 1, G2).

## Parameterliste (neue Benutzerparameter)

109 Benutzerparameter mit Präfix `ma_`, jeder mit Kommentar. Abgeleitete Parameter von Skelett und Hinterachse stehen mit `_Ref`. Werte mit Ritzel 25Z.

| Parameter | Wert | Ausdruck | Kommentar |
|---|---|---|---|
| `ma_ritzel_zaehne` | 25 | `25` | Motorritzel: eingebaute Zähnezahl, Startwert 25Z (Pos. 13); zulässig 20Z bis 25Z (Nutzerentscheidung 2026-11-01) |
| `ma_z_min` | 20 | `20` | Motorritzel: kleinste zulässige Zähnezahl (MECH-MAN-004) |
| `ma_z_max` | 25 | `25` | Motorritzel: größte zulässige Zähnezahl (MECH-MAN-004) |
| `ma_reserve_a` | 0,5 | `0.5 mm` | Zahnspiel: Verstellreserve über den Ritzelbereich hinaus je Richtung (MECH-MAN-004) |
| `ma_a` | 28,5 | `zahn_modul_Ref * ( hz_zaehne_Ref + ma_ritzel_zaehne ) / 2` | abgeleitet: Achsabstand E2 (GB5) zu Motorachse für das eingebaute Ritzel |
| `ma_a_min` | 26,5 | `zahn_modul_Ref * ( hz_zaehne_Ref + ma_z_min ) / 2 - ma_reserve_a` | abgeleitet: kleinster Achsabstand des Verstellbereichs (20Z - Reserve) |
| `ma_a_max` | 29 | `zahn_modul_Ref * ( hz_zaehne_Ref + ma_z_max ) / 2 + ma_reserve_a` | abgeleitet: größter Achsabstand des Verstellbereichs (25Z + Reserve) |
| `ma_a_mid` | 27,75 | `( ma_a_min + ma_a_max ) / 2` | abgeleitet: Mitte des Verstellbereichs (Lage der Klemmschrauben im Halter und Mitte von Fenster und Langlöchern) |
| `ma_a_weg` | 2,5 | `ma_a_max - ma_a_min` | abgeleitet: Verstellweg der Motorachse (waagerecht, quer zur Fahrtrichtung) |
| `ma_ritzel_d` | 16,2 | `zahn_modul_Ref * ( ma_ritzel_zaehne + 2 )` | abgeleitet: Kopfkreis des eingebauten Ritzels |
| `ma_ritzel_d_max` | 16,2 | `zahn_modul_Ref * ( ma_z_max + 2 )` | abgeleitet: Kopfkreis des größten Ritzels (25Z) |
| `ma_ritzel_l` | 8 | `ritzel_b_netto_Ref` | Motorritzel: Breite 8 mm, vorläufig (= ritzel_b_netto Skelett, Pos. 13 am Teil messen) |
| `ma_hz_x` | -99,1 | `ritzel_x_Ref` | abgeleitet: Zahnebene (Mitte GB5 = Mitte Ritzel), gemessen über E2 (Skelett ritzel_x, -99,1) |
| `ma_gb5_d` | 43,2 | `hz_d_Ref` | Hauptzahnrad GB5: Kopfkreis 70Z Modul 0,6 rechnerisch 43,2 (gemessen Ø 42,6, Hüllkörper mit dem größeren Wert) |
| `ma_gb5_b` | 6 | `hz_b_Ref` | Hauptzahnrad GB5: Zahnbreite 6 mm, gemessen 2026-12-10 |
| `ma_gb3_d` | 12 | `12 mm` | Mitnehmer GB3: außen Ø 12, gemessen 2026-12-10 [M1 § 1] |
| `ma_gb3_l` | 11,6 | `e2_mitnehmer_l_Ref` | Mitnehmer GB3: Länge 11,6 mm, gemessen (= e2_mitnehmer_l Skelett) |
| `ma_gb3_x_vorne` | -86,4 | `ha_e2v_x_Ref - ha_e2_lager_b_Ref / 2` | abgeleitet: Vorderseite GB3 = Rückseite vorderes E2-Lager (Stapel ohne Luft, gemessen) |
| `ma_flansch_x` | -88,1 | `motor_flansch_x_Ref` | abgeleitet: Motorflansch = Vorderseite Halterwand (Skelett motor_flansch_x, -88,1) |
| `ma_wand_d` | 4 | `motorhalter_dicke_Ref` | Motorhalter: Dicke der Halterwand = Vorderwand der Zahnradabdeckung (Skelett motorhalter_dicke, 4 mm) |
| `ma_wand_x` | -92,1 | `ma_flansch_x - ma_wand_d` | abgeleitet: Rückseite Halterwand (3 mm vor Ritzel und GB5) |
| `ma_luft_zahn` | 3 | `abdeckung_abstand_Ref` | Abstand Zahnräder zu stehenden Teilen 3 mm (MECH-SKE-014, MECH-MAN-007) |
| `ma_abd_wand` | 2 | `abdeckung_wand_Ref` | Zahnradabdeckung: Wand 2 mm (Skelett abdeckung_wand) |
| `ma_luft_dreh` | 2 | `2 mm` | Abstand zu drehenden Teilen außer Zahnrädern (MECH-MAN-007) |
| `ma_luft_stat` | 1 | `1 mm` | Mindestabstand zu nicht verbundenen Teilen (MECH-MAN-005, -008) |
| `ma_fuge` | 0,5 | `0.5 mm` | Fuge zur Motordose bzw. zwischen gleitenden Teilen (MECH-MAN-006: <= 1 mm, MECH-MAN-019: <= 0,5 mm) |
| `ma_platte` | 1,5 | `1.5 mm` | Rahmen: Plattendicke (Druck, >= 1,2 mm) |
| `ma_spiel` | 0,3 | `0.3 mm` | Gleitspiel Sockel der Motorplatte im Fenster der Halterwand je Seite (vorläufig, Probedruck) |
| `ma_motor_d` | 36 | `motor_d_Ref` | Motor 3652SL G2: Ø 36 (Skelett, Lindinger [E2]) |
| `ma_motor_l` | 52 | `motor_l_Ref` | Motor: Länge 52 (Skelett) |
| `ma_welle_d` | 3,175 | `3.175 mm` | Motorwelle Ø 3,175 (Lindinger [E2]) |
| `ma_welle_l` | 15 | `motor_welle_l_Ref` | Motorwelle: Länge 15 mm (Skelett) |
| `ma_motor_bund_d` | 13 | `13 mm` | Motor: Lagerbund am Flansch Ø 13, Annahme, am Motor messen |
| `ma_motor_loch_a` | 25 | `25 mm` | Motor: Lochbild 2 x M3 im Abstand 25 mm, Annahme wie Größe 540, am Motor messen |
| `ma_sockel_r` | 18 | `18 mm` | Motorplatte: Radius des Sockels im Fenster der Halterwand (Kreis um ma_sockel_e nach außen versetzt: zur E2-Seite 15,5, außen 20,5, oben/unten 17,8, damit der Flansch vor der Wand angebunden ist und der Rahmen frei bleibt) |
| `ma_flansch_d` | 2,5 | `2.5 mm` | Motorplatte: Dicke des Flansches vor der Halterwand (Langlöcher für die Klemmschrauben) |
| `ma_flansch_ri` | 18,5 | `ma_motor_d / 2 + ma_fuge` | abgeleitet: Motorplatte, Flansch vor der Halterwand ab diesem Radius um die Motorachse (Fuge zur Motordose) |
| `ma_flansch_ra` | 31 | `31 mm` | Motorplatte: Flansch vor der Halterwand bis Radius 31 um die Motorachse (Wand am äußeren Langloch-Ende >= 2,2 mm, Kopf der Klemmschraube trägt voll) |
| `ma_klemm_r` | 26 | `26 mm` | Klemmschrauben M3: Radius um die Motorachse in Mittelstellung (Einsatz im Halter >= 1,5 mm zum Fenster, Kopf Ø 6 neben der Motordose) |
| `ma_klemm_w` | 50 | `50 deg` | Klemmschraube oben: Winkel zur waagerechten Richtung weg von E2 |
| `ma_abd_rg` | 24,6 | `ma_gb5_d / 2 + ma_luft_zahn` | abgeleitet: Zahnradabdeckung innen, Radius um E2 (Kopfkreis GB5 + 3 mm) |
| `ma_abd_rr` | 11,1 | `ma_ritzel_d_max / 2 + ma_luft_zahn` | abgeleitet: Zahnradabdeckung innen, Radius um die Motorachse über den Verstellbereich (Kopfkreis 25Z + 3 mm) |
| `ma_abd_x_innen` | -106,1 | `ma_hz_x - max(ma_ritzel_l; ma_gb5_b) / 2 - ma_luft_zahn` | abgeleitet: Innenseite Rückwand der Zahnradabdeckung (3 mm hinter Ritzel bzw. GB5) |
| `ma_abd_x_hinten` | -108,1 | `ma_abd_x_innen - ma_abd_wand` | abgeleitet: Rückseite der Zahnradabdeckung (muss vor X -109 bleiben, Querlenkerbock rechts vorne, MECH-MAN-007) |
| `ma_wand_rm` | 26,5 | `26.5 mm` | Motorhalter: Außenkontur der Halterwand, Radius um die Motorachse über den Verstellbereich |
| `ma_schlitz_b` | 16 | `ma_gb3_d + 2 * ma_luft_dreh` | Motorhalter: Durchgang für E2 mit GB3 (Ø 12 + 2 x 2 mm) und Montageschlitz darunter bis zum Lagerbock: der Halter wird von oben über GB3 und den Lagerbock gesetzt (vor der Wand steht der Sockel des vorderen E2-Lagers) |
| `ma_lb_huelle_z` | 37,337 | `ha_lb_schiene_z_Ref` | Schnittstelle Lagerbock: Oberkante der Längsschienen (= Hüllkante des Lagerbocks unter GB5); die Halterwand endet darüber |
| `ma_lb_huelle_y` | 18,3 | `ha_lb_fuss_y_Ref + ha_lb_schiene_b_Ref` | Schnittstelle Lagerbock: Außenkante der Längsschienen quer |
| `ma_rahmen_x_vorne` | -61,1 | `kardan_hinten_x_Ref + ma_luft_dreh + ma_platte` | abgeleitet: Vorderseite der Vorderwand des Rahmens (2 mm vor dem Becher von E2) |
| `ma_rahmen_y_links` | 11 | `akku_y_innen_Ref - ma_luft_stat` | abgeleitet: Außenseite der linken Rahmenwand (1 mm neben dem Akku) |
| `ma_rahmen_y_rechts` | -30,5 | `-ma_a_max - ma_platte` | abgeleitet: rechte Kante der Rahmenplatten (über die Berührungslinie oben/unten der Motordose hinaus) |
| `ma_rahmen_z_oben` | 75,1 | `antrieb_z_Ref + ma_motor_d / 2 + ma_fuge` | abgeleitet: Unterseite der oberen Rahmenplatte (Fuge zur Motordose, bleibt beim Verstellen gleich) |
| `ma_rahmen_z_unten` | 38,1 | `antrieb_z_Ref - ma_motor_d / 2 - ma_fuge` | abgeleitet: Oberseite der unteren Platten (Fuge zur Motordose) |
| `ma_e1_r` | 6,75 | `kardan_becher_d_Ref / 2 + ma_luft_stat` | abgeleitet: E1-Öffnung in der Vorderwand des Rahmens: Kardan-Hülle (netto Ø wie Becher) + 1 mm (MECH-MAN-021), zur Kardanwelle Ø 8,8 bleiben 2,35 mm; mit Blinddeckel verschlossen (MECH-MAN-006, -009) |
| `ma_kragen_r` | 22 | `ma_motor_d / 2 + ma_a_weg + ma_fuge + 1 mm` | abgeleitet: Kragen auf der Motordose, Außenradius (deckt den Ausschnitt der Vorderwand mit 1 mm Überlappung; zur E2-Seite begrenzt durch den Freischnitt E1, ma_kragen_e1_y) |
| `ma_kragen_l` | 2 | `2 mm` | Kragen: Länge in X (vor der Vorderwand, Fuge ma_fuge) |
| `ma_gp_mh_x` | -71 | `-71 mm` | Schnittstelle Grundplatte v12 (Kopie, Grundplatte ohne Favoriten): Lochbild Motorhalter X (gp_mh_x) |
| `ma_gp_mh_dy` | 12 | `12 mm` | Schnittstelle Grundplatte v12 (Kopie): Lochbild Motorhalter quer motor_y +- 12 (gp_mh_dy); alle 3 Löcher genutzt |
| `ma_fuss_x` | -66,1 | `ma_rahmen_x_vorne - ma_lasche_u` | Motorhalter: Vorderkante des Fußes (Anlage der Rahmenlasche unten) |
| `ma_fuss_y1` | -46 | `motor_y_Ref - ma_gp_mh_dy - 5.5 mm` | Motorhalter: Fuß rechts außen (Einsatz + Wand) |
| `ma_fuss_y2` | -24 | `motor_y_Ref + 4.5 mm` | Motorhalter: Fuß innen bis Y -24 (Einsatz + Wand); daran schließt Fuß 3 an |
| `ma_fuss_z` | 36,6 | `ma_rahmen_z_unten - ma_platte` | Motorhalter: Oberkante Fuß = Unterseite der Bodenplatten (2 mm unter der Motordose) |
| `ma_lug_r` | 28,2 | `ma_abd_rg + ma_abd_wand + 1.6 mm` | abgeleitet: Lage der Schraubaugen der Abdeckung links, Radius um E2 (außerhalb des Innenraums) |
| `ma_lug_d` | 7 | `ha_einsatz_d_Ref + 3 mm` | Schraubauge für Gewindeeinsatz M3 (Einsatz + 2 x 1,5 mm Wand) |
| `ma_lug_w1` | -10 | `-10 deg` | Schraubauge Abdeckung unten links: Winkel um E2 ab waagerecht links |
| `ma_lug_w2` | 10 | `10 deg` | Schraubauge Abdeckung oben links: Winkel um E2 ab waagerecht links |
| `ma_kragen_ring` | 1,5 | `1.5 mm` | Kragen: Wand des Klemmrings auf der Motordose |
| `ma_kragen_x` | -60,6 | `ma_rahmen_x_vorne + ma_fuge` | abgeleitet: Hinterkante des Kragens (Fuge zur Vorderwand des Rahmens) |
| `ma_kragen_boss_l` | 6 | `6 mm` | Kragen: Länge des Klemmauges in X (Klemmschraube M3 quer) |
| `ma_lasche_d` | 8,5 | `8.5 mm` | Abdeckung: Höhe der Lasche rechts je Teil (M3 x 14 von oben durch das Oberteil, 5,5 mm Eingriff im Einsatz des Unterteils) |
| `ma_lasche_t` | 4,5 | `4.5 mm` | Rahmen: Dicke der Lasche links (zwischen Schraubenkopf und Halterwand; Schraube der Abdeckung oben links M3 x 14: 4,5 + 4 Wand, 5,5 mm Eingriff, 0,5 mm Reserve zum Grund der 6-mm-Einsatzbohrung) |
| `ma_lug_y2` | 27,772 | `ma_lug_r * cos(ma_lug_w2)` | abgeleitet: Schraube Abdeckung oben links (zugleich Rahmen), quer |
| `ma_lug_z2` | 61,497 | `antrieb_z_Ref + ma_lug_r * sin(ma_lug_w2)` | abgeleitet: Schraube Abdeckung oben links (zugleich Rahmen), Höhe |
| `ma_klemm_w_u` | 17 | `17 deg` | Klemmschraube unten: Winkel unter der Waagerechten weg von E2 (Flansch über dem Empfänger, Werkzeugweg unter dem Klemmauge des Kragens) |
| `ma_klemm_y_o` | -44,462 | `-ma_a_mid - ma_klemm_r * cos(ma_klemm_w)` | abgeleitet: Klemmschraube oben, quer (fest im Halter, Einsatz) |
| `ma_klemm_z_o` | 76,517 | `antrieb_z_Ref + ma_klemm_r * sin(ma_klemm_w)` | abgeleitet: Klemmschraube oben, Höhe |
| `ma_klemm_y_u` | -52,614 | `-ma_a_mid - ma_klemm_r * cos(ma_klemm_w_u)` | abgeleitet: Klemmschraube unten, quer (fest im Halter, Einsatz) |
| `ma_klemm_z_u` | 48,998 | `antrieb_z_Ref - ma_klemm_r * sin(ma_klemm_w_u)` | abgeleitet: Klemmschraube unten, Höhe |
| `ma_flansch_c` | 5 | `5 mm` | Motorplatte: Flansch und Lappen nur weiter als 5 mm von der Motorachse weg von E2 (deckt das Fenster der Halterwand ab, hält >= 1 mm zum Rahmen) |
| `ma_flansch_z_min` | 45 | `platte_oben_Ref + empf_h_Ref + ma_luft_stat` | abgeleitet: Motorplatte, Unterkante des Flansches außen (1 mm über dem Empfänger; Rand um das untere Langloch >= 1,5 mm) |
| `ma_sockel_e` | 2,5 | `2.5 mm` | Motorplatte: Versatz des Sockelkreises von der Motorachse weg von E2 |
| `ma_flansch_z_max` | 81,017 | `antrieb_z_Ref + ma_klemm_r * sin(ma_klemm_w) + 4.5 mm` | abgeleitet: Motorplatte, Oberkante des Flansches (Rand 1,5 mm um das obere Langloch, Abstand zum Oberdeck) |
| `ma_r_innen` | 1,5 | `1.5 mm` | Fräsgerecht: Innenradius an inneren Kanten des Motorhalters (>= 1,5 mm, AGENTS.md) |
| `ma_schuerze_d` | 1,5 | `1.5 mm` | Rahmen: Dicke der Schürze und der Querwand vor dem Lagerbock (schließt zwischen Lagerbock-Fuß und Boden; rechts schließt Fuß 3 des Halters) |
| `ma_lb_kopf_d` | 6,5 | `6.5 mm` | Rahmen: Durchgang der Köpfe der Lagerbock-Schrauben in der Schürze links bzw. Sackloch im Polster rechts (Kopf Ø 5,5 + 2 x 0,5 mm Ringspalt, MECH-MAN-019) |
| `ma_querwand_x` | -79,4 | `ha_lb_x_vorne_Ref + ma_schuerze_d` | abgeleitet: Vorderseite von Schürze und Querwand des Rahmens links vor dem Lagerbock |
| `ma_lasche_u` | 5 | `5 mm` | Rahmen: Dicke der Lasche unten vorne (M3 x 10 Zylinderkopf ohne Senkung, Kopf vor der Lasche unter dem Kragen, 5 mm Eingriff im Einsatz) |
| `ma_ra_schraube_y` | -34,5 | `motor_y_Ref - ma_gp_mh_dy / 2` | Rahmen: Schraube unten vorne in den Fuß des Halters, quer (mittig zwischen den Einsätzen von Fuß 1 und Fuß 2, je 6 mm Achsabstand) |
| `ma_ra_schraube_z` | 32,8 | `platte_oben_Ref + 3.8 mm` | Rahmen: Schraube unten vorne in den Fuß des Halters, Höhe (Einsatz Ø 4 mit 1,8 mm Wand nach oben und unten im Fuß Z 29...36,6) |
| `ma_kragen_auge_h` | 7 | `7 mm` | Kragen: Höhe des Klemmauges (Z), hält den Werkzeugweg der unteren Klemmschraube frei |
| `ma_kragen_auge_dz` | 5 | `5 mm` | Kragen: Klemmauge über der Motorachse (Mutter und Schraubenende bleiben über dem Werkzeugweg der unteren Klemmschraube) |
| `ma_kopf_l` | 3 | `3 mm` | Lagerbock-Schraube M3 x 35 (ISO 4762): Kopfhöhe |
| `ma_fuss3_y` | -16,5 | `motor_y_Ref + ma_gp_mh_dy` | abgeleitet: Motorhalter Fuß 3 auf dem dritten Loch des Lochbilds (motor_y + 12), quer |
| `ma_fuss3_y_innen` | -13 | `ma_fuss3_y + ma_lug_d / 2` | abgeleitet: Motorhalter Fuß 3, Innenkante (Einsatz + Wand 1,5 mm) |
| `ma_fuss3_x_hinten` | -80,4 | `ha_lb_x_vorne_Ref + ma_fuge` | abgeleitet: Motorhalter Fuß 3, Hinterkante (0,5 mm Fuge zur Stirnseite des Lagerbocks) |
| `ma_kopf_x_frei` | -76,9 | `ha_lb_x_vorne_Ref + ma_kopf_l + 2 * ma_fuge` | abgeleitet: Fuß 3, Vorderkante der Aussparung um den Kopf der rechten Lagerbock-Schraube (Kopf + 1 mm, Platz für den Innenradius; Aussparung nach oben offen, Halter geht nach oben heraus) |
| `ma_kopf_y_frei` | -16,25 | `-( ha_lb_s_y_Ref + ma_lb_kopf_d / 2 + ma_fuge )` | abgeleitet: Fuß 3, Seitenkante der Aussparung um den Kopf der rechten Lagerbock-Schraube (Kopf + 1 mm) |
| `ma_polster_y` | -7,75 | `-ha_lb_s_y_Ref + ma_lb_kopf_d / 2 + ma_platte` | abgeleitet: Rahmen, Polster an der Schürze rechts (schließt mit Fuß 3 den Raum über dem Kopf der rechten Lagerbock-Schraube), Innenkante |
| `ma_abd_keil_y` | 17,1 | `ma_lb_huelle_y - 1.2 mm` | abgeleitet: Abdeckung unten, Innenkante über der Längsschiene des Lagerbocks (keine dünnen Keile zum Auge; Restwand >= 1,2 mm) |
| `ma_kragen_e1_y` | -0,5 | `-ma_reserve_a` | Kragen: Mitte des Freischnitts zur E1-Hülle (r ma_e1_r); der Kragen passt zum eingestellten Ritzel und hält bis ma_a - ma_reserve_a >= 1 mm zur E1-Hülle; bei anderer Zähnezahl neu drucken |
| `ma_kragen_auge_b` | 7 | `7 mm` | Kragen: Breite des Klemmauges (quer zur Klemmschraube) |
| `ma_kragen_schlitz` | 1 | `1 mm` | Kragen: Breite des Klemmschlitzes |
| `ma_lasche_l` | 8 | `8 mm` | Abdeckung: Länge der Lasche unten rechts in X |
| `ma_schnitt_rand` | 20 | `20 mm` | Schnittkörper: Übermaß (nur Werkzeugkörper, ohne Einfluss auf die Teile) |
| `ma_polster_x` | -76,2 | `ha_lb_x_vorne_Ref + ma_kopf_l + ma_fuge + 1.2 mm` | abgeleitet: Rahmen, Vorderkante des Polsters rechts (Sackloch für den Kopf der rechten Lagerbock-Schraube, 0,5 mm axial + 1,2 mm Wand) |
| `ma_flansch_u_z` | 38,6 | `ma_rahmen_z_unten + ma_fuge` | abgeleitet: Motorplatte, Unterkante des unteren Flanschlappens (0,5 mm über Boden und Lasche des Rahmens, damit Motor und Platte beim Ritzelwechsel nach vorne frei gleiten); deckt das Fenster der Halterwand unter dem Flansch ab |
| `ma_flansch_u_y` | -60,5 | `-ma_a - ma_flansch_ra - 1 mm` | abgeleitet: Motorplatte, äußere Grenze des unteren Flanschlappens (vom Flansch-Außenradius begrenzt; zum Empfänger begrenzt durch die Hülle mp-empf-frei) |
| `ma_empf_y` | -48 | `empf_y_Ref + empf_b_Ref / 2` | Schnittstelle Skelett: Empfänger, Innenkante quer |
| `ma_empf_z` | 44 | `platte_oben_Ref + empf_h_Ref` | Schnittstelle Skelett: Empfänger, Oberkante |
