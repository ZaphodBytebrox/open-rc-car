# Skelettmodell des Fahrzeugs

- **Anforderungen:** `docs/anforderungen/skelett.md` (Kürzel SKE, Fassung 2)
- **Fusion:** Projekt „open-rc-car“, Design „open-rc-car-skelett“, **Version 19** (Fassung 2 mit den Messwerten des Bausatzes vom 2026-12-10 und der geschätzten Lage der Radachse vom 2026-12-11; v18 ist der Stand vor der Schätzung, v17 derselbe Stand vor dem Angleichen der Parameterkommentare). Ältere Stände: v7–v10 Umstellung auf den TT-02B mit vorläufigen Maßen (v10 nach Review 2); v11–v16 entstanden nur für die Parametertests von Grundplatte, Hinterachse und Karosseriehalter (280 mm und zurück auf 266 mm) und sind maßgleich mit v10.
- **Exporte:** `cad/fusion/skelett.f3d`, `cad/step/skelett.step` (beide aus Version 19). **v20 und v21** (2026-12-12) entstanden nur für den Radstand-Test der Hinterachse (280 mm und zurück auf 266 mm); v21 ist maßgleich mit v19, die Exporte bleiben aus v19. **v22 und v23** (2026-12-28) entstanden ebenso nur für den Radstand-Test der Vorderachse Fassung 2 (v22 = 280 mm, v23 = zurück auf 266 mm, maßgleich mit v21 und v19).
- **Stand:** 2026-12-11 (Messwerte eingearbeitet [M1], Lage der Radachse geschätzt)

Das Skelett ist kein Bauteil. Es ist die Bezugsgeometrie für Grundplatte, Achsen, Mittelantrieb, Lenkung und Elektronikhalter: Fahrzeugparameter, Radpositionen mit Bewegungsraum, Hüllkörper aller räumlich relevanten Bausatz- und Zukaufteile und Bauraum für den späteren 4WD-Antrieb.

> **Fassung 2 (Plattformwechsel):** Spenderplattform ist seit dem 2026-10-28 der **Tamiya TT-02B** (Bausatz Neo Scorcher 58568). Spur, Radstand, Räder, Antriebsstrang und Layout kommen vom TT-02B. Die Fassung 1 mit dem früheren Spender steht in der Git-Historie (PR #5), siehe [Historie](#historie).

## Ergebnis des Meilensteins

| Frage | Ergebnis |
|---|---|
| Passt alles hinein? | **Die Hüllkörper ja.** Die Interferenzanalyse über alle 39 Hüllkörper-Komponenten (+ Root) findet mit Ritzel 25Z und mit Ritzel 16Z jeweils **47 Überschneidungen, alle gewollt, 0 ungewollt** (Tabelle [Interferenz](#interferenzprüfung-mech-ske-010)). Mit den gemessenen Teilen erreicht das Motorritzel jetzt die Zahnebene: **`motor_welle_reserve` = 0,0 mm** (vorher −3,0 mm, siehe [Zahnebene](#zahnebene-ritzel-und-motor)). |
| Länge der Grundplatte | **314,0 mm** (Hinterkante Hinterachsgetriebe bis Vorderkante Vorderachsgetriebe, unverändert) |
| Breite der Grundplatte | **132,0 mm** im breiten Teil (Akku links bis Y = 58 mm, Elektronik rechts bis Y = −74 mm). Hinten 37,2 mm (Getriebe), vorne 46,6 mm (Getriebe links bis Servo rechts). |
| Trennstelle | **`teilung_x` = 0 mm** (Fahrzeugmitte), Stoß mit 30 mm Überlappung von X = −15 bis +15 mm |
| Teile für den Druck | hinten **172,0 × 132,0 mm**, vorne **172,0 × 132,0 mm**, beide einschließlich Überlappung ≤ 250 × 250 mm |
| Schwerpunkt quer | **−4,78 mm** (rechts) neben der Fahrzeugmitte (Grenze 10 mm), über das ganze Design (929,7 g, Räder gewogen 53 / 50 g) |
| Kardanwelle | E1 gemessen 140 mm, Becheröffnungen in der Original-Wanne gemessen 129,2 mm auseinander: Einstecktiefe 5,4 mm je Becher, Längsspiel eingebaut 0,5 mm (gemessen). `kardan_spiel` = 0,00 mm. |
| **Knochen N3** | Nach der Messkette Diff-Becher → Knochen → Radachse → Felge ginge der Knochen über den Federweg hinten bis zu 1,8 mm auf Block. Am Original geht er das nicht, die Kette hat also einen Fehler. Das Original ist nicht zusammengebaut, deshalb ist die Lage der Radachse **geschätzt**: 2,5 mm weiter außen (`radachse_lage_schaetzung`, siehe [Knochen](#knochen-n3-über-den-federweg)). Damit bleiben hinten **0,7 mm bis Block** und 2,24 mm bis ganz draußen, vorne 2,2 / 1,82 mm. Gemessen ist die Blocklänge: Becherränder 42,7 mm auseinander, Knochen auf Block (2026-12-11). |
| Weitere offene Punkte | Wellenwinkel hinten ausgefedert jetzt **29,5°** (Federweg hinten 41 mm), getestet sind 27° (Messpunkt 2). Eine eigene Rutschkupplung passt zwischen die Lager von E2 nicht (`rk_luft` = −9 mm); v1 fährt ohne (Nutzerentscheidung 2026-11-01). |

## Quellen

| Kürzel | Quelle |
|---|---|
| [A1] | Tamiya, Bauanleitung TT-02B Chassis (11053619): https://www.tamiya.com/english/rc/rcmanual/tt02b.pdf. **Enthält keine Längenmaße.** Maße daraus stammen aus den Zeichnungen: Kleinteile am Seitenrand und auf S. 23 sind im Maßstab 1:1 gezeichnet (geprüft an der Schraube MB1 3 × 32 mm: 31,75 mm Schaft gemessen, und an der Radachse N1: 5,07 mm Wellendurchmesser für das Lager 1150 = 5 × 11 mm). Längen aus Explosionszeichnungen sind nur als Verhältnis zu einem 1:1-Teil in derselben Achsrichtung verwertbar. |
| [P2] | Tamiya, Neo Scorcher (TT-02B) 58568, Specifications (Radstand 266 mm, Spur 217/208 mm, Reifen 32/82 und 41/82 mm, Länge 380 mm, Breite 250 mm): https://tamiya.com/english/products/58568/index.html |
| [M1] | Messwerte am Bausatz 58568, gemessen vom Nutzer am 2026-12-10: `docs/messwerte-bausatz.md` (Abschnittsangaben § 1–7 beziehen sich darauf) |
| [K1] | HobbyEtc, X-Spede Alu-Kardanwelle mit Stahlbechern für TT-02 (TTT125HS06): Welle 168 mm × Ø 6 mm, Gelenk vorne 33,5 mm, hinten 41 mm. Vergleichswert für E1 und E2 bis zur Messung, jetzt ersetzt durch [M1]: https://store.hobbyetc.com/parts/view/84121 |
| [E2], [E4], [E8] | wie in `docs/zukaufteile-v1.md` (Motor, Empfänger, UBEC) |

Bausatzteile werden mit der Teilebezeichnung der Anleitung genannt: **E1** Kardanwelle, **E2** Kegelritzelwelle mit Becher (2 ×), **GB2** Kegelritzel, **GB4** Tellerrad, **GB5** Hauptzahnrad 70Z, **N1** Radachse, **N2** Diff-Becher, **N3** Antriebswelle (Knochen), **MB5/MB11** Dämpferfedern hinten/vorne.

## Koordinatensystem (MECH-SKE-003)

- Ursprung: Fahrzeugmitte quer, Mitte zwischen den Achsen längs, Bodenebene.
- **X** längs, positiv nach vorne. **Y** quer, positiv nach links. **Z** hoch, Boden bei Z = 0.
- Konstruktionslage: statisch, fahrfertig, Räder auf dem Boden, Lenkung geradeaus.
- Das Design ist ein **Hybrid-Design** (Komponenten und Bezugsgeometrie in der Wurzel).

Benannte Konstruktionsebenen in der Wurzelkomponente, alle als Versatz der Ursprungsebenen:

| Ebene | Lage | Parameter |
|---|---|---|
| Vorderachse | X = +133,0 mm | `achse_x` |
| Hinterachse | X = −133,0 mm | `-achse_x` |
| Fahrzeugmitte | Y = 0 | Ursprungsebene XZ |
| Boden | Z = 0 | Ursprungsebene XY |
| Unterkante Grundplatte | Z = 25 mm | `bodenfreiheit` |
| Oberkante Grundplatte | Z = 29 mm | `platte_oben` |
| Antriebsachse | Z = 56,6 mm | `antrieb_z` |
| Teilung Grundplatte | X = 0 mm | `teilung_x` |

Dazu je Vorderrad eine Lenkachse (`lenkachse-vl`, `lenkachse-vr`), Schnitt zweier Ebenen bei X = `achse_x` und Y = ±(`rad_y_v` − `lenkachse_versatz`) = ±88,5 mm.

## Aufbau in Fusion

- Jeder Hüllkörper ist eine eigene Komponente, Name nach dem Schema `<baugruppe>-<teil>`, z. B. `elektronik-akku` oder `antrieb-getriebe-hinten`.
- Jeder Körper entsteht aus einer voll bestimmten Skizze im Ursprung der Komponente (Rechteck mittig zum Ursprung oder Kreis um den Ursprung), einer symmetrischen Extrusion und einer Verschiebung (X/Y/Z). Alle Maße der Skizzen, die Extrusionslängen und die Verschiebungen sind Ausdrücke aus Benutzerparametern. Zusammengesetzte Hüllkörper (Zahnradabdeckung, Kardanwelle mit Bechern, Getriebe mit Diff-Bechern, Bewegungsräume) werden mit „Kombinieren“ vereinigt.
- Feste Zahlen gibt es nur bei Lagen auf der Fahrzeugmitte (Verschiebung Y = 0 mm), bei Winkeln von 0° und bei den Ursprungsebenen Fahrzeugmitte und Boden. Das sind Festlegungen des Koordinatensystems, keine Maße eines Hüllkörpers. Prüfskript über alle Modellparameter (Version 18; Version 19 ändert nur Benutzerparameter): keine andere feste Zahl.
- **Vorne und hinten getrennt:** Spur und Radbreite sind beim TT-02B vorne und hinten verschieden. Alle vorderen Komponenten (`*-vl`, `*-vr`) verwenden `rad_y_v`, `rad_breite_v` und `felge_breite_v`, die hinteren `rad_y`, `rad_breite` und `felge_breite`. Die Dämpfer vorne verwenden `daempfer_l_v` und `daempfer_d_v`. **Federweg:** vorne `federweg` (35 mm), hinten `federweg_h` (41 mm, Nutzerentscheidung 2026-12-10); Radräume und Wellenräume hinten sowie die Wellenwinkel hinten hängen an `einfederweg_h`/`ausfederweg_h`.
- Bewegungsraum der Räder: zwei Zylinder in der tiefsten und höchsten Radstellung, verbunden durch einen Quader; vorne zusätzlich als Kreismuster um die Lenkachse mit `lenk_schritte` = 7 Stellungen über ±`lenkwinkel_max` (Schritt 10°) und vereinigt.
- Antriebswellen: schräger Zylinder `antriebswelle_d` × Wellenlänge vom inneren Kreuzstift (Y = ±`diff_abtrieb_y`, Z = `antrieb_z`) zum äußeren Kreuzstift auf Radmittenhöhe. Die Wellenlänge gilt räumlich; das äußere Gelenk liegt bei Y = `diff_abtrieb_y` + √(l² − `antrieb_dz`²) = 83,96 mm. Die Radachse sitzt nach der Messung mit dem Gewindeende 2,9 mm innerhalb der Felgenaußenkante (`radachse_gewinde_innen`) und ist um die geschätzten 2,5 mm (`radachse_lage_schaetzung`) nach außen verschoben: Gewindeende 0,4 mm innerhalb der Felgenaußenkante, Becherrand hinten bei Y ±77,4, vorne ±78,9 (`n1_rand_*_y`).
- Bewegungsraum der Wellen und Radachsen (`antrieb-wellenraum-*`): Die Welle schwenkt um das innere Gelenk von ausgefedert bis eingefedert (`wellen_schritte` = 7 Stellungen), die Radachse folgt dem Rad über den Federweg. Vorne dreht die Radachse zusätzlich mit `lenk_schritte` Stellungen um die Lenkachse, die Welle schwenkt um ±`antriebswelle_v_gier` um eine senkrechte Achse durch das innere Gelenk. Mit den Messwerten liegt das äußere Gelenk 4,54 mm innerhalb der angenommenen Lenkachse (`lenkgelenk_versatz`), der Schwenk ist ±2,22°. `antriebswelle_v_gier` ist mindestens 2°, sonst fallen die 3 Musterstellungen fast zusammen und die Vereinigung in Fusion scheitert.
- Massen: Die Hüllkörper mit belegter Masse haben je ein eigenes Material (`masse-<komponente>`), die Räder je Achse ein gemeinsames Material (`masse-fahrwerk-rad-v`, `masse-fahrwerk-rad-h`, weil die Räder vorne und hinten verschieden breit und schwer sind: `rad_masse_v` 50 g, `rad_masse` 53 g). Die Dichte ist so gesetzt, dass Fusion den Wert des Masse-Parameters anzeigt. Alle anderen Körper haben das Material `masse-null` (0,001 kg/m³). **Die Masse-Parameter sind nicht ans Modell gebunden.** Nach einer Änderung eines Masse-Parameters oder der Maße dieser Hüllkörper den [Massenabgleich](#massenabgleich-skript) ausführen.
- **Referenz für spätere Baugruppen:** Jede Baugruppe entsteht in einem eigenen Fusion-Design im Projekt „open-rc-car“ und übernimmt Benutzerparameter, Bezugsebenen und Hüllkörper per **Ableiten** aus „open-rc-car-skelett“. Alle Benutzerparameter sind als Favoriten markiert (Prüfskript: 194 von 194). Die Umstellung ist eine neue Version desselben Designs. In der Grundplatte (PR #6) wurde die alte Ableitung entfernt und neu angelegt (Fassung 2 der Grundplatte); spätere Änderungen am Skelett werden dort mit „Ableitung aktualisieren“ nachgezogen.

## Parameterliste (MECH-SKE-001, MECH-SKE-002)

194 Benutzerparameter, jeder mit Kommentar (Quelle, „gemessen 2026-12-10 [M1]“, „geschätzt“, „belegt“, „vorläufig“ oder „abgeleitet“), Werte im Startzustand, direkt aus Fusion ausgelesen (Version 19). Gemessene Maße haben keinen Zuschlag mehr. Entfernt mit der Messung: `rk_serie_luft` (das Hauptzahnrad sitzt zwischen den Lagern, nicht vor dem Becher), `daempfer_augen`, `daempfer_feder_h`, `daempfer_feder_v` (ersetzt durch die gemessenen Augenabstände). **Prüfmaße** (`*_spiel`, `*_luft`, `*_reserve`, `e2_frei`, `knochen_*`, `hebel_*`) steuern nichts im Modell; sie zeigen, ob feste Bausatz- und Zukaufteil-Maße zusammenpassen. Die Parameter und Hüllkörper der Fassung 1 sind entfernt (Liste unter [Historie](#historie)). Prüfskript: Suche nach den Bezeichnungen des früheren Spenders und seiner Quellen in Parameternamen, Ausdrücken, Kommentaren und Komponentennamen ergibt 0 Treffer.

**Spur:** Tamiya nennt „Tread“ 217 mm vorne und 208 mm hinten [P2]. Der Wert bezieht sich auf **Radmitte zu Radmitte**: 217 + 32 = 249 mm und 208 + 41 = 249 mm, das ist die Fahrzeugbreite von 250 mm [P2]. Außen über die Räder gemessen wäre das Auto nur 217 mm breit. Deshalb `rad_y` = `spurbreite` / 2.

| Parameter | Ausdruck | Wert | Kommentar |
|---|---|---|---|
| `radstand` | `266 mm` | 266,00 mm | Fahrzeug: belegt, Tamiya TT-02B 58568 Specifications [P2] (Wheelbase 266 mm) |
| `spurbreite` | `208 mm` | 208,00 mm | Fahrzeug: Spur hinten, belegt [P2] (Tread 208 mm hinten); Bezug Radmitte zu Radmitte, weil 208 + 41 = 249 mm ≈ Fahrzeugbreite 250 mm [P2] |
| `rad_durchmesser` | `83 mm` | 83,00 mm | Rad: gemessen 2026-12-10 [M1], Ø mit Reifen 83 mm (Tamiya [P2] nennt 82 mm) |
| `rad_breite` | `39 mm` | 39,00 mm | Rad hinten: gemessen 2026-12-10 [M1], Breite mit Reifen 39 mm ([P2] nennt 41 mm) |
| `bodenfreiheit` | `25 mm` | 25,00 mm | Fahrzeug: Plan, MECH-FZG-006 |
| `federweg` | `35 mm` | 35,00 mm | Federweg vorne (und Startwert allgemein): 35 mm; mit Dämpferhub vorne 18 mm (gemessen) Hebel 1,94 >= 1,5; am Prototyp messen (MECH-SKE-017) |
| `plattenstaerke` | `4 mm` | 4,00 mm | Grundplatte: Plan (Alu) |
| `huelle_zuschlag` | `2 mm` | 2,00 mm | Zuschlag je Seite für vorläufige Hüllkörper (MECH-SKE-007) |
| `einfederweg` | `federweg * 2 / 3` | 23,33 mm | Rad vorne: Annahme 2/3 des Federwegs |
| `ausfederweg` | `federweg - einfederweg` | 11,67 mm | Rad vorne: Annahme 1/3 des Federwegs |
| `lenkwinkel_max` | `30 deg` | 30,00° | Lenkung: Annahme, vorläufig |
| `lenkachse_versatz` | `20 mm` | 20,00 mm | Lenkung: Lenkachse innerhalb der Radmitte, Annahme, vorläufig; für das TT-02B-Rad geprüft über lenkgelenk_versatz |
| `lenk_schritte` | `7` | 7 | Lenkung: Anzahl Radstellungen im Lenk-Bewegungsraum (Schritt 2*lenkwinkel_max/(n-1)) |
| `achse_x` | `radstand / 2` | 133,00 mm | abgeleitet: Radmitte längs |
| `rad_y` | `spurbreite / 2` | 104,00 mm | abgeleitet: Radmitte quer hinten (Spur = Radmitte zu Radmitte) |
| `rad_z` | `rad_durchmesser / 2` | 41,50 mm | abgeleitet: Radmitte Höhe |
| `platte_oben` | `bodenfreiheit + plattenstaerke` | 29,00 mm | abgeleitet: Oberkante Grundplatte |
| `hz_zaehne` | `70` | 70 | Hauptzahnrad: belegt, 70Z (GB5 70T Spur gear, Anleitung [A1] S. 4) |
| `ritzel_zaehne` | `25` | 25 | Motorritzel: Bauraum 16Z bis 25Z (Nutzerentscheidung 2026-10-28), Startwert 25Z = größtes Ritzel; Interferenz auch mit 16 prüfen. Tamiya gibt 16-19Z frei ([A1] S. 19) |
| `hz_d` | `( hz_zaehne + 2 ) * zahn_modul` | 43,20 mm | Hauptzahnrad: Kopfkreis berechnet (z + 2) * m |
| `ritzel_d` | `( ritzel_zaehne + 2 ) * zahn_modul` | 16,20 mm | Motorritzel: Kopfkreis berechnet (z + 2) * m |
| `zahn_achsabstand` | `( hz_zaehne + ritzel_zaehne ) * zahn_modul / 2` | 28,50 mm | Motor: Achsabstand berechnet (z1 + z2) * m / 2 |
| `ritzel_breite` | `ritzel_b_netto + 2 * huelle_zuschlag` | 12,00 mm | Motorritzel: vorläufig, mit Zuschlag |
| `abdeckung_abstand` | `3 mm` | 3,00 mm | Zahnradabdeckung: MECH-SKE-014 |
| `abdeckung_wand` | `2 mm` | 2,00 mm | Zahnradabdeckung: Wand, vorläufig |
| `abdeckung_r` | `hz_d / 2 + abdeckung_abstand + abdeckung_wand` | 26,60 mm | Zahnradabdeckung: abgeleitet |
| `abdeckung_ritzel_r` | `ritzel_d / 2 + abdeckung_abstand + abdeckung_wand` | 13,10 mm | Zahnradabdeckung: abgeleitet |
| `antrieb_luft` | `1 mm` | 1,00 mm | Antrieb: Luft Zahnradabdeckung zu Grundplatte |
| `antrieb_z` | `platte_oben + abdeckung_r + antrieb_luft` | 56,60 mm | abgeleitet: Höhe Kegelritzelwellen, Kardanwelle und Diff-Achsen (Zahnradabdeckung unter dem Hauptzahnrad auf der Grundplatte) |
| `getriebe_b` | `2 * ( n2_rand_y - n2_l ) + 2 * huelle_zuschlag` | 37,20 mm | Getriebe: abgeleitet, Gehäusebreite bis Boden der Diff-Becher N2 (gemessen), mit Zuschlag für die Wand |
| `getriebe_hinter_achse` | `22 mm + huelle_zuschlag` | 24,00 mm | Getriebe: Bauraum des eigenen Gehäuses, Tellerrad GB4 gemessen Ø 39,5 mm (r 19,75) + Wand, mit Zuschlag; Überstand außen über Diff-Achse |
| `getriebe_eingang` | `68.4 mm` | 68,40 mm | Getriebe: Diff-Achse bis Becheröffnung der Kegelritzelwelle E2, in der Original-Wanne gemessen 2026-12-10 [M1] (§ 3) |
| `getriebe_ueber_achse` | `22 mm + huelle_zuschlag` | 24,00 mm | Getriebe: Bauraum des eigenen Gehäuses, Tellerrad GB4 gemessen Ø 39,5 mm (r 19,75) + Wand, mit Zuschlag; Höhe über Diff-Achse |
| `getriebe_l` | `getriebe_hinter_achse + getriebe_vor_achse` | 51,90 mm | Getriebe hinten: abgeleitet (Diff, Kegelritzel, Lager) |
| `getriebe_h` | `antrieb_z + getriebe_ueber_achse - platte_oben` | 51,60 mm | Getriebe: abgeleitet |
| `diff_abtrieb_y` | `n2_rand_y - gelenk_becher` | 27,44 mm | Getriebe: Kreuzstift Diff-Abtrieb N2 quer, abgeleitet aus Messung (N2-Rand minus gelenk_becher); Vorgabe für die Getriebegehäuse |
| `rk_d` | `hz_d + 2 * huelle_zuschlag` | 47,20 mm | Rutschkupplung: vorläufig, mit Zuschlag, Kopfkreis Hauptzahnrad 70Z |
| `rk_l` | `abdeckung_x_vorne - abdeckung_wand - rk_x_hinten` | 13,00 mm | Rutschkupplung/Hauptzahnrad: Bauraum im vollen Ø von der Vorderkante des hinteren Lagers bis zur Vorderwand der Zahnradabdeckung; davor liegt der Motor neben E2 (wie TT-02B) |
| `motor_d` | `36 mm` | 36,00 mm | Motor: belegt, Lindinger [E2] |
| `motor_l` | `52 mm` | 52,00 mm | Motor: belegt, Lindinger [E2] |
| `motor_y` | `-zahn_achsabstand` | -28,50 mm | Motor: abgeleitet, rechts neben der Kegelritzelwelle (wie TT-02B) |
| `antriebswelle_h_l` | `58.5 mm` | 58,50 mm | Antriebswelle N3 (Knochen), vorne und hinten gleich: Kreuzstiftabstand 58,5 mm (gesamt 67), gemessen 2026-12-10 [M1] |
| `antriebswelle_v_l` | `antriebswelle_h_l` | 58,50 mm | Antriebswelle vorne 4WD: gleiches Teil N3 ([A1] S. 10) |
| `antriebswelle_d` | `9 mm` | 9,00 mm | Antriebswelle N3: Ø 9 mm (Welle und Kugelenden), gemessen 2026-12-10 [M1] |
| `radachse_d` | `gelenk_becher_d` | 17,00 mm | Radachse N1: Becher Ø 17 mm (gleich gelenk_becher_d), gemessen 2026-12-10 [M1] |
| `daempfer_feder_d` | `16.5 mm` | 16,50 mm | Dämpfer: Feder außen hinten 16,5 / vorne 15,5 mm, gemessen 2026-12-10 [M1]; nur Information, Hülle über daempfer_d |
| `daempfer_d` | `18 mm` | 18,00 mm | Dämpfer hinten: Körper Ø 18 mm (größter Durchmesser), gemessen 2026-12-10 [M1] |
| `daempfer_l` | `daempfer_aus + daempfer_auge_d` | 102,00 mm | Dämpfer hinten: ausgefedert über die Augen außen, abgeleitet aus Messung |
| `daempfer_y` | `55 mm` | 55,00 mm | Dämpfer: Lage quer, vorläufig (außerhalb der Diff-Becher) |
| `daempfer_dx` | `24 mm` | 24,00 mm | Dämpfer: Versatz zur Fahrzeugmitte hin, vorläufig |
| `daempfer_z_unten` | `35 mm` | 35,00 mm | Dämpfer: unteres Auge, vorläufig |
| `servo_l` | `40.3 mm` | 40,30 mm | Lenkservo: belegt, Lindinger |
| `servo_b` | `20.2 mm` | 20,20 mm | Lenkservo: belegt, Lindinger |
| `servo_h` | `37.2 mm` | 37,20 mm | Lenkservo: belegt, Lindinger |
| `servo_x` | `achse_x - getriebe_v_l + getriebe_hinter_achse - 1.5 mm - servo_l / 2` | 58,75 mm | Lenkservo: Lage vorläufig, hinter dem Vorderachsgetriebe |
| `servo_y` | `-( kardan_becher_d / 2 + 2 mm + servo_b / 2 )` | -17,85 mm | Lenkservo: Lage vorläufig, rechts neben der Kardanwelle |
| `elektronik_y_aussen` | `74 mm` | 74,00 mm | Elektronik: Außenkante rechts, vorläufig (Empfänger neben dem Motor) |
| `regler_l` | `48.5 mm + 2 * huelle_zuschlag` | 52,50 mm | Regler: vorläufig, mit Zuschlag, größtes Maß aus Lindinger 46 / Hobbywing 48,5 |
| `regler_b` | `38 mm + 2 * huelle_zuschlag` | 42,00 mm | Regler: vorläufig, mit Zuschlag, größtes Maß aus Lindinger 36,5 / Hobbywing 38 |
| `regler_h` | `34.3 mm + 2 * huelle_zuschlag` | 38,30 mm | Regler: vorläufig, mit Zuschlag, größtes Maß aus Lindinger 34,3 / Hobbywing 32, mit Lüfter |
| `regler_x` | `motor_flansch_x + motor_l + 2 mm + regler_l / 2` | -7,85 mm | Regler: Lage vorläufig, vor dem Motor |
| `regler_y` | `-( elektronik_y_aussen - regler_b / 2 )` | -53,00 mm | Regler: Lage |
| `ubec_l` | `45 mm + 2 * huelle_zuschlag` | 49,00 mm | UBEC: vorläufig, mit Zuschlag, größtes Maß aus RC Team 43,1 / htmodel 45 |
| `ubec_b` | `32.3 mm + 2 * huelle_zuschlag` | 36,30 mm | UBEC: vorläufig, mit Zuschlag, größtes Maß aus RC Team 32,3 / htmodel 20 |
| `ubec_h` | `16.2 mm + 2 * huelle_zuschlag` | 20,20 mm | UBEC: vorläufig, mit Zuschlag, größtes Maß aus RC Team 12,5 / htmodel 16,2 |
| `ubec_x` | `regler_x + regler_l / 2 + 2 mm + ubec_l / 2` | 44,90 mm | UBEC: Lage vorläufig, vor dem Regler, neben dem Servo |
| `ubec_y` | `-( elektronik_y_aussen - ubec_b / 2 )` | -55,85 mm | UBEC: Lage |
| `empf_l` | `46 mm` | 46,00 mm | Empfänger: belegt, Lindinger [E4] |
| `empf_b` | `26 mm` | 26,00 mm | Empfänger: belegt, Lindinger [E4] |
| `empf_h` | `15 mm` | 15,00 mm | Empfänger: belegt, Lindinger [E4] |
| `empf_x` | `motor_flansch_x + 1 mm + empf_l / 2` | -64,10 mm | Empfänger: Lage vorläufig, rechts neben dem Motor |
| `empf_y` | `-( elektronik_y_aussen - empf_b / 2 )` | -61,00 mm | Empfänger: Lage |
| `akku_l` | `138 mm` | 138,00 mm | Akku: belegt, RC Team |
| `akku_b` | `46 mm` | 46,00 mm | Akku: belegt, RC Team |
| `akku_h` | `25 mm` | 25,00 mm | Akku: belegt, RC Team |
| `akku_x` | `0 mm` | 0,00 mm | Akku: Lage, vorläufig |
| `akku_y_innen` | `12 mm` | 12,00 mm | Akku: Innenkante links, vorläufig (Kardanwelle + Luft) |
| `akku_y` | `akku_y_innen + akku_b / 2` | 35,00 mm | Akku: abgeleitet |
| `akku_entnahme_h` | `100 mm` | 100,00 mm | Akku: Höhe des freizuhaltenden Entnahmewegs nach oben (MECH-SKE-015) |
| `xt60_l` | `30 mm + 2 * huelle_zuschlag` | 34,00 mm | XT60: vorläufig, mit Zuschlag, Steckerpaar gesteckt, Vergleichsteil |
| `xt60_b` | `16 mm + 2 * huelle_zuschlag` | 20,00 mm | XT60: vorläufig, mit Zuschlag, Vergleichsteil |
| `xt60_h` | `8 mm + 2 * huelle_zuschlag` | 12,00 mm | XT60: vorläufig, mit Zuschlag, Vergleichsteil |
| `xt60_x` | `akku_x + akku_l / 2 + 0.5 mm + xt60_b / 2` | 79,50 mm | XT60: Lage vor dem Akku |
| `xt60_y` | `max(akku_y_innen; getriebe_b / 2 + 1 mm) + xt60_l / 2` | 36,60 mm | XT60: Lage vor dem Akku, mindestens 1 mm neben dem Vorderachsgetriebe (seit der Messung reicht das Getriebe bis X 80,4) |
| `teilung_x` | `0 mm` | 0,00 mm | Grundplatte: Trennstelle für den Druck (MECH-SKE-013) |
| `teilung_ueberlappung` | `30 mm` | 30,00 mm | Grundplatte: Überlappung des Stoßes, Annahme |
| `platte_x_hinten` | `-( achse_x + getriebe_hinter_achse )` | -157,00 mm | Grundplatte: abgeleitet, Hinterkante = Getriebe hinten |
| `platte_x_vorne` | `achse_x + getriebe_hinter_achse` | 157,00 mm | Grundplatte: abgeleitet, Vorderkante = Getriebe vorne |
| `platte_mitte_hinten` | `rk_x_hinten` | -105,10 mm | Grundplatte: abgeleitet, breiter Teil ab Rutschkupplung/Zahnradabdeckung |
| `platte_mitte_vorne` | `xt60_x + xt60_b / 2` | 89,50 mm | Grundplatte: abgeleitet, breiter Teil bis XT60 |
| `platte_links` | `akku_y_innen + akku_b` | 58,00 mm | Grundplatte: abgeleitet, Außenkante Akku |
| `platte_rechts` | `elektronik_y_aussen` | 74,00 mm | Grundplatte: abgeleitet, Außenkante Elektronik |
| `platte_schmal_rechts` | `-servo_y + servo_b / 2` | 27,95 mm | Grundplatte: abgeleitet, vorne rechts bis Servo |
| `platte_laenge` | `platte_x_vorne - platte_x_hinten` | 314,00 mm | Grundplatte: Ergebnis Gesamtlänge |
| `platte_breite` | `platte_links + platte_rechts` | 132,00 mm | Grundplatte: Ergebnis Gesamtbreite |
| `akku_masse` | `300 g` | 300,0 g | Masse: belegt, RC Team; nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `motor_masse` | `223 g` | 223,0 g | Masse: belegt, Lindinger [E2]; nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `regler_masse` | `90 g` | 90,0 g | Masse: belegt, größerer Wert Hobbywing 90 / Lindinger 86,6; nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `servo_masse` | `64 g` | 64,0 g | Masse: belegt, Lindinger; nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `empf_masse` | `12.7 g` | 12,7 g | Masse: belegt, Lindinger [E4]; nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `ubec_masse` | `34 g` | 34,0 g | Masse: belegt, RC Team [E8]; nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `antrieb_dz` | `antrieb_z - rad_z` | 15,10 mm | abgeleitet: Höhe Diff-Abtrieb über Radmitte in Konstruktionslage |
| `antriebswelle_h_y` | `diff_abtrieb_y + sqrt(antriebswelle_h_l ^ 2 - antrieb_dz ^ 2)` | 83,96 mm | abgeleitet: äußerer Kreuzstift hinten quer, Welle schräg mit Länge antriebswelle_h_l |
| `antriebswelle_v_y` | `diff_abtrieb_y + sqrt(antriebswelle_v_l ^ 2 - antrieb_dz ^ 2)` | 83,96 mm | abgeleitet: äußerer Kreuzstift vorne quer, Welle schräg mit Länge antriebswelle_v_l |
| `antriebswelle_h_winkel` | `asin(antrieb_dz / antriebswelle_h_l)` | 14,96° | abgeleitet: Neigung Antriebswelle hinten in Konstruktionslage (außen tiefer) |
| `antriebswelle_v_winkel` | `asin(antrieb_dz / antriebswelle_v_l)` | 14,96° | abgeleitet: Neigung Antriebswelle vorne in Konstruktionslage (außen tiefer) |
| `antriebswelle_h_winkel_aus` | `asin(( antrieb_dz + ausfederweg_h ) / antriebswelle_h_l)` | 29,45° | abgeleitet: Neigung Antriebswelle hinten ausgefedert (Rad um ausfederweg_h tiefer) |
| `antriebswelle_h_winkel_ein` | `asin(( antrieb_dz - einfederweg_h ) / antriebswelle_h_l)` | -12,07° | abgeleitet: Neigung Antriebswelle hinten eingefedert (negativ = außen höher) |
| `antriebswelle_v_winkel_aus` | `asin(( antrieb_dz + ausfederweg ) / antriebswelle_v_l)` | 27,23° | abgeleitet: Neigung Antriebswelle vorne ausgefedert |
| `antriebswelle_v_winkel_ein` | `asin(( antrieb_dz - einfederweg ) / antriebswelle_v_l)` | -8,09° | abgeleitet: Neigung Antriebswelle vorne eingefedert (negativ = außen höher) |
| `wellen_schritte` | `7` | 7 | Bewegungsraum Antriebswelle: Anzahl Stellungen über den Federweg |
| `lenkgelenk_versatz` | `antriebswelle_v_y - ( rad_y_v - lenkachse_versatz )` | -4,54 mm | abgeleitet: äußeres Gelenk vorne außerhalb der Lenkachse (ideal 0, Hinweis für die Lenkung) |
| `antriebswelle_v_gier` | `max(asin(abs(lenkgelenk_versatz) * sin(lenkwinkel_max) / antriebswelle_v_l); 2 deg)` | 2,22° | abgeleitet: Schwenk der Welle vorne um das innere Gelenk beim vollen Lenkeinschlag, mindestens 2 deg (sonst fallen die Musterstellungen fast zusammen und die Vereinigung scheitert; größer = sicher) |
| `radachse_h_l` | `43.7 mm` | 43,70 mm | Radachse N1: Gesamtlänge 43,7 mm (Becher Ø 17 x 18, Welle Ø 5, Gewinde M4 x 11), gemessen 2026-12-10 [M1] |
| `radachse_v_l` | `radachse_h_l` | 43,70 mm | Radachse vorne: gleiches Teil N1 ([A1] S. 9) |
| `radachse_h_spiel` | `antriebswelle_h_y - ( n1_rand_h_y + gelenk_becher )` | 0,00 mm | Prüfmaß: Kreuzstift außen hinten gegen gelenk_becher, 0 per Konstruktion (Knochen gleich tief) |
| `radachse_v_spiel` | `antriebswelle_v_y - ( n1_rand_v_y + gelenk_becher )` | -1,50 mm | Prüfmaß: Kreuzstift außen vorne gegen gelenk_becher; negativ = vorne steckt der Knochen weniger tief als hinten; Grenzen über knochen_block_v und knochen_raus_v |
| `ritzel_b_netto` | `8 mm` | 8,00 mm | Motorritzel: Breite vorläufig, Vergleichsteil |
| `hz_ebene` | `e2_lager_h_ab - e2_hz_mitte_ab` | 6,00 mm | Hauptzahnrad: Zahnmitte GB5 ab Hinterkante Bauraum (Vorderkante hinteres Lager), gemessen 2026-12-10 [M1] |
| `ritzel_x` | `rk_x_hinten + hz_ebene` | -99,10 mm | abgeleitet: Zahnebene, Mitte Ritzel = Mitte Hauptzahnrad |
| `motor_welle_l` | `15 mm` | 15,00 mm | Motor: Wellenlänge belegt, Lindinger [E2] (3,175 x 15 mm) |
| `motor_welle_reserve` | `ritzel_x - ritzel_b_netto / 2 - ( motor_flansch_x - motor_welle_l )` | 0,00 mm | Prüfmaß: Motorwelle ragt hinter das Ritzel hinaus, muss >= 0 sein; enthält motorhalter_dicke über motor_flansch_x; negativ = Ritzel erreicht die Zahnebene nicht (offener Punkt Mittelantrieb) |
| `abdeckung_x_hinten` | `rk_x_hinten` | -105,10 mm | Zahnradabdeckung: abgeleitet, Rückwand am Hinterachsgetriebe |
| `abdeckung_x_vorne` | `ritzel_x + max(hz_b; ritzel_b_netto) / 2 + abdeckung_abstand + abdeckung_wand` | -90,10 mm | Zahnradabdeckung: abgeleitet, Vorderwand 3 mm Abstand + 2 mm Wand vor dem breiteren der beiden Zahnräder (Hauptzahnrad GB5, Ritzel); der Motorhalter ist diese Wand (Nutzerentscheidung Mittelantrieb 2026-11-01) |
| `rad_masse` | `53 g` | 53,0 g | Masse Rad hinten komplett: gemessen 2026-12-10 [M1] (53 g); nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `wellen_gier_schritte` | `3` | 3 | Bewegungsraum Antriebswelle vorne: Anzahl Stellungen über den Lenkeinschlag |
| `spurbreite_v` | `217 mm` | 217,00 mm | Fahrzeug: Spur vorne, belegt [P2] (Tread 217 mm vorne); Bezug Radmitte zu Radmitte, weil 217 + 32 = 249 mm ≈ Fahrzeugbreite 250 mm [P2] |
| `rad_breite_v` | `31 mm` | 31,00 mm | Rad vorne: gemessen 2026-12-10 [M1], Breite mit Reifen 31 mm ([P2] nennt 32 mm) |
| `rad_y_v` | `spurbreite_v / 2` | 108,50 mm | abgeleitet: Radmitte quer vorne (Spur = Radmitte zu Radmitte) |
| `zahn_modul` | `0.6 mm` | 0,60 mm | Zahnräder: belegt, Tamiya Modul 0,6 (docs/zukaufteile-v1.md) |
| `gelenk_becher` | `( sqrt(antriebswelle_h_l ^ 2 - antrieb_dz ^ 2) - ( n1_rand_h_y - n2_rand_y ) ) / 2` | 6,56 mm | Gelenkbecher N1/N2: Kreuzstift unter dem Becherrand in Konstruktionslage hinten, abgeleitet (Knochen gleich tief in beiden Bechern); höchstens knochen_einsteck_max |
| `gelenk_becher_d` | `17 mm` | 17,00 mm | Gelenkbecher N1/N2: Ø 17 mm, gemessen 2026-12-10 [M1] |
| `getriebe_vor_achse` | `getriebe_eingang - e2_lager_h_ab` | 27,90 mm | Getriebe: abgeleitet aus Messung, Diff-Achse bis Vorderkante hinteres Lager BB2 von E2; im Getriebe liegen Kegelritzel GB2 und hinteres Lager, davor zwischen den Lagern GB3 und GB5 |
| `kardan_l` | `140 mm` | 140,00 mm | Kardanwelle E1: Länge 140 mm, gemessen 2026-12-10 [M1] |
| `kardan_d` | `8.8 mm` | 8,80 mm | Kardanwelle E1: Ø 8,8 mm (Mitte und Enden), gemessen 2026-12-10 [M1] |
| `kardan_becher_l` | `15.8 mm` | 15,80 mm | Becher der Kegelritzelwelle E2: Länge 15,8 mm, gemessen 2026-12-10 [M1] |
| `kardan_becher_d` | `11.5 mm` | 11,50 mm | Becher der Kegelritzelwelle E2: Ø 11,5 mm, gemessen 2026-12-10 [M1] |
| `kardan_hinten_x` | `-achse_x + getriebe_eingang` | -64,60 mm | abgeleitet: Becheröffnung E2 hinten (Eingang Hinterachsgetriebe) |
| `kardan_vorne_x` | `achse_x - getriebe_eingang` | 64,60 mm | abgeleitet: Becheröffnung E2 vorne (Eingang Vorderachsgetriebe) |
| `kardan_spiel` | `( kardan_vorne_x - kardan_hinten_x ) - ( kardan_l - 2 * kardan_einsteck )` | 0,00 mm | Prüfmaß (MECH-SKE-008): Abstand der Becheröffnungen minus sichtbare Länge von E1 (kardan_l - 2 * kardan_einsteck), Soll 0 (+-0,5 mm); beim TT-02B-Radstand per Messung 0, zeigt Änderungen von Radstand oder getriebe_eingang |
| `getriebe_v_l` | `getriebe_hinter_achse + getriebe_eingang - kardan_becher_l` | 76,60 mm | Getriebe vorne: abgeleitet, bis zum Becher der Kegelritzelwelle E2 (ohne Rutschkupplung) |
| `diff_becher_l` | `2 * n2_rand_y` | 68,00 mm | Getriebe: Länge quer über beide Diff-Becher N2 bis Becherrand, gemessen 2026-12-10 [M1] |
| `rk_x_hinten` | `-achse_x + getriebe_vor_achse` | -105,10 mm | Rutschkupplung: abgeleitet, Hinterkante Bauraum = Vorderkante Hinterachsgetriebe |
| `rk_l_bedarf` | `18 mm + 2 * huelle_zuschlag` | 22,00 mm | Rutschkupplung: Länge vorläufig, Vergleichswert 18 mm (Hauptzahnrad, Reibbeläge, Feder, Mutter), mit Zuschlag; Ausführung klärt Mittelantrieb |
| `rk_luft` | `rk_l - rk_l_bedarf` | -9,00 mm | Prüfmaß: Bauraum minus Rutschkupplung; negativ = eine eigene Rutschkupplung passt nicht (v1 ohne Rutschkupplung, Nutzerentscheidung 2026-11-01; später eigene Anforderung) |
| `e2_frei` | `e2_lager_h_ab - e2_lager_v_ab - e2_lager_b` | 18,70 mm | Ergebnis: freie Länge auf E2 zwischen den Lagern (beim TT-02B GB3 und GB5), abgeleitet aus Messung |
| `motor_flansch_x` | `abdeckung_x_vorne - abdeckung_wand + motorhalter_dicke` | -88,10 mm | Motor: abgeleitet, Motorflansch vor dem Motorhalter, der zugleich die Vorderwand der Zahnradabdeckung ist (Nutzerentscheidung Mittelantrieb 2026-11-01); Motor zeigt nach vorne (wie TT-02B, [A1] S. 6) |
| `daempfer_l_v` | `daempfer_aus_v + daempfer_auge_d` | 76,00 mm | Dämpfer vorne: ausgefedert über die Augen außen, abgeleitet aus Messung |
| `motorhalter_dicke` | `4 mm` | 4,00 mm | Motorhalter: Dicke vorläufig, Annahme eigener Alu-Halter zwischen Vorderwand der Zahnradabdeckung und Motorflansch; Bausatz D9 mit Motorplatte MA11 ca. 6 mm (1:1-Zeichnung [A1] S. 6 Schritt 8); Ausführung klärt Mittelantrieb |
| `e2_lager_b` | `4 mm` | 4,00 mm | Kegelritzelwelle E2: Breite Lager BB2 (1150 = 5 x 11 x 4 mm), gemessen 2026-12-10 [M1] |
| `e2_mitnehmer_l` | `11.6 mm` | 11,60 mm | Kegelritzelwelle E2: Länge Mitnehmer GB3 11,6 mm; GB5 steckt mit dem Zapfen in GB3 (ineinander, nicht hintereinander), gemessen 2026-12-10 [M1]; nur Information |
| `felge_breite` | `35 mm` | 35,00 mm | Felge hinten: gemessen 2026-12-10 [M1], Breite 35 mm (Ø 60, innen Ø 52) |
| `felge_breite_v` | `29 mm` | 29,00 mm | Felge vorne: gemessen 2026-12-10 [M1], Breite 29 mm (Ø 60, innen Ø 52) |
| `rad_masse_v` | `50 g` | 50,0 g | Masse Rad vorne komplett: gemessen 2026-12-10 [M1] (50 g); nicht ans Modell gebunden: wirkt über die Dichte des Materials masse-*, nach Änderung Massenabgleich (docs/skelett.md) ausführen |
| `federweg_h` | `41 mm` | 41,00 mm | Federweg hinten: Nutzerentscheidung 2026-12-10 (Variante 1): Dämpferhub hinten 27 mm (gemessen) x Hebel >= 1,5 -> 41 mm, Dämpfer begrenzt den Federweg wie beim Original; am Prototyp messen |
| `einfederweg_h` | `federweg_h * 2 / 3` | 27,33 mm | Rad hinten: Annahme 2/3 des Federwegs |
| `ausfederweg_h` | `federweg_h - einfederweg_h` | 13,67 mm | Rad hinten: Annahme 1/3 des Federwegs |
| `daempfer_auge_d` | `7 mm` | 7,00 mm | Dämpfer: Auge außen Ø 7 mm (Bohrung 4, Breite 4), gemessen 2026-12-10 [M1] |
| `daempfer_aus` | `95 mm` | 95,00 mm | Dämpfer hinten: Augenabstand ausgefedert 95 mm, gemessen 2026-12-10 [M1] |
| `daempfer_ein` | `68 mm` | 68,00 mm | Dämpfer hinten: Augenabstand eingefedert 68 mm (ohne Feder), gemessen 2026-12-10 [M1] |
| `daempfer_aus_v` | `69 mm` | 69,00 mm | Dämpfer vorne: Augenabstand ausgefedert 69 mm, gemessen 2026-12-10 [M1] |
| `daempfer_ein_v` | `51 mm` | 51,00 mm | Dämpfer vorne: Augenabstand eingefedert 51 mm (ohne Feder), gemessen 2026-12-10 [M1] |
| `daempfer_hub` | `daempfer_aus - daempfer_ein` | 27,00 mm | Dämpfer hinten: Hub abgeleitet |
| `daempfer_hub_v` | `daempfer_aus_v - daempfer_ein_v` | 18,00 mm | Dämpfer vorne: Hub abgeleitet |
| `hebel_h` | `federweg_h / daempfer_hub` | 1,519 | Prüfmaß: Hebelverhältnis Rad:Dämpfer hinten, wenn der Dämpfer den Federweg begrenzt; muss >= 1,5 sein (MECH-HAC-010) |
| `hebel_v` | `federweg / daempfer_hub_v` | 1,944 | Prüfmaß: Hebelverhältnis Rad:Dämpfer vorne, wenn der Dämpfer den Federweg begrenzt; muss >= 1,5 sein (MECH-VAC-013) |
| `daempfer_d_v` | `17 mm` | 17,00 mm | Dämpfer vorne: Körper Ø 17 mm (größter Durchmesser), gemessen 2026-12-10 [M1] |
| `kardan_einsteck` | `5.4 mm` | 5,40 mm | Kardanwelle E1: Einstecktiefe je Becher, abgeleitet aus der Original-Wanne (140 - 266 + 2 * 68,4) / 2; Längsspiel eingebaut 0,5 mm gemessen |
| `e2_l` | `53.55 mm` | 53,55 mm | Kegelritzelwelle E2: Gesamtlänge ab Becherrand 53,55 mm, gemessen 2026-12-10 [M1] |
| `e2_lager_v_ab` | `17.8 mm` | 17,80 mm | Kegelritzelwelle E2: Becherrand bis Vorderkante vorderes Lager BB2 (Becher 15,8 + Schulter 2), gemessen 2026-12-10 [M1] |
| `e2_lager_h_ab` | `40.5 mm` | 40,50 mm | Kegelritzelwelle E2: Becherrand bis Vorderkante hinteres Lager BB2 (Ende Nabe GB5), gemessen 2026-12-10 [M1] |
| `e2_hz_mitte_ab` | `34.5 mm` | 34,50 mm | Kegelritzelwelle E2: Becherrand bis Zahnmitte Hauptzahnrad GB5 (Zähne 31,5-37,5), gemessen 2026-12-10 [M1] |
| `hz_b` | `6 mm` | 6,00 mm | Hauptzahnrad GB5: Zahnbreite 6 mm, gemessen 2026-12-10 [M1] |
| `n2_rand_y` | `34 mm` | 34,00 mm | Diff-Becher N2: Becherrand quer, Diff mit beiden N2 Rand zu Rand 68 mm, gemessen 2026-12-10 [M1]; Diff mittig (E2 mittig gemessen) |
| `n2_l` | `17.4 mm` | 17,40 mm | Diff-Becher N2: Länge 17,4 mm (Ø 17, Innentiefe 12), gemessen 2026-12-10 [M1] |
| `knochen_einsteck_max` | `7.9 mm` | 7,90 mm | Knochen N3: Kreuzstift höchstens 7,9 mm unter dem Becherrand, gemessen 2026-12-11 (Knochen auf Block: Becherrand N2 bis Becherrand N1 42,7 mm, Kreuzstiftabstand 58,5 mm, (58,5 - 42,7) / 2) |
| `knochen_schiebeweg_n2` | `4 mm` | 4,00 mm | Knochen N3: Schiebeweg im Diff-Becher N2 4 mm, gemessen 2026-12-10 [M1] |
| `knochen_schiebeweg_n1` | `6.5 mm` | 6,50 mm | Knochen N3: Schiebeweg in der Radachse N1 6,5 mm, gemessen 2026-12-10 [M1] |
| `radachse_gewinde_innen` | `2.9 mm` | 2,90 mm | Radachse N1: Gewindeende liegt 2,9 mm innerhalb der Felgenaußenkante, abgeleitet aus Messung (B4 12 x 5,9 ohne Bund, Felgentiefe innen bis Sechskant hinten 24 / vorne 18) |
| `radachse_h_ende_y` | `rad_y + felge_breite / 2 - radachse_gewinde_innen + radachse_lage_schaetzung` | 121,10 mm | abgeleitet: Gewindeende Radachse N1 hinten quer (gemessene Lage plus radachse_lage_schaetzung) |
| `radachse_v_ende_y` | `rad_y_v + felge_breite_v / 2 - radachse_gewinde_innen + radachse_lage_schaetzung` | 122,60 mm | abgeleitet: Gewindeende Radachse N1 vorne quer (gemessene Lage plus radachse_lage_schaetzung) |
| `n1_rand_h_y` | `radachse_h_ende_y - radachse_h_l` | 77,40 mm | abgeleitet: Becherrand Radachse N1 hinten quer |
| `n1_rand_v_y` | `radachse_v_ende_y - radachse_v_l` | 78,90 mm | abgeleitet: Becherrand Radachse N1 vorne quer |
| `knochen_einsteck_min` | `2 * knochen_einsteck_max - knochen_schiebeweg_n2 - knochen_schiebeweg_n1` | 5,30 mm | Knochen N3: kleinste Summe der Einstecktiefen beider Kreuzstifte, abgeleitet aus Messung (Block 15,8 mm minus Schiebewege 4 + 6,5 mm) |
| `knochen_tiefe_h_max` | `sqrt(antriebswelle_h_l ^ 2 - max(antrieb_dz - einfederweg_h; 0 mm) ^ 2) - ( n1_rand_h_y - n2_rand_y )` | 15,10 mm | Prüfgröße: größte Summe der Einstecktiefen hinten über den Federweg (Rad senkrecht, Näherung) |
| `knochen_tiefe_h_min` | `sqrt(antriebswelle_h_l ^ 2 - ( antrieb_dz + ausfederweg_h ) ^ 2) - ( n1_rand_h_y - n2_rand_y )` | 7,54 mm | Prüfgröße: kleinste Summe der Einstecktiefen hinten (ausgefedert) |
| `knochen_tiefe_v_max` | `sqrt(antriebswelle_v_l ^ 2 - max(antrieb_dz - einfederweg; 0 mm) ^ 2) - ( n1_rand_v_y - n2_rand_y )` | 13,60 mm | Prüfgröße: größte Summe der Einstecktiefen vorne über den Federweg (Rad senkrecht, Näherung) |
| `knochen_tiefe_v_min` | `sqrt(antriebswelle_v_l ^ 2 - ( antrieb_dz + ausfederweg ) ^ 2) - ( n1_rand_v_y - n2_rand_y )` | 7,12 mm | Prüfgröße: kleinste Summe der Einstecktiefen vorne (ausgefedert) |
| `knochen_block_h` | `2 * knochen_einsteck_max - knochen_tiefe_h_max` | 0,70 mm | Prüfmaß: Reserve bis der Knochen hinten auf Block geht, muss >= 0 sein |
| `knochen_raus_h` | `knochen_tiefe_h_min - knochen_einsteck_min` | 2,24 mm | Prüfmaß: Reserve bis der Knochen hinten ganz draußen ist, muss >= 0 sein |
| `knochen_block_v` | `2 * knochen_einsteck_max - knochen_tiefe_v_max` | 2,20 mm | Prüfmaß: Reserve bis der Knochen vorne auf Block geht, muss >= 0 sein |
| `knochen_raus_v` | `knochen_tiefe_v_min - knochen_einsteck_min` | 1,82 mm | Prüfmaß: Reserve bis der Knochen vorne ganz draußen ist, muss >= 0 sein |
| `knochen_block_statisch_h` | `2 * knochen_einsteck_max - 2 * gelenk_becher` | 2,68 mm | Prüfmaß: Reserve bis Block hinten in Konstruktionslage |
| `radachse_lage_schaetzung` | `2.5 mm` | 2,50 mm | Radachse N1: geschätzt 2026-12-11, Radachse sitzt 2,5 mm weiter außen als die Messkette ergibt (Original nicht zusammengebaut; sonst ginge der Knochen über den Federweg auf Block). Vorne und hinten. Beim Zusammenbau prüfen |

## Hüllkörper (MECH-SKE-006, MECH-SKE-007)

**Belegt:** Maße mit Quelle (Tamiya-Specifications, Stückliste), ohne Zuschlag. **Vorläufig:** aus der Bauanleitung [A1] (1:1-Zeichnungen oder Verhältnis in einer Zeichnung), einem Vergleichswert [K1] oder einem Vergleichsteil, mit `huelle_zuschlag` = 2 mm je Seite; bei widersprüchlichen Quellen gilt das größere Maß. Ein Hüllkörper ist vorläufig, sobald eines seiner Maße vorläufig ist. In Fusion sind belegte und gemessene Hüllkörper blau, vorläufige rot, Bauräume gelb bzw. orange, Bewegungsräume grün. **Gemessen [M1]** heißt: Maß vom Nutzer am Bausatz gemessen (2026-12-10), ohne Zuschlag. Maße als Länge (X) × Breite (Y) × Höhe (Z) bzw. Durchmesser × Länge; Lage als Bereich im Fahrzeugkoordinatensystem (Messung der Hüllquader in Fusion).

| Komponente | Teil (Stückliste Pos.) | Maße im Modell | Lage X / Y / Z (mm) | Status | Quelle |
|---|---|---|---|---|---|
| `elektronik-akku` | Akku Voltz 2S 5000 (36) | 138 × 46 × 25 | −69…69 / 12…58 / 29…54 | belegt | RC Team, Stückliste |
| `elektronik-regler` | Regler WP10BL60 G2 mit Lüfter (31) | 52,5 × 42 × 38,3 (48,5 × 38 × 34,3 + Zuschlag) | −34,1…18,4 / −74…−32 / 29…67,3 | vorläufig | Lindinger / Hobbywing, je Achse das größere Maß |
| `elektronik-ubec` | UBEC 10A V2 (35) | 49 × 36,3 × 20,2 (45 × 32,3 × 16,2 + Zuschlag) | 20,4…69,4 / −74…−37,7 / 29…49,2 | vorläufig | RC Team [E8], htmodel [E9], je Achse das größere Maß |
| `elektronik-empfaenger` | Empfänger HR7E (33) | 46 × 26 × 15 | −87,1…−41,1 / −74…−48 / 29…44 | belegt | Lindinger [E4] |
| `elektronik-xt60` | XT60-Steckerpaar gesteckt (37) | 20 × 34 × 12 (16 × 30 × 8 + Zuschlag) | 69,5…89,5 / 19,6…53,6 / 29…41 | vorläufig | Vergleichsteil (Stückliste: „am Teil messen“); 1 mm neben dem Vorderachsgetriebe (`xt60_y`) |
| `lenkung-servo` | Servo Savöx SC-1258TG+ (34), stehend | 40,3 × 20,2 × 37,2 | 38,6…78,9 / −27,9…−7,8 / 29…66,2 | belegt | Lindinger |
| `mittelantrieb-motor` | Motor 3652SL G2 (32) | Ø 36 × 52, Achse längs, Flansch hinten am Motorhalter (= Vorderwand der Zahnradabdeckung) | −88,1…−36,1 / Achse Y −28,5 (25Z) bzw. −25,8 (16Z) / Achse Z 56,6 | belegt | Lindinger [E2] |
| `mittelantrieb-motorritzel` | Motorritzel 16Z bis 25Z Modul 0,6 (5, 13) | Ø 16,2 × 12 (25Z) bzw. Ø 10,8 × 12 (16Z) | −105,1…−93,1 (Mitte `ritzel_x` = Zahnebene −99,1) / Motorachse | vorläufig | Kopfkreis (z + 2) · 0,6 berechnet; Breite Vergleichsteil 8 mm + Zuschlag |
| `mittelantrieb-rutschkupplung` | Hauptzahnrad GB5 70Z mit Mitnehmer GB3 (4) bzw. später Rutschkupplung (48) | Ø 47,2 × 13 | −105,1…−92,1 / Y ±23,6 / Z 33…80,2 | Bauraum | Kopfkreis 70Z: (70 + 2) · 0,6 = 43,2 mm + Zuschlag; Länge von der Vorderkante des hinteren Lagers bis zur Vorderwand der Abdeckung (siehe [Hauptzahnrad](#hauptzahnrad-und-rutschkupplung-auf-der-kegelritzelwelle)) |
| `mittelantrieb-kardanwelle` | Kardanwelle E1 (3) mit den Bechern der Kegelritzelwellen E2 | Welle Ø 8,8 zwischen den Becheröffnungen (129,2), Becher Ø 11,5 × 15,8 an beiden Enden | −80,4…80,4 / ±5,8 / Z 50,9…62,4 | gemessen [M1] | E1 140 × Ø 8,8 mm, Becher E2 Ø 11,5 × 15,8 mm, Becheröffnung 68,4 mm vor der Diff-Achse |
| `mittelantrieb-zahnradabdeckung` | Zahnradabdeckung, Eigenbau (50) | Zylinder r 26,6 um das Hauptzahnrad und r 13,1 um das Ritzel (25Z), Länge 15 | −105,1…−90,1 / −41,6…26,6 / 30…83,2 | Bauraum | MECH-SKE-014: 3 mm Abstand + 2 mm Wand zum Kopfkreis und vor dem Ritzel |
| `antrieb-getriebe-hinten` | Hinterachsdiff mit Tellerrad GB4, Kegelritzel GB2, hinterem Lager von E2 (2) im eigenen Gehäuse (43); Diff-Becher N2 | Kasten 51,9 × 37,2 × 51,6, dazu Zylinder Ø 17 × 68 quer (Diff-Becher) | −157…−105,1 / ±18,6 (Becher ±34) / 29…80,6 | vorläufig (Gehäusewand) | Diff, Tellerrad, Becher und Lage von E2 gemessen [M1]; Wand und Zuschlag des eigenen Gehäuses vorläufig |
| `antrieb-getriebe-vorne` | Vorderachsdiff, 4WD (12), mit Kegelritzelwelle E2 bis zum Becher | Kasten 76,6 × 37,2 × 51,6, Diff-Becher wie hinten | 80,4…157 / ±18,6 (Becher ±34) / 29…80,6 | vorläufig (Gehäusewand) | wie hinten |
| `antrieb-antriebswelle-hl`, `-hr` | Antriebswellen N3 (6) | Ø 9 × 58,5, schräg 14,96° (Kreuzstift innen Y ±27,44 / Z 56,6, außen Y ±83,96 / Z 41,5) | X −137,5…−128,5 / ±26,3…±85,1 / 37,1…61,0 | gemessen [M1] | Kreuzstiftabstand 58,5 mm, Ø 9 mm |
| `antrieb-antriebswelle-vl`, `-vr` | Antriebswellen N3 vorne, 4WD (12) | wie hinten | X 128,5…137,5 | gemessen [M1] | wie hinten, gleiches Teil |
| `antrieb-radachse-hl`, `-hr` | Radachsen N1 hinten (7) mit Sechskant B4 | Ø 17 × 43,7 | Y ±77,4…±121,1 / Z Achse 41,5 | gemessen [M1], Lage geschätzt | Länge 43,7 mm, Becher Ø 17 mm; Gewindeende nach Messung 2,9 mm innerhalb der Felgenaußenkante, um `radachse_lage_schaetzung` 2,5 mm nach außen geschätzt |
| `antrieb-radachse-vl`, `-vr` | Radachsen N1 vorne (8) | wie hinten | Y ±78,9…±122,6 | gemessen [M1], Lage geschätzt | gleiches Teil N1 |
| `antrieb-wellenraum-hl`, `-hr` | Bewegungsraum Antriebswelle und Radachse hinten | Welle −12,07…29,46° um das innere Gelenk, Radachse über den Federweg hinten (41 mm) | X −141,5…−124,5 / ±25,2…±121,1 / 19,3…77,3 | abgeleitet | Parameter Welle, Radachse, `federweg_h` |
| `antrieb-wellenraum-vl`, `-vr` | Bewegungsraum vorne | Welle −8,09…27,23°, dazu ±2,22° um das innere Gelenk und Radachse ±30° um die Lenkachse | X 108,6…157,4 / ±25,4…±123,6 / 21,3…73,3 | abgeleitet | Parameter Welle, Radachse, `federweg`, Lenkung |
| `fahrwerk-daempfer-hl`, `-hr` | CVA-Dämpfer hinten (9) | Ø 18 × 102, senkrecht, ausgefedert | X −118…−100 / ±46…±64 / 35…137 | gemessen [M1] (Lage vorläufig) | Augenabstand 95 mm ausgefedert, 68 mm eingefedert (Hub 27), Auge Ø 7, Körper Ø 18 |
| `fahrwerk-daempfer-vl`, `-vr` | CVA-Dämpfer vorne (9) | Ø 17 × 76, senkrecht, ausgefedert | X 100,5…117,5 / ±46,5…±63,5 / 35…111 | gemessen [M1] (Lage vorläufig) | Augenabstand 69 mm ausgefedert, 51 mm eingefedert (Hub 18), Auge Ø 7, Körper Ø 17 |
| `fahrwerk-rad-hl`, `-hr` | Räder hinten (10) | Ø 83 × 39 | Radmitte X −133 / Y ±104 / Z 41,5 | gemessen [M1] | Tamiya [P2] nennt 82 × 41 mm; Felge 60 × 35, 53 g |
| `fahrwerk-rad-vl`, `-vr` | Räder vorne (10) | Ø 83 × 31 | Radmitte X 133 / Y ±108,5 / Z 41,5 | gemessen [M1] | Tamiya [P2] nennt 82 × 32 mm; Felge 60 × 29, 50 g |
| `fahrwerk-radraum-*` | Bewegungsraum der Räder | Höhe hinten 124 (83 + 41), vorne 118 (83 + 35) mit Lenkeinschlag ±30° | hinten Z −13,67…110,33; vorne Z −11,67…106,33, X 79,3…186,7 / Y ±71,6…±140,0 | abgeleitet | Parameter Rad, Federweg, Lenkung |
| `elektronik-akku-entnahmeweg` | freizuhaltender Weg nach oben | 138 × 46 × 100 | über dem Akku, Z 54…154 | Bauraum | MECH-SKE-015 |
| `chassis-grundplatte` | Grundplatte (41), zwei Körper | siehe [Grundplatte](#grundplatte-mech-ske-012-mech-ske-013) | Z 25…29 | Bauraum | abgeleitet |

**Positionen der Stückliste ohne eigenen Hüllkörper (begründet):**

| Pos. | Teil | Begründung |
|---|---|---|
| 1 | Bausatz Neo Scorcher 58568 | Sammelposition; die verbauten Bausatzteile haben eigene Positionen (2–12) |
| 11 | Kugelköpfe, Kugelpfannen, Lenkspurstange, Sturzstangen | Normteile bzw. Länge erst nach der Konstruktion von Lenkung und Querlenkern |
| 14, 15 | Kugellager | Normteile, sitzen in Getrieben, Radträgern und Lenkung (in deren Hüllkörpern enthalten) |
| 16–30 | Schrauben, Muttern, Scheiben, Gewindeeinsätze | Normteile laut Anforderung ohne Hüllkörper |
| 38, 39 | Servo-Verlängerung, Kabelbinder | Kabel, ohne festen Bauraum |
| 40 | LiPo-Schutztasche | nicht im Fahrzeug |
| 42 | Oberdeck | Eigenbau, noch nicht konstruiert; muss den Entnahmeweg des Akkus freilassen |
| 43 | Getriebegehäuse hinten | im Hüllkörper `antrieb-getriebe-hinten` enthalten |
| 44, 45, 46 | Radträger, Querlenker, Dämpferbrücken | Eigenbau, noch nicht konstruiert; laut Anforderung keine Hüllkörper |
| 47 | Mittelschott | **entfällt im TT-02B-Layout**: Die Kardanwelle ist nur an den Getrieben gelagert (MECH-SKE-008). Die Stückliste wird mit der Anforderung „Mittelantrieb“ angepasst. |
| 49 | Motorhalter | Eigenbau (PR „Mittelantrieb“); kein eigener Hüllkörper. Er ist die Vorderwand der Zahnradabdeckung (Nutzerentscheidung 2026-11-01); Bauraum über `motorhalter_dicke` = 4 mm zwischen der Innenseite der Vorderwand (X −92,1) und dem Motorflansch (X −88,1). |
| 51, 52, 53 | Achsschenkel, Lenkhebelsystem, Elektronikhalter | Eigenbau, noch nicht konstruiert |

## Layout (MECH-SKE-008)

Wie beim TT-02B laut Bauanleitung [A1] S. 4–6 (Nutzerentscheidung 2026-10-28):
- **Kardanwelle E1** in der Fahrzeugmitte zwischen den Bechern der beiden Kegelritzelwellen E2, nur an den Getrieben gelagert, **kein Lagerbock in der Mitte**.
- **Hauptzahnrad 70Z** (GB5 mit Mitnehmer GB3) auf der **hinteren Kegelritzelwelle E2** zwischen deren Lagern, direkt vor dem Hinterachsgetriebe, wie beim TT-02B ([A1] S. 4 Schritt 2, gemessen [M1] § 1). v1 fährt ohne Rutschkupplung (Nutzerentscheidung 2026-11-01).
- **Motor hinten rechts**, Achse längs, Flansch am Motorhalter, der die Vorderwand der Zahnradabdeckung ist; der Motor zeigt nach vorne und liegt neben Becher und Kardanwelle (wie [A1] S. 6 Schritt 9).
- **Akku längs links** (Y 12…58 mm), mittig zwischen den Achsen, XT60 davor.
- **Elektronik rechts:** Empfänger neben dem Motor, Regler vor dem Motor, UBEC vor dem Regler neben dem Servo.
- **Servo vorne**, stehend, rechts neben der Kardanwelle, hinter dem Vorderachsgetriebe.

### Kardanwelle (Prüfmaß `kardan_spiel`)

| Maß | Wert | Quelle |
|---|---|---|
| Diff-Achse bis Becheröffnung E2 (`getriebe_eingang`) | 68,4 mm | gemessen in der Original-Wanne [M1] § 3 |
| Becheröffnung E2 hinten / vorne (`kardan_hinten_x`, `kardan_vorne_x`) | X = −64,6 / +64,6 mm | abgeleitet |
| Abstand der Becheröffnungen | 129,2 mm | abgeleitet |
| Kardanwelle E1 (`kardan_l`) | 140,0 mm | gemessen [M1] § 4 |
| Einstecktiefe je Becher (`kardan_einsteck`) | 5,4 mm | abgeleitet: (140 − 129,2) / 2 |
| **`kardan_spiel`** | **0,00 mm** (Soll 0 ± 0,5) | |

Die Einstecktiefe folgt aus derselben Messung. `kardan_spiel` ist also bei 266 mm Radstand per Konstruktion 0 und zeigt nur Änderungen von Radstand oder `getriebe_eingang` an (Parametertest: +14 mm bei 280 mm). Unabhängig bestätigt ist der Sitz über das gemessene **Längsspiel von 0,5 mm** in der Original-Wanne: E1 passt zwischen die beiden E2, ohne herauszufallen oder zu klemmen.

**Vorher (vorläufig):** E1 168 mm [K1] und `getriebe_eingang` 49 mm. Die Becheröffnung liegt in Wirklichkeit 19,4 mm weiter vorne, E2 ist 53,55 statt ca. 41 mm lang.

### Hauptzahnrad und Rutschkupplung auf der Kegelritzelwelle

Auf E2 sitzt von vorne nach hinten: Becher, Schulter, Lager BB2, Mitnehmer GB3, Hauptzahnrad GB5 (steckt mit dem Zapfen in GB3, Stift MA10), Lager BB2, Kegelritzel GB2 ([A1] S. 4 Schritt 2, Lagen gemessen [M1] § 1). Im Modell, ab der Becheröffnung (X −64,6):

| Abschnitt auf E2 | ab Becherrand | X (mm) | Parameter |
|---|---|---|---|
| Becher | 0…15,8 | −64,6…−80,4 | `kardan_becher_l` |
| Schulter | 15,8…17,8 | −80,4…−82,4 | |
| Lager vorne | 17,8…21,8 | −82,4…−86,4 | `e2_lager_v_ab`, `e2_lager_b` |
| GB3 und GB5, Zahnmitte bei 34,5 | 21,8…40,5 | −86,4…−105,1 | `e2_frei` = 18,7 mm, `hz_ebene` = 6,0 mm |
| Lager hinten | 40,5…44,5 | −105,1…−109,1 | `e2_lager_h_ab` |
| Kegelritzel GB2 | 44,5…53,7 | −109,1…−118,3 | (im Getriebe-Hüllkörper) |

Das Hinterachsgetriebe reicht damit bis zur Vorderkante des hinteren Lagers (`getriebe_vor_achse` = 68,4 − 40,5 = **27,9 mm**, X −105,1). Die Zahnebene liegt bei **X −99,1 mm** (`ritzel_x`).

Der Bauraum `mittelantrieb-rutschkupplung` (Ø 47,2 mm, 13 mm lang) reicht von der Vorderkante des hinteren Lagers bis zur Innenseite der Vorderwand der Zahnradabdeckung (`rk_l`). Davor liegt der Motor neben E2; dort ist auf E2 nur noch der Mitnehmer GB3 (Ø 12) mit dem vorderen Lager. Für v1 reicht das: GB5 (Zahnbreite 6 mm) sitzt wie beim Original. **Eine eigene Rutschkupplung passt nicht:** `rk_luft` = 13 − 22 = **−9 mm** (Vergleichswert 18 mm + Zuschlag). Auch über die ganze freie Länge zwischen den Lagern (`e2_frei` = 18,7 mm) wären es −3,3 mm, und der Mittelantrieb schätzt ca. 30 mm. v1 fährt ohne Rutschkupplung (Nutzerentscheidung 2026-11-01); die spätere Anforderung muss dafür E2 verlängern oder den Motor versetzen.

**Vorher (vorläufig):** Hauptzahnrad vor dem Getriebe, nur 10 mm frei (`e2_frei`), Rutschkupplung um den Becher (`rk_luft` −9 mm, `rk_serie_luft` −24 mm). Der Fehlbetrag kam aus den vorläufigen Maßen: Die Lager von E2 liegen in Wirklichkeit 22,7 mm auseinander (Mitte zu Mitte) statt 9 mm. `rk_serie_luft` ist entfernt.

### Zahnebene, Ritzel und Motor

Der Motorhalter ist zugleich die Vorderwand der Zahnradabdeckung (Nutzerentscheidung „Mittelantrieb“ 2026-11-01). Die Vorderwand liegt 3 mm (`abdeckung_abstand`) vor dem breiteren der beiden Zahnräder; das ist das Ritzel (8 mm, GB5 nur 6 mm): Innenseite X −92,1, Außenseite X −90,1 (`abdeckung_x_vorne`). Der Bauraum für den Motorhalter ist `motorhalter_dicke` = 4 mm ab der Innenseite, der Motorflansch liegt bei **X −88,1** (`motor_flansch_x`).

| Kette ab Motorflansch nach hinten | Länge |
|---|---|
| Motorhalter (= Vorderwand, `motorhalter_dicke`) | 4 mm |
| Abstand zum Ritzel (`abdeckung_abstand`, MECH-SKE-014) | 3 mm |
| Ritzelbreite (`ritzel_b_netto`) | 8 mm |
| **Bedarf** | **15 mm** |
| Motorwelle (`motor_welle_l`, belegt) | 15 mm |
| **`motor_welle_reserve`** | **0,0 mm** |

**Die Motorwelle reicht genau bis zum hinteren Ende des Ritzels.** Vorher waren es −3,0 mm. Ein dünnerer Motorhalter, ein schmaleres Ritzel oder eine Ritzelnabe nach vorne geben Reserve. Die Ausführung (Motorachse 15° geschwenkt) steht in `docs/mittelantrieb.md` und wird dort an die neue Zahnebene angepasst.

Der Motor (r 18 mm) liegt jetzt neben dem Becher von E2 und der Kardanwelle, wie beim TT-02B. Hinten endet er an der Abdeckung, nach innen bleibt Luft zum Becher (Ø 11,5).

**Bauraum für Ritzel 16Z bis 25Z** (Parameter `ritzel_zaehne`):

| Ritzel | Achsabstand | Kopfkreis Ritzel | Motor ↔ Kardanwelle/Becher | Interferenz |
|---|---|---|---|---|
| **25Z** (Startwert) | 28,50 mm | 16,2 mm | 4,75 mm | 47 Überschneidungen, alle gewollt, Zeitleiste ohne Fehler; `motor_welle_reserve` 0,0 mm |
| **16Z** | 25,80 mm | 10,8 mm | **2,05 mm** | 47 Überschneidungen, dieselben Paare, Zeitleiste ohne Fehler |

Der Motorhalter muss das Zahnspiel über einen Bogen um die Kegelritzelwelle einstellen (wie die Lochreihe A–D des TT-02B-Halters D9, [A1] S. 19); der Achsabstand bleibt dabei gleich.

## Höhe der Antriebsachse

Die Höhe der Kegelritzelwellen, der Kardanwelle und der Diff-Achsen ist `antrieb_z` = 56,6 mm. Sie folgt aus der Zahnradabdeckung: Unter dem Hauptzahnrad (Kopfkreis 43,2 mm) müssen 3 mm Abstand und 2 mm Wand auf die Grundplatte passen. Beim TT-02B liegt die Diff-Achse etwa auf Radmittenhöhe und das Hauptzahnrad taucht in die Wanne ([A1] S. 5–6). Das ginge hier nur mit einer Aussparung in der Grundplatte: Das Hauptzahnrad würde bis Z ≈ 14 mm hinunterreichen, unter die Bodenfreiheit von 25 mm (MECH-SKE-011).

**Nutzerentscheidung 2026-10-28 (nach Review 1): Die Antriebsachse bleibt hoch** (`antrieb_z` = 56,6 mm), die Grundplatte bekommt keine Aussparung unter dem Hauptzahnrad. Bodenfreiheit und flache Grundplatte haben Vorrang.

Mit den gemessenen Rädern (Ø 83) liegt die Radmitte bei 41,5 mm, die Antriebswellen laufen um `antrieb_dz` = 15,1 mm schräg:

| Welle N3 (58,5 mm) | ausgefedert | statisch | eingefedert |
|---|---|---|---|
| hinten (Federweg 41 mm) | **29,5°** | 15,0° | −12,1° |
| vorne (Federweg 35 mm) | 27,2° | 15,0° | −8,1° |

Der Nutzer hat am Bausatz **27° geprüft: geht** (klemmt nicht, springt nicht heraus, [M1] § 5). Hinten werden durch den größeren Federweg (Nutzerentscheidung 2026-12-10) ausgefedert 29,5° erreicht. **Bei Gelegenheit 30° von Hand prüfen** (Messpunkt 2). Der Winkel gilt für ein senkrecht geführtes Rad; die echte Kinematik der Hinterachse kann ihn etwas ändern.

### Knochen N3 über den Federweg

Der Knochen schiebt sich in den Bechern. **Gemessen auf Block** (2026-12-11): Becherrand N2 bis Becherrand N1 42,7 mm, Knochen gerade und ganz eingeschoben. Mit dem Kreuzstiftabstand 58,5 mm kann der Kreuzstift also (58,5 − 42,7) / 2 = **7,9 mm** unter den Becherrand (`knochen_einsteck_max`; vorher aus Innentiefe 12 − Stift 4,25 abgeleitet 7,75 mm). Ganz draußen sind es im Diff-Becher 4 und in der Radachse 6,5 mm weniger ([M1] § 5). Die **Summe der Einstecktiefen** beider Kreuzstifte muss also zwischen **5,3 mm** (`knochen_einsteck_min`) und **15,8 mm** (Block) liegen.

**Lage der Becherränder:** Diff-Becher N2 bei Y ±34 (Rand zu Rand 68, gemessen). Die Radachse N1 folgt aus Spur, Felgenbreite und Lage im Rad. Nach dieser Messkette läge ihr Becherrand hinten bei Y ±74,9; in Konstruktionslage blieben nur 0,18 mm bis Block, über den Federweg ginge der Knochen um bis zu 1,8 mm (hinten) bzw. 0,3 mm (vorne) auf Block. Beim Original geht er nicht auf Block, die Kette hat also einen Fehler; am unsichersten ist die Lage des Rads auf der Radachse (Felgentiefe bis zur Sechskant-Aufnahme). Das Original ist nicht zusammengebaut und kann nicht direkt gemessen werden.

**Schätzung (Nutzerentscheidung 2026-12-11):** Die Radachse sitzt vorne und hinten **2,5 mm weiter außen** (`radachse_lage_schaetzung`), Becherrand hinten bei Y ±77,4, vorne ±78,9. Die Spur bleibt 208 / 217 mm. Begründung: Eine Verschiebung um Δ macht jede Summe der Einstecktiefen um Δ kleiner. Δ ≥ 2,3 mm hält hinten 0,5 mm bis Block, Δ ≤ 4,7 mm hält den Knochen hinten sicher in den Bechern. 2,5 mm liegt am unteren Ende, also am nächsten an der Messung, mit Luft bis Block. Das Gewindeende der Radachse liegt damit 0,4 mm innerhalb der Felgenaußenkante. **Beim ersten Zusammenbau prüfen** (Messpunkt 1).

Die Kreuzstifte liegen auf den Becherachsen, der Knochen ist gerade. In Konstruktionslage stecken beide Stifte hinten gleich tief: `gelenk_becher` = **6,56 mm**, `diff_abtrieb_y` = 27,44 mm.

| Prüfmaß | hinten | vorne | Soll |
|---|---|---|---|
| Summe Einstecktiefen statisch | 13,12 mm | 11,62 mm | 5,3…15,8 |
| größte Summe über den Federweg (Welle waagerecht) | 15,10 mm | 13,60 mm | ≤ 15,8 |
| kleinste Summe (ausgefedert) | 7,54 mm | 7,12 mm | ≥ 5,3 |
| **Reserve bis Block** (`knochen_block_*`) | **0,70 mm** | 2,20 mm | ≥ 0 |
| Reserve bis ganz draußen (`knochen_raus_*`) | 2,24 mm | 1,82 mm | ≥ 0 |
| Reserve bis Block statisch hinten (`knochen_block_statisch_h`) | 2,68 mm | – | ≥ 0 |

Alle Prüfmaße sind positiv. Die Werte gelten für ein senkrecht geführtes Rad; die Hinterachse prüft den Gelenkabstand mit ihrer echten Kinematik (Querlenker) gegen `knochen_*`.

## Interferenzprüfung (MECH-SKE-010)

Fusion `analyzeInterference` über alle 39 Hüllkörper-Komponenten (+ Root), ohne bloß berührende Flächen, Version 19. Ergebnis mit 25Z und mit 16Z: **47 Überschneidungen, alle gewollt, 0 ungewollt.** Geprüft sind die statischen Hüllkörper und die Bewegungsräume der Räder, der Antriebswellen und der Radachsen über Federweg und Lenkeinschlag. Im 4WD-Bauraum (Vorderachsgetriebe, Antriebswellen vorne, vorderer Becher der Kardanwelle) gibt es außer den gewollten Fällen keine Überschneidung. Damit ist auch MECH-FZG-002 nachgewiesen.

Beim ersten Lauf nach der Umstellung überschnitt sich der XT60 mit dem Vorderachsgetriebe (721 mm³): Das Getriebe reicht mit dem gemessenen `getriebe_eingang` bis X 80,4. Der XT60 liegt jetzt mindestens 1 mm neben dem Getriebe (`xt60_y`).

| Überschneidung | Anzahl | Volumen je Fall | Begründung (gewollt) |
|---|---|---|---|
| Rad ↔ eigener Bewegungsraum | 4 | 167 729–211 014 mm³ | Das Rad liegt im eigenen Bewegungsraum. |
| Rad ↔ Wellenraum, Radraum ↔ Wellenraum | 8 | 33 818–56 513 mm³ | Der Bewegungsraum von Welle und Radachse liegt teilweise im Rad. |
| Radachse ↔ Rad, ↔ Radraum, ↔ Wellenraum | 12 | 6 719–9 919 mm³ | Radachse N1 sitzt in der Radnabe; der Wellenraum enthält die Radachse. |
| Antriebswelle ↔ Radachse | 4 | 333–432 mm³ | Gelenk: Knochen im Becher von N1. |
| Antriebswelle ↔ Rad hinten, ↔ Radraum hinten | 4 | 3,6 mm³ | Das Kugelende des Knochens steckt im Becher von N1, und der liegt im Rad (Version 19: Gelenk 1,25 mm weiter außen). Vorne ist das Rad schmaler, dort keine Überschneidung. |
| Antriebswelle ↔ eigener Wellenraum | 4 | 3 707–3 722 mm³ | Die Welle liegt in ihrem Bewegungsraum. |
| Antriebswelle ↔ Achsgetriebe, Wellenraum ↔ Achsgetriebe | 8 | 432–651 mm³ | Knochen im Diff-Becher N2. |
| Rutschkupplung ↔ Zahnradabdeckung | 1 | 22 747 mm³ | Die Abdeckung umschließt Hauptzahnrad und Mitnehmer. |
| Motorritzel ↔ Zahnradabdeckung | 1 | 2 473 mm³ | Die Abdeckung umschließt das Ritzel. |
| Motorritzel ↔ Rutschkupplung | 1 | 306 mm³ | Zahneingriff; die Überschneidung kommt aus dem Zuschlag der Hüllkörper. |

Weggefallen gegenüber Version 10 (in Version 19 hinten wieder da, siehe oben): Antriebswelle ↔ Rad (das Gelenk lag in Version 18 weiter innen), Kardanwelle ↔ Zahnradabdeckung und Rutschkupplung ↔ Kardanwelle (der Becher von E2 liegt vor der Abdeckung).

Engste Abstände ohne Überschneidung (Fusion `measureMinimumDistance`, 25Z, in Klammern 16Z):

| Hüllkörper | Abstand |
|---|---|
| Akku ↔ XT60 | 0,50 mm |
| XT60 ↔ Vorderachsgetriebe | 1,00 mm |
| Servo ↔ Vorderachsgetriebe | 1,50 mm |
| Motor ↔ Zahnradabdeckung | 2,00 mm (Bauraum Motorhalter ab der Innenseite der Wand) |
| Motor ↔ Regler, Servo ↔ Kardanwelle | 2,00 mm |
| Grundplatte ↔ Lenk-Bewegungsraum vorne rechts | 3,43 mm |
| Motor ↔ Rutschkupplung | 4,00 mm |
| Motor ↔ Kardanwelle (Becher E2) | 4,75 mm (16Z: **2,05 mm**) |
| Zahnradabdeckung ↔ Dämpfer hinten rechts | 4,96 mm (16Z: 10,20 mm) |
| Motor ↔ Motorritzel | 5,00 mm (Lücke Flansch–Ritzel: Motorhalter und Abstand) |
| Motor ↔ Empfänger | 5,22 mm (16Z: 7,53 mm) |
| Akku-Entnahmeweg ↔ Kardanwelle | 6,25 mm |
| Akku ↔ Kardanwelle | 6,53 mm |
| Dämpfer vorne ↔ Wellenraum vorne | 9,91 mm |
| UBEC ↔ Servo | 9,75 mm |
| Dämpfer hinten ↔ Wellenraum hinten | 10,50 mm |

## Bodenfreiheit (MECH-SKE-011)

Tiefster Punkt aller Hüllkörper außer Rädern und ihren Bewegungsräumen: Unterkante Grundplatte bei **Z = 25,0 mm**. Danach folgen die Achsgetriebe und alle Teile auf der Platte bei 29,0 mm, die Radachsen und der Bauraum des Hauptzahnrads bei 33,0 mm, die Antriebswellen bei 37,2 mm. Die Bewegungsräume der Räder reichen beim Ausfedern bis Z = −13,67 mm (hinten) bzw. −11,67 mm (vorne), die der Wellen und Radachsen bis Z = 19,3 mm. Sie zählen zu den Rädern: Ausgefedert hängt das Rad, die Bodenfreiheit gilt in Konstruktionslage.

## Grundplatte (MECH-SKE-012, MECH-SKE-013)

Der Umriss folgt den Hüllkörpern, die auf der Platte sitzen:
- hinten schmal: X −157…−105,1, Breite `getriebe_b` = 37,2 mm (Hinterachsgetriebe)
- Mitte breit: X −105,1…89,5, Y −74…58 (Zahnradabdeckung, Motor, Akku links, Elektronik rechts, XT60)
- vorne schmal: X 89,5…157, Y −28,0…18,6 (Vorderachsgetriebe, Servo)

**Gesamt: 314,0 × 132,0 × 4 mm** (Messung Hüllquader in Fusion, unverändert).

**Teilung für den Druck:** Stoß bei `teilung_x` = 0 mm mit `teilung_ueberlappung` = 30 mm. Im Stoß hat jedes Teil die halbe Plattenstärke (hinten unten, vorne oben).

| Teil | X | Hüllquader (L × B) | ≤ 250 × 250 mm |
|---|---|---|---|
| `grundplatte-hinten` | −157,0…15,0 | 172,0 × 132,0 mm | ja |
| `grundplatte-vorne` | −15,0…157,0 | 172,0 × 132,0 mm | ja |

**Begründung der Lage:** Damit beide Teile einschließlich Überlappung höchstens 250 mm lang sind, muss `teilung_x` zwischen −78 und +78 mm liegen. Der Stoß (`teilung_x` ± 15 mm) darf nicht unter Motor (X −88,1…−36,1), Motorhalter, Zahnradabdeckung oder einem Achsgetriebe (bis −105,1 bzw. ab 80,4) liegen. Daraus folgt −21,1 < `teilung_x` < 65,4 mm. Gewählt bleibt 0 mm: Beide Teile sind gleich lang (172 mm), der Stoß liegt 21 mm vor dem Motor, unter Akku und Regler; das ist erlaubt (Entscheidung 2026-10-27). **Hinweis für die Anforderung „Grundplatte“:** Die Verbindung am Stoß muss unter Akku und Regler flach bleiben bzw. deren Halter mit einbeziehen.

## Akku-Wechsel (MECH-SKE-015)

Über dem Akku ist ein Entnahmeweg von 138 × 46 × 100 mm als Bauraum modelliert (`elektronik-akku-entnahmeweg`). Er überschneidet sich mit keinem Hüllkörper (engster Abstand zur Kardanwelle 5,0 mm). Ein späteres Oberdeck muss diesen Weg freilassen oder abnehmbar sein.

## Schwerpunkt (MECH-SKE-016)

Hüllkörper mit Masse, Werte aus Fusion (`physicalProperties`, Version 19, gleich wie Version 18). Alle anderen Körper haben das Material `masse-null`. Der Schwerpunkt wird über das **ganze Design** bestimmt (`rootComponent.getPhysicalProperties`):

| Hüllkörper | Masse | Status |
|---|---|---|
| Akku | 300,0 g | belegt |
| Motor | 223,0 g | belegt |
| Regler | 90,0 g | belegt |
| Servo | 64,0 g | belegt |
| UBEC | 34,0 g | belegt |
| Empfänger | 12,7 g | belegt |
| Räder hinten | 2 × 53,0 g | gewogen [M1] (`rad_masse`) |
| Räder vorne | 2 × 50,0 g | gewogen [M1] (`rad_masse_v`) |
| **Ganzes Design** | **929,7 g** | Schwerpunkt **X −11,70 / Y −4,78 / Z 46,03 mm** |

Der Schwerpunkt liegt quer **4,78 mm** rechts der Fahrzeugmitte (Grenze 10 mm). Die Räder sind 194 g leichter als vorher angenommen (4 × 100 g); Motor und Elektronik rechts wiegen dadurch anteilig mehr. Reserve zum Ausgleich: Akku weiter nach links (`akku_y_innen`).

### Massenabgleich (Skript)

Die Masse-Parameter wirken nicht von selbst. Nach jeder Änderung eines Masse-Parameters oder der Maße von Akku, Motor, Regler, Servo, Empfänger, UBEC oder Rad dieses Skript in Fusion ausführen (Skripte und Add-Ins oder MCP `fusion_mcp_execute`). Es setzt die Dichte jedes `masse-*`-Materials auf Masse/Volumen, alle anderen Körper auf `masse-null`, und gibt den Schwerpunkt aus.

```python
import adsk.core, adsk.fusion

MASSEN = {
    'elektronik-akku': 'akku_masse', 'mittelantrieb-motor': 'motor_masse', 'elektronik-regler': 'regler_masse',
    'lenkung-servo': 'servo_masse', 'elektronik-empfaenger': 'empf_masse', 'elektronik-ubec': 'ubec_masse',
    'fahrwerk-rad-vl': 'rad_masse_v', 'fahrwerk-rad-vr': 'rad_masse_v', 'fahrwerk-rad-hl': 'rad_masse', 'fahrwerk-rad-hr': 'rad_masse',
}

def material(d, name):
    m = d.materials.itemByName(name)
    return m if m else d.materials.addByCopy(d.materials.item(0), name)

def matname(cname):
    # Räder vorne und hinten sind verschieden breit: je Achse ein Material
    if cname.startswith('fahrwerk-rad-'):
        return 'masse-fahrwerk-rad-' + cname[-2]
    return 'masse-' + cname

def run(_context: str):
    d = adsk.fusion.Design.cast(adsk.core.Application.get().activeProduct)
    null = material(d, 'masse-null')
    null.materialProperties.itemById('structural_Density').value = 0.001  # kg/m³
    for occ in d.rootComponent.occurrences:
        c = occ.component
        par = MASSEN.get(c.name)
        for b in c.bRepBodies:
            m = null
            if par:
                m = material(d, matname(c.name))
                kg = d.userParameters.itemByName(par).value
                m.materialProperties.itemById('structural_Density').value = kg / (b.volume * 1e-6)
            if b.material.name != m.name:
                farbe = b.appearance
                b.material = m
                b.appearance = farbe
    pp = d.rootComponent.getPhysicalProperties(adsk.fusion.CalculationAccuracy.VeryHighCalculationAccuracy)
    cg = pp.centerOfMass
    print('Gesamt %.1f g, Schwerpunkt X %.2f Y %.2f Z %.2f mm' % (pp.mass * 1000, cg.x * 10, cg.y * 10, cg.z * 10))
```

## Federweg (MECH-SKE-017)

Die Anleitung [A1] nennt weder Hub noch Einbaulänge der CVA-Dämpfer. Gemessen am Bausatz ([M1] § 7): vorne Augenabstand 69 / 51 mm (Hub **18 mm**), hinten 95 / 68 mm (Hub **27 mm**). Der Federweg am Rad ist Hub × Hebelverhältnis Rad : Dämpfer. Das Hebelverhältnis muss nach den Achsanforderungen mindestens 1,5 sein (TT-02B, MECH-HAC-010 und MECH-VAC-013), wenn der Dämpfer den Federweg begrenzt:

| | Hub | Federweg | Hebel | |
|---|---|---|---|---|
| vorne | 18 mm | `federweg` = **35 mm** | `hebel_v` = **1,94** | ≥ 1,5 |
| hinten | 27 mm | `federweg_h` = **41 mm** | `hebel_h` = **1,52** | ≥ 1,5 |

Hinten wären es mit 35 mm nur 1,30. **Nutzerentscheidung 2026-12-10 (Variante 1):** Federweg hinten **41 mm**, der Dämpfer bleibt Endanschlag wie beim Original (statt 35 mm mit eigenem Anschlag). Aufteilung wie bisher 2/3 ein, 1/3 aus: hinten 27,33 / 13,67 mm, vorne 23,33 / 11,67 mm. Beide Werte bleiben **am Prototyp zu messen**; das echte Hebelverhältnis legen die Querlenker und Dämpferbrücken fest.

## Parametertest (MECH-SKE-001)

`radstand` = 280 mm und `spurbreite` = 220 mm gesetzt (Version 18 vor dem Speichern, mit Version 19 wiederholt): Zeitleiste (327 Elemente) ohne Fehler und Warnungen, Räder, Getriebe, Dämpfer, Servo, Kardanwelle, Wellen und Bewegungsräume folgen. Die Prüfmaße zeigen, was mit den festen Bausatzteilen nicht mehr passt: `kardan_spiel` = +14,0 mm (E1 zu kurz), `knochen_raus_h` = −3,76 mm in Version 19 (Version 18: −0,96 mm; der Knochen fällt hinten ausgefedert aus dem Becher), `radachse_v_spiel` = +4,5 mm. Danach auf 266 / 208 mm zurückgesetzt: wieder ohne Fehler, alle Prüfmaße wie oben.

Weiterer Test: `ritzel_zaehne` = 16 (siehe [Zahnebene](#zahnebene-ritzel-und-motor)), ohne Zeitleistenfehler.

![Parametertest mit 280/220 mm](images/skelett-parametertest-280-220.png)

*Bild aus Version 8 (vor der Messung). Der Test wurde mit Version 18 und 19 wiederholt; das Bild ist nicht neu aufgenommen, weil sich am Verhalten (Räder und Hüllkörper folgen) nichts geändert hat.*

## Offene Punkte und Hinweise für die nächsten Baugruppen

**Messpunkte** (Stand nach der Messung vom 2026-12-10, [M1]):
1. **Lage der Radachse (geschätzt, beim ersten Zusammenbau prüfen):** `radachse_lage_schaetzung` = 2,5 mm. Prüfen, ob der Knochen in Fahrlage Längsspiel hat und beim Einfedern nicht auf Block geht; dabei den Abstand der Becherränder N2 ↔ N1 messen (Modell hinten 43,4 mm waagerecht, Block bei 42,7 mm gerade).
2. 🔧 **Knochen N3 bei 30°:** 27° sind geprüft. Hinten werden mit 41 mm Federweg ausgefedert 29,5° erreicht.
3. **Motor und Ritzel:** Wellenlänge des Motors (15 mm laut [E2]), Zahnbreite und Bund des Ritzels; `motor_welle_reserve` ist 0,0 mm.
4. Übrige vorläufige Maße (rote Hüllkörper): Regler, UBEC, XT60, Ritzelbreite, Wand und Zuschlag der eigenen Achsgetriebe. Liste in `docs/messwerte-bausatz.md`, „Noch zu messen“.

**Hinweise:**
- **Hinterachse:** Getriebe, Lagerbock und Zahnradraum mit `getriebe_eingang` 68,4, Lagerabstand 22,7 (Mitte zu Mitte) und Zahnebene X −99,1 neu auslegen; `diff_abtrieb_y` ist jetzt 27,44 mm (vorher fest 31,86), Diff-Becher N2 bei Y ±34; Federweg 41 mm (`federweg_h`), Prüfstellungen neu bestimmen; Gelenkabstand mit der echten Kinematik gegen `knochen_*` prüfen.
- **Mittelantrieb:** Zahnebene X −99,1 statt −105,5, Motorflansch X −88,1 (Motorhalter = Vorderwand). Motor ↔ Becher E2 bei 16Z nur 2,05 mm. Eine Rutschkupplung braucht mehr Platz auf E2 (`rk_luft` −9 mm).
- **Vorderachse:** Becheröffnung E2 vorne bei X +64,6; Vorderachsgetriebe bis X 80,4; Dämpfer 69 / 51 mm.
- **Lenkung:** Das äußere Gelenk der vorderen Welle liegt 4,54 mm innerhalb der angenommenen Lenkachse (`lenkgelenk_versatz`); `lenkachse_versatz` = 20 mm ist eine Annahme.
- **Dämpfer** sind vereinfacht senkrecht bei Y ±55 mm und ausgefedert modelliert (hinten bis Z 137). Die echte Lage legen Querlenker und Dämpferbrücken fest.
- Federweg-Aufteilung (2/3 ein, 1/3 aus), `lenkwinkel_max` und `lenkachse_versatz` sind Annahmen aus dem Anforderungsdokument.

## Historie

- **Fassung 1** (2026-10-27, PR #5, Design-Version 6): Spender TLR 22X-4, Radstand 283,5 mm, Spur 250 mm außen, Räder Carson Ø 85 × 40 mm, Mittelantrieb mit TLR-Rutschkupplung, Mittelschott und zwei Mittelwellen. Ergebnis damals: Grundplatte 335,5 × 154 mm, Teilung bei X = 50 mm. In Fassung 2 entfernt: die Hüllkörper `mittelantrieb-mittelschott`, `mittelantrieb-abtrieb-vorne`, `mittelantrieb-mittelwelle-vorne` (die hintere Mittelwelle ist jetzt `mittelantrieb-kardanwelle`) und die Parameter `zahn_pitch`, `mittelwelle_*`, `mitte_*`, `mittelantrieb_*`, `ms_*`, `abtrieb_*`, `daempfer_gehaeuse`, `daempfer_hub`, `motor_vorne_x`, `radachse_becher`.
- **Fassung 2** (2026-10-28, Design-Version 8): Umstellung auf Tamiya TT-02B (dieses Dokument).
- **Review 1** (2026-10-28, Design-Version 9): Bauraum für den Motorhalter (`motorhalter_dicke`, Motor und Elektronik rechts 4 mm nach vorne), Bilanz auf E2 mit Lager BB2 und Mitnehmer GB3 (`e2_lager_b`, `e2_mitnehmer_l`, `rk_serie_luft` −12 → −24 mm), Kommentare `getriebe_eingang` und `e2_frei` ehrlich formuliert, Nutzerentscheidung „Antriebsachse bleibt hoch“ eingearbeitet.
- **Review 2** (2026-10-28, Design-Version 10): `rk_luft` zählt vorderes Lager BB2 und Mitnehmer GB3 mit (+3 → −9 mm), Kommentare `getriebe_vor_achse` und `rk_l` angeglichen; MECH-SKE-008 „teilweise erfüllt“ nach Nutzerentscheidung (Abnahme mit `motor_welle_reserve` < 0); Komponentenzahl genau angegeben (39 Hüllkörper + Root).
- **Messwerte** (2026-12-10, Design-Version 18): Maße des Bausatzes eingearbeitet ([M1]). Antriebsstrang (E1, E2, Lager, Zahnebene, Diff-Becher), Knochen, Radachsen, Räder, Dämpfer und Radmassen gemessen statt vorläufig; Federweg hinten 41 mm (`federweg_h`); Hauptzahnrad zwischen den Lagern von E2, Motorhalter als Vorderwand der Abdeckung (`motor_welle_reserve` −3,0 → 0,0 mm); XT60 neben das längere Vorderachsgetriebe; neue Prüfmaße `knochen_*` und `hebel_*`; entfernt `rk_serie_luft`, `daempfer_augen`, `daempfer_feder_h`, `daempfer_feder_v`.
- **Knochenlage** (2026-12-11, Design-Version 19): Blocklänge des Knochens gemessen (Becherränder 42,7 mm, `knochen_einsteck_max` 7,75 → 7,9 mm); Lage der Radachse um 2,5 mm nach außen geschätzt (`radachse_lage_schaetzung`, neu), weil der Knochen nach der Messkette auf Block ginge. `knochen_block_h` −2,10 → 0,70 mm, `diff_abtrieb_y` 26,19 → 27,44 mm; Interferenz 47 gewollte Überschneidungen.
