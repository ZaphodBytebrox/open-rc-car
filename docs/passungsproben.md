# Passungsproben

- **Anforderungen:** `docs/anforderungen/passungsproben.md` (Kürzel PAS)
- **Fusion:** Projekt „open-rc-car“, Design „open-rc-car-passungsproben“ (neu, nicht vom Skelett abgeleitet). **Hinweis:** Der Fusion-MCP-Server darf ein neues Design nicht zum ersten Mal in der Cloud speichern („must be saved by the user first“). Das Design ist in Fusion offen, aber noch nicht in der Cloud. Der Nutzer speichert es einmal von Hand unter diesem Namen im Projekt „open-rc-car“. Bis dahin ist `cad/fusion/passungsproben.f3d` der vollständige Stand (mit Zeitleiste und Parametern).
- **Exporte:** `cad/fusion/passungsproben.f3d`, `cad/step/passungsproben.step` (1 Komponente `passungsproben` mit 20 Körpern: je Druckteil ein Körper, die Blinddeckel als 5 Körper; siehe „Aufbau in Fusion“), 16 STL in `print/stl/passungsprobe-*.stl`
- **Stand:** 2026-12-31 (erste Ergebnisse: MS und ES in PETG)

Kleine Probeleisten legen die vorläufigen Passungen der Druckteile für den Drucker des Nutzers fest, in PETG (Testteile) und Prusament PC (fertige Teile). Jede Leiste hat 5 Stufen um den vorläufigen Wert, eingravierte Werte und ein Kennzeichen der Passung. Die Proben sind keine Fahrzeugteile. Die gefundenen Werte werden **nicht hier**, sondern in den Folge-PRs der Baugruppen übernommen.

![Alle Proben von oben](images/passungsproben-oben.png)

*Alle 16 Druckteile von oben (Fusion-Lage). Von unten nach oben: ES, EW, ET, MS, MW, L11S, L11W, L12, L8, SF, SD, KP, Gleitspiel mit Sockel, Blinddeckel mit Öffnung.*

![Senkrechte Bohrungen](images/passungsproben-senkrecht.png)

*Senkrechte Bohrungen: Stift fest (SF), Lagersitz 5x8 (L8), Lagersitz 8x12 (L12, Wand 9 mm, Beschriftung auf der Oberseite), Lagersitz 5x11 senkrecht (L11S).*

![Waagerechte Bohrungen](images/passungsproben-waagerecht.png)

*Waagerechte Bohrungen (Achse in der Schichtebene): Kingpin (KP), Stift drehend (SD), Lagersitz 5x11 waagerecht (L11W), M3 waagerecht (MW), Einsatz waagerecht (EW). Die Blöcke haben einen Rundbogen oben, die Beschriftungsleiste liegt dahinter.*

![Gleitspiel und Blinddeckel](images/passungsproben-gleitspiel-blinddeckel.png)

*Gegenstücke: Wand des Motorhalters (4 mm) mit 5 Fenstern und der Sockel-Ausschnitt „GL“; 5 Blinddeckel Ø 13,3…13,7 und die Rahmen-Vorderwand (1,5 mm) mit der E1-Öffnung Ø 13,5.*

![Lagersitze von unten](images/passungsproben-lager-fase-unten.png)

*Lagersitze L8, L12 und L11S von unten (Bettseite): Fase 0,4 × 45° an jedem durchgehenden Sitz gegen den Elefantenfuß (Review 1).*

## Ergebnis

| Kennz. | STL (`print/stl/`) | Passung | Nennmaß (Quelle) | Stufen (im Modell gemessen) | Lage im Druck | Wand (gemessen) | Hüllquader (mm) | Masse PETG / PC |
|---|---|---|---|---|---|---|---|---|
| ES | `passungsprobe-einsatz-senkrecht.stl` | Gewindeeinsatz M3 kurz (Pos. 30), Ø | Ø 4 × 6 (`akku_/ha_/va_/kr_einsatz_d`, `_t`) | Ø 3,8 / 3,9 / 4,0 / 4,1 / 4,2, Tiefe 6,0 | Achse senkrecht | 1,20 | 66,0 × 11,4 × 7,2 | 1,5 / 1,5 g |
| EW | `passungsprobe-einsatz-waagerecht.stl` | Gewindeeinsatz, Ø | wie ES | Ø 3,8…4,2, Tiefe 6,0 | Achse waagerecht | 1,20 | 66,0 × 12,6 × 6,6 | 1,7 / 1,6 g |
| ET | `passungsprobe-einsatz-tiefe.stl` | Gewindeeinsatz, Tiefe | Tiefe 6 (`*_einsatz_t`) | Tiefe 5,6 / 5,8 / 6,0 / 6,2 / 6,4 bei Ø 4,0 | Achse senkrecht | 1,20 | 66,0 × 11,2 × 7,6 | 1,6 / 1,5 g |
| MS | `passungsprobe-m3-senkrecht.stl` | M3-Durchgang | Ø 3,2 (`gp_/ha_/va_bohrung`), 3,4 (`kr_bohrung`) | Ø 3,0 / 3,1 / 3,2 / 3,3 / 3,4, Länge 4 | Achse senkrecht | 1,20 | 66,0 × 10,6 × 4,0 | 0,9 / 0,9 g |
| MW | `passungsprobe-m3-waagerecht.stl` | M3-Durchgang | wie MS | Ø 3,0…3,4, Länge 4 | Achse waagerecht | 1,20 | 66,0 × 9,4 × 5,8 | 0,9 / 0,9 g |
| L11S | `passungsprobe-lager-5x11-senkrecht.stl` | Lagersitz 5x11x4 (Pos. 14) | Ø 11 + 0,1 (`ha_/va_lager_spiel`, `ha_e2h_spiel`) | Ø 10,9 / 11,0 / 11,1 / 11,2 / 11,3, Tiefe 4 (durchgehend, bettseitig Fase 0,4 × 45°, zylindrisch Z 0,4…4,0) | Achse senkrecht | 2,50 (an der Fase 2,10) | 105,0 × 21,5 × 4,0 | 3,6 / 3,5 g |
| L11W | `passungsprobe-lager-5x11-waagerecht.stl` | Lagersitz 5x11x4 | wie L11S | Ø 10,9…11,3, Tiefe 4 | Achse waagerecht | 2,00 | 100,0 × 9,4 × 15,3 | 3,5 / 3,4 g |
| L12 | `passungsprobe-lager-8x12.stl` | Lagersitz 8x12x3,5 (Pos. 14) | Ø 12 + 0,1 (`ha_lager_spiel`) | Ø 11,9 / 12,0 / 12,1 / 12,2 / 12,3, Tiefe 3,5 (bettseitig Fase 0,4 × 45°, zylindrisch Z 0,4…3,5) | Achse senkrecht | 9,00 (auch zwischen den Sitzen) | 115,3 × 30,3 × 3,5 | 10,9 / 10,5 g |
| L8 | `passungsprobe-lager-5x8.stl` | Lagersitz 5x8x2,5 (Pos. 15) | Ø 8 + 0,1 (`va_lager_spiel`) | Ø 7,9 / 8,0 / 8,1 / 8,2 / 8,3, Tiefe 2,5 (bettseitig Fase 0,4 × 45°, zylindrisch Z 0,4…2,5) | Achse senkrecht | 2,00 (an der Fase 1,60) | 85,0 × 17,1 × 2,5 | 1,7 / 1,6 g |
| SF | `passungsprobe-stift-fest.stl` | Stift Ø 3 fest im Bock (Pos. 60) | Ø 3 + 0,1 (`ha_/va_stift_spiel_bock`) | Ø 2,9 / 3,0 / 3,1 / 3,2 / 3,3, Sackloch 7,25 | Achse senkrecht | 3,00 | 70,0 × 14,1 × 8,4 | 3,7 / 3,5 g |
| SD | `passungsprobe-stift-drehend.stl` | Stift Ø 3 drehend im Querlenkerrohr | Ø 3,2 (Rohr Ø 7) | Ø 3,0 / 3,1 / 3,2 / 3,3 / 3,4, Länge 7 | Achse waagerecht | 1,90 | 66,0 × 12,4 × 7,2 | 2,1 / 2,0 g |
| KP | `passungsprobe-kingpin.stl` | Kingpin-Bund Ø 4 (Pos. 75) | Ø 4 + 0,1 (`va_kp_spiel`) | Ø 3,9 / 4,0 / 4,1 / 4,2 / 4,3, Länge 4 (Ohrdicke) | Achse waagerecht | 1,95 | 66,0 × 9,4 × 8,2 | 1,6 / 1,6 g |
| GL | `passungsprobe-gleitspiel.stl` | Gleitspiel Sockel im Fenster | 0,3 je Seite (`ma_spiel`) | Fensterhöhe 6,2 / 6,4 / 6,6 / 6,8 / 7,0 bei Steg 6,0 = Spiel 0,1…0,5 je Seite; Fensterlänge 10,0; Fensterboden Z 1,4, Decken Z 7,6 / 7,8 / 8,0 / 8,2 / 8,4 (alle auf Schichtgrenzen, Vielfache von 0,2) | Wand stehend | Wand 4,00 | 73,5 × 9,4 × 9,8 | 2,5 / 2,4 g |
| GL | `passungsprobe-gleitspiel-sockel.stl` | Gegenstück: Sockel-Ausschnitt | Sockel 4 mm dick | 8,0 × 6,0 × 4,0 | flach | – | 8,0 × 6,0 × 4,0 | 0,2 / 0,2 g |
| BD | `passungsprobe-blinddeckel.stl` | Presssitz Blinddeckel (5 Deckel) | Ø 13,5 (`2 × ma_e1_r`) | Ø 13,3 / 13,4 / 13,5 / 13,6 / 13,7 × 1,5 | flach | – | 74,3 × 13,7 × 1,5 | 1,3 / 1,3 g |
| BD | `passungsprobe-blinddeckel-oeffnung.stl` | Gegenstück: E1-Öffnung | Ø 13,5, Wand 1,5 | Ø 13,5 | Wand stehend | Wand 1,50 | 24,0 × 6,9 × 24,0 | 1,0 / 1,0 g |
| | **Summe** | | | | | | | **38,9 / 37,4 g** |

- **Messung im Modell:** Durchmesser, Längen und Wände per Prüfskript über die Zylinderflächen jedes Körpers; Fensterhöhen per `pointContainment` (Auflösung 0,005 mm), Lage der Fensterböden und -decken über die waagerechten Flächen. Alle Werte entsprechen den Parametern.
- **Überhang-Prüfung:** Skript über alle ebenen Flächen mit Normale −Z oberhalb des Betts. Übrig sind nur die 5 Fensterdecken der GL-Wand (Brücken 10,0 × 4,0). Die Schrift ragt nirgends mehr unter Block, Ring oder Wand (vorher 0,74 × 0,49 mm je Komma bei EW, MW, SD, KP, L11W, GL, BD-Öffnung und bis 0,21 mm bei L11S). Bei ES bleibt an einer Ziffer eine Fläche von 0,03 × 0,01 mm, die kein Slicer auflöst.
- **Masse:** Volumen der STL × 1,27 g/cm³ (PETG) bzw. 1,22 g/cm³ (PC), 100 % Füllung, zusammen 30,65 cm³. Grenze ≤ 40 g je Material (MECH-PAS-006, geändert 2026-12-13). Die Lagerprobe 8x12 mit 9 mm Wand allein bringt 10,9 g.
- **STL:** alle 16 mannigfaltig (Kantenprüfung: jede Kante an genau 2 Dreiecken), Unterseite bei Z 0. Die STL liegen in Drucklage (Z oben = so drucken).

## Druckausrichtung und Wand (MECH-PAS-003, -004)

Abgleich mit den Druckhinweisen der Baugruppen (`docs/hinterachse.md`, `docs/vorderachse.md`, `docs/mittelantrieb.md`, `docs/grundplatte-oberdeck.md`, `docs/karosseriehalter-rammschutz.md`):

| Passung | Lage im echten Teil | Probe | Wand im echten Teil → Probe |
|---|---|---|---|
| Gewindeeinsatz | **beide:** **senkrecht** in den Akkuanschlägen und in der Lenkung (Lagerböcke, Umlenkhebel, Servohalter, Servo-Saver-Nabe; jeweils Fuß- bzw. Plattenseite auf dem Bett); **waagerecht** in der Mittelstütze (liegt beim Druck auf der Seite; bis 2026-12-31 hier fälschlich unter senkrecht), in den Getriebehälften (Teilungsfläche auf dem Bett, alle Einsätze liegen quer), im Lagerbock E2 (Schraubenachsen quer), in den Querlenkerböcken (Seitenfläche X auf dem Bett, die Einsätze für die Schrauben von unten liegen quer; `docs/hinterachse.md` und `docs/vorderachse.md`, Druckhinweise), in der Dämpferlasche der Querlenker (Querlenker flach, Bolzenachse quer), in den Achsschenkeln (Nabe senkrecht, Kingpin- und Spurhebel-Einsätze etwa waagerecht), im Frontschott (Brücke), in den Karosserie-Trägern (Balken auf dem Bett) und Pfosten (liegend) | ES + ET senkrecht, EW waagerecht | dünnste Wand 1,2 (`ha_lb_einsatz_wand`, Servohalter-Füße, Erhöhung Servo-Kugel) → 1,2 |
| M3-Durchgang | **beide:** senkrecht in der Grundplatte; waagerecht in den Schraubenaugen des Lagerbocks E2, den Querlenker-Bolzen (Querlenker flach) und im Pfostenflansch | MS, MW | Schraubenauge Lagerbock 1,2 → 1,2 |
| Lagersitz 5x11 | **beide:** senkrecht in Radträger und Achsschenkel (Stirnfläche der Nabe auf dem Bett); waagerecht im Lagerbock E2 (Unterseite auf dem Bett) und im Getriebegehäuse (E2 hinten) | L11S, L11W | senkrecht 2,5 (`ha_rt_lager_wand`, Achsschenkel-Nabe Ø 16,1) → 2,5; waagerecht 2,0 (`ha_lager_wand`, Lagerring Lagerbock) → 2,0 |
| Lagersitz 8x12 | nur senkrecht (Diff-Lager in den Getriebehälften, Teilungsfläche auf dem Bett) | L12 | radial ≥ 9 → 9,0, auch zwischen zwei Sitzen (Nutzerentscheidung 2026-12-13) |
| Lagersitz 5x8 | nur senkrecht (Umlenkhebel, „Lagersitze senkrecht“) | L8 | 2,0 → 2,0 |
| Stift fest | nur senkrecht (Querlenkerbock: Seitenfläche auf dem Bett, Sackloch nach oben) | SF | Bock ca. 6,45, zur Einsatzbohrung 1,45 → 3,0 (Nutzerentscheidung 2026-12-13) |
| Stift drehend | nur waagerecht (Querlenkerrohr, Querlenker flach) | SD | Rohr Ø 7 um Ø 3,2 = 1,9 → 1,9 |
| Kingpin-Bund | nur waagerecht (C-Hub auf der Säulen-Vorderseite, Kingpin-Achse in der Schichtebene) | KP | Ohr Ø 8 um Ø 4,1 = 1,95 → 1,95; Ohrdicke 4 → Länge 4 |
| Gleitspiel | Halterwand steht (Fuß auf dem Bett), Fensterkanten oben/unten in der Schichtebene; Sockel flach (Sockel-Rückseite auf dem Bett) | GL-Wand stehend, Sockel flach | Halterwand 4,0 / Sockel 4,0 → 4,0 / 4,0 |
| Blinddeckel | Rahmen-Vorderwand steht (obere Platte auf dem Bett), Öffnung waagerecht; Deckel flach | Öffnung stehend, Deckel flach | Rahmen 1,5 → 1,5; Deckel 1,5 → 1,5 |

**Bekannte Unterschiede zum echten Teil:**
- Die waagerechten Bohrungen sitzen in Blöcken mit Rundbogen. Unten ist der Block bis aufs Bett voll (wie Füße und Stege an den echten Teilen).
- Die senkrechten Sacklöcher (ES, ET, SF) öffnen nach oben. Die Akkuanschläge der Grundplatte haben ihre Löcher offen zum Bett („Elefantenfuß“ am Rand); das prüft die Probe nicht.
- **Gleitspiel:** Statt des Kreises r 18 im Langloch gibt es einen geraden Steg 8 × 6 (Annahme im Anforderungsdokument). Das Fenster der Probe hat oben eine flache Brücke von 10 mm, der echte Motorhalter einen gestützten Bogen. Der Verschiebeweg beträgt 2 mm statt 2,5 mm, damit die Brücke ≤ 10 mm bleibt.
- **Lagersitze** gehen durch (ohne Lippe), damit sich ein Lager mit einem Dorn auf dem Außenring wieder herausdrücken und in der nächsten Stufe prüfen lässt.
- **Lagersitze am Bett (L12, L11S, L8):** Die durchgehenden Sitze beginnen auf dem Bett. Die erste Schicht wird dort durch den Elefantenfuß enger, die Probe fühlt sich dann zu stramm an. Deshalb haben die Sitze bettseitig eine Fase 0,4 × 45° (`pas_lager_fase`, 2 Schichten); die Sitzfläche ist 0,4 mm kürzer (L12 3,1 statt 3,5, L11S 3,6 statt 4,0, L8 2,1 statt 2,5). Der echte Diff-Lagersitz liegt in der Getriebehälfte **nicht** am Bett (`docs/hinterachse.md`, Druckhinweise: Teilungsfläche auf dem Bett, Sitz oben über der Zahnraum-Decke), ebenso die Radlager-Sitze nur an ihrer Stirnseite. Ohne Fase würde man an der Probe einen zu großen Durchmesser wählen, der im echten Teil zu lose sitzt. Grat an der Fase vor dem Prüfen entfernen (siehe Prüfanleitung).
- **Stift drehend:** Das Rohr der Probe ist 7 mm statt 25 mm lang. Das ist kürzer wegen der Massegrenze; für Lauf und Kippspiel reicht es.

## Druckhinweise (MECH-PAS-006, -011)

- **Lage:** jede STL so, wie sie liegt (Z oben). Keine Stützen.
- **Überhänge:**
  - Senkrechte Bohrungen und flache Teile haben keine.
  - Waagerechte Bohrungen haben oben einen Bogen. Der Teil über 45° ist eine kurze Brücke mit der Sehne 0,707 × d: höchstens 8,0 mm (L11W, Ø 11,3) bzw. 9,5 mm (E1-Öffnung Ø 13,5).
  - Die Fenster der Gleitspiel-Wand sind 10,0 mm lange Brücken. Fensterboden (Z 1,4) und Decken (Z 7,6…8,4) liegen auf Schichtgrenzen (Vielfache von 0,2 mm, `pas_gl_rand` 1,4). So schneidet der Slicer (Schichtmitte 0,1 / 0,3 / …) nie genau auf einer Fensterkante, und die Fensterhöhen fallen eindeutig aus.
  - Alles ist ≤ 10 mm. Die Rundbögen der Blöcke sind außen konvex.
- **Einzeln nachdruckbar:** jede Leiste und jedes Gegenstück als eigene STL.
- **Bauraum:** größtes Teil L12 mit 115,3 × 30,3 mm.
- **Slicer-Einstellungen wie bei den Fahrzeugteilen:** Schicht 0,2 mm, Düse 0,4 mm, gleiche Perimeterzahl und Füllung. Die Einstellungen in der Ergebnistabelle notieren.
- **Material:** derselbe Satz einmal in PETG und einmal in Prusament PC. Die PC-Proben gleich nach dem Druck mit „PC“ markieren (z. B. Filzstift auf der Unterseite), weil die STL gleich sind.
- **Druckzeit (MECH-PAS-011, SOLL ≤ 2 h je Material), Abschätzung aus dem Volumen:**
  - 30,65 cm³ bei ca. 5–6 mm³/s mittlerem Durchsatz (kleine Teile, viele Perimeter, Mindest-Schichtzeit) ergeben **ca. 1,5–1,75 h**.
  - Am meisten braucht L12 mit 8,6 cm³.
  - 🔧 Die Slicer-Schätzung vor dem Druck in die Ergebnistabelle eintragen. Liegt sie über 2 h, lässt sich L12 getrennt drucken.

## Prüfanleitung (MECH-PAS-009, -010)

### Allgemein
- Die Proben vor dem Prüfen mindestens 1 h auskühlen lassen (PC schrumpft nach).
- **Messen:** Bohrungen mit dem Messschieber (Innenmessschenkel), jeweils 2 × um 90° versetzt messen. Bei waagerechten Bohrungen einmal waagerecht und einmal senkrecht messen; dort wird die Bohrung meist oval. Kleine Bohrungen (≤ 4,3) zusätzlich mit Bohrerschäften als Lehre prüfen (Ø 3,0 / 3,5 / 4,0 aus dem Werkzeugkasten), Ergebnis „geht / geht nicht“.
- **Jede Stufe einzeln bewerten:** zu stramm / passt / zu lose. Gewählt wird die Stufe, die das Kriterium am besten erfüllt. Liegt sie am Rand (Stufe 1 oder 5), den Startwert verschieben (`pas_<k>_start`) und die Leiste nachdrucken.
- **Übernahme in die Baugruppen erst in den Folge-PRs.** Gewählter Durchmesser − Nennmaß des Zukaufteils = neuer Wert des Spiel-Parameters, z. B. Lagersitz 5x11 passt bei Ø 11,15 → `ha_lager_spiel` = 0,15. Bei abweichenden Ergebnissen für PETG und PC gilt der PC-Wert für die fertigen Teile.

### Jetzt prüfbar (ohne Zukaufteile)
| Leiste | Prüfung | Kriterium |
|---|---|---|
| alle | Bohrungen messen (Messschieber, Bohrerschäfte) | gemessener Ø je Stufe in die Tabelle; Abweichung zum Sollwert zeigt das Maß des Druckers |
| MS, MW | M3-Schraube aus dem Bausatz (Pos. 1, Tamiya-Kleinteile sind M3) durchstecken | **Soll:** Schraube geht ohne Drehen leicht durch, wackelt kaum (Spiel ≤ ca. 0,2 mm). Zu stramm: muss gedreht werden, schneidet sich ein. Stufe mit 3,2 (Grundplatte/Achsen) und mit 3,4 (Karosseriehalter) getrennt bewerten |
| GL | Sockel-Ausschnitt „GL“ (4 mm) in jedes Fenster stecken (bündig mit der Wand) und quer über den Weg von 2 mm schieben | **Soll:** gleitet mit leichtem Fingerdruck über den ganzen Weg, kein Klemmen an keiner Stelle, kein spürbares Kippen quer zur Gleitrichtung. Die kleinste Stufe ohne Klemmen ist das gesuchte Spiel |
| BD | jeden Deckel von vorne in die E1-Öffnung drücken (Fingerdruck) | **Soll:** geht mit Daumendruck hinein, hält beim Umdrehen und leichtem Klopfen, lässt sich mit einem kleinen Schraubendreher wieder heraushebeln ohne zu brechen. Zu stramm: geht nur mit Werkzeug hinein oder die Wand verformt sich. Zu lose: fällt heraus |
| SF, SD, KP (Vorprüfung) | Bohrerschaft Ø 3 bzw. Ø 4 als Ersatz für Stift / Passschraube | nur zur Orientierung (Bohrerschaft ist ca. h8, der Stift m6); die Abnahme folgt nach Lieferung |

### Nach Lieferung (mit Zukaufteilen)
| Leiste | Prüfung | Kriterium |
|---|---|---|
| ES, EW | Gewindeeinsatz M3 kurz (Pos. 30) mit dem Lötkolben (Einschmelzspitze, PETG ca. 230 °C, PC ca. 270 °C) einsetzen | **Soll:** setzt gerade und bündig ohne großen Druck, kein Material quillt oben über den Rand, die Wand reißt nicht und beult nicht aus. Danach M3-Schraube einschrauben und anziehen (ca. 0,5 N·m): Einsatz dreht nicht mit und zieht nicht heraus. Zu klein: Wand beult oder reißt, viel Wulst; zu groß: Einsatz dreht oder sitzt schief. Vorher Außendurchmesser und Länge des Einsatzes messen und notieren |
| ET | Einsatz mit dem gewählten Ø aus ES einsetzen | **Soll:** Einsatz bündig, darunter bleibt Platz, sodass eine Schraube (Einsatzlänge + ca. 1 mm) nicht auf den Grund stößt. Kleinste Tiefe ohne Wulst am Boden. Bei Einsatzlänge > ca. 5 mm Startwert `pas_et_tstart` anpassen |
| L11S, L11W, L12, L8 | Vorher den Grat an der bettseitigen Fase (L11S, L12, L8) mit einem Entgrater oder Messer entfernen. Lager (Pos. 14 bzw. 15) von der Oberseite (nicht von der Fase) mit dem Daumen auf einer ebenen Fläche einpressen, danach mit einem Dorn auf dem Außenring herausdrücken | **Soll:** mit dem Daumen (bzw. leicht im Schraubstock mit Beilage) einpressbar, sitzt fest (fällt beim Klopfen nicht heraus, Außenring dreht nicht mit, wenn man den Innenring dreht), Lager läuft danach frei ohne Rauheit. Zu stramm: Lager läuft rau/klemmt oder nur mit Werkzeug einpressbar; zu lose: fällt heraus oder Außenring dreht. L11W in beiden Richtungen prüfen (ovale Bohrung) |
| SF | Zylinderstift ISO 2338 3 m6 (Pos. 60) in das Sackloch drücken | **Soll:** mit Daumendruck bzw. leichtem Hammerschlag einpressbar, hält gegen Herausziehen von Hand und dreht nicht von Hand. Zu stramm: Bock reißt; zu lose: Stift fällt heraus |
| SD | Stift durch das Rohr stecken und drehen, Rohr am Stift kippen | **Soll:** dreht frei ohne Klemmen, ohne spürbares Spiel (kein Klappern, Kippen kaum fühlbar). Kleinste Stufe, die frei dreht |
| KP | Kingpin-Passschraube ISO 7379 Bund Ø 4 (Pos. 75) durch das Ohr stecken und drehen | **Soll:** Bund dreht frei, ohne radiales Spiel. Kleinste Stufe, die frei dreht |

### Ergebnistabelle
Slicer und Einstellungen (je Material eintragen):

| | PETG | PC |
|---|---|---|
| Drucker / Slicer | | |
| Schicht / Düse / Perimeter / Füllung | 0,2 / 0,4 / | 0,2 / 0,4 / |
| Druckzeit laut Slicer (alle Proben) | | |
| Datum | MS, ES, EW: 2026-12-31 | |

Ergebnis je Stufe (Messwert in mm, Bewertung: − zu stramm, ✓ passt, + zu lose):

| Leiste | Stufe 1 | Stufe 2 | Stufe 3 | Stufe 4 | Stufe 5 | gewählt PETG | gewählt PC | → Parameter (Folge-PR) |
|---|---|---|---|---|---|---|---|---|
| ES Ø | 3,8: − | 3,9: − | 4,0: ✓ | 4,1: ✓ | 4,2: | **4,1** | | `akku_einsatz_d` (Akkuanschläge; übernommen 2026-12-31, Grundplatte Version 15), `va_einsatz_d` für Lenkung (Lagerböcke, Umlenkhebel, Servohalter, Servo-Saver-Nabe) |
| EW Ø | 3,8: | 3,9: | 4,0: | 4,1: ✓ | 4,2: | **4,1** | | `gp_ms_einsatz_d` (Mittelstütze; übernommen 2026-12-31, Grundplatte Version 16), `ha_einsatz_d` (Getriebehälften, Lagerbock E2, Querlenkerböcke, Querlenker), `va_einsatz_d` für Vorderachse (Frontschott, Querlenkerböcke, Querlenker, Achsschenkel), `kr_einsatz_d` (Träger, Pfosten) |
| ET Tiefe | 5,6: | 5,8: | 6,0: | 6,2: | 6,4: | | | `*_einsatz_t` |
| MS Ø | 3,0: | 3,1: ✓ | 3,2: | 3,3: | 3,4: | 3,1 (Grundplatte bleibt 3,2, Entscheidung 2026-12-31) | | `gp_/ha_/va_bohrung`, `kr_bohrung` |
| MW Ø | 3,0: | 3,1: | 3,2: | 3,3: | 3,4: | | | wie MS (waagerechte Bohrungen) |
| L11S Ø | 10,9: | 11,0: | 11,1: | 11,2: | 11,3: | | | `ha_lager_spiel`, `va_lager_spiel` (Radträger, Achsschenkel) |
| L11W Ø | 10,9: | 11,0: | 11,1: | 11,2: | 11,3: | | | `ha_lager_spiel` (Lagerbock E2), `ha_e2h_spiel` |
| L12 Ø | 11,9: | 12,0: | 12,1: | 12,2: | 12,3: | | | `ha_lager_spiel` (Diff-Lager) |
| L8 Ø | 7,9: | 8,0: | 8,1: | 8,2: | 8,3: | | | `va_lager_spiel` (Umlenkhebel) |
| SF Ø | 2,9: | 3,0: | 3,1: | 3,2: | 3,3: | | | `ha_/va_stift_spiel_bock` |
| SD Ø | 3,0: | 3,1: | 3,2: | 3,3: | 3,4: | | | Bohrung Querlenkerrohr (Hinter-/Vorderachse) |
| KP Ø | 3,9: | 4,0: | 4,1: | 4,2: | 4,3: | | | `va_kp_spiel` |
| GL Spiel je Seite | 0,1: | 0,2: | 0,3: | 0,4: | 0,5: | | | `ma_spiel` |
| BD Deckel-Ø | 13,3: | 13,4: | 13,5: | 13,6: | 13,7: | | | Blinddeckel-Ø (Mittelantrieb) |

Ein Parameter wird teils aus mehreren Leisten gespeist (z. B. `ha_lager_spiel` aus L11W und L12, `va_lager_spiel` aus L11S und L8, `va_einsatz_d` aus ES und EW). Weichen die Lagen ab, im Folge-PR getrennte Parameter je Lage bzw. Sitz anlegen.

Bemerkungen zu den Ergebnissen:
- **MS (PETG):** Die Schraube geht in Stufe 3,1 ohne Drehen durch; Stufe 3,0 ist nicht geprüft. Ob der Drucker Löcher größer oder kleiner macht, lässt sich daraus nicht ableiten (die Schraube ist real etwa 2,9 mm; ES spricht eher für maßhaltige oder leicht kleinere Löcher). Erst mit Messwerten der Bohrungen (Bohrerschäfte) auf andere Passungen übertragen. Die Grundplatte bleibt bei 3,2 (Durchgangsloch mit Senkung, Lochbild wie die Aluvariante, schon gedruckt).
- **ES (PETG, Einsatz ruthex RX-M3x5.7):** 3,8 und 3,9 gehen nicht hinein. 4,0 setzt gerade und bündig ein, kaum Wulst. 4,1 setzt ebenfalls ein (Foto), Halt beim Anziehen noch ungeprüft; 4,2 nicht bewertet. Gewählt hat der Nutzer **4,1** (weniger Druck auf die 1,2-mm-Wand); die Schraubenprobe (Anziehen ohne Mitdrehen) bei 4,1 hat der Nutzer bestätigt (Nutzerangabe 2026-12-31 nach dem Merge von PR #25: „Schraubenprobe passt.“).
- **EW (PETG, Einsatz ruthex RX-M3x5.7):** Nutzerangabe „beim EW sind es auch 4,1“: waagerecht dasselbe Maß wie senkrecht. Einzelbewertungen der übrigen Stufen und die Schraubenprobe sind nicht gemeldet. Übernommen für die Mittelstütze (`gp_ms_einsatz_d`, Grundplatte Version 16); die übrigen Baugruppen (`ha_`, `va_`, `kr_einsatz_d`) folgen in eigenen PRs.
- **ET vor dem Druck anpassen:** Die Leiste prüft Tiefe 5,6…6,4 bei Ø 4,0; der ruthex-Einsatz ist 5,7 mm lang (bei 6,0 bleiben nur 0,3 mm unter dem Einsatz). Vor dem Druck `pas_et_tstart` erhöhen und den Ø auf 4,1 setzen (eigener Folge-PR der Passungsproben). Die Wand der Lenkungsteile mit genau 1,2 mm (Servohalter, Lagerböcke, Saver-Nabe) wird mit 4,1 dünner (1,15 mm): im Folge-PR der Vorderachse die Teile anpassen.

Gemessene Zukaufteile (nach Lieferung): Gewindeeinsatz (ruthex RX-M3x5.7) Außen-Ø / Länge: … ; Lager 5x11 / 8x12 / 5x8 Außen-Ø: … ; Stift Ø: … ; Kingpin-Bund Ø: …

## Aufbau in Fusion (MECH-PAS-008)

- Eine Komponente je Druckteil, benannt wie die STL; Druckausrichtung in der Komponentenbeschreibung. Die Komponenten liegen nebeneinander in Y (nur Lage im Design, keine Fahrzeuglage).
- Jede Leiste `pas_<k>_…` hat: Nennmaß (`_nenn`, aus den Baugruppen mit Quelle im Kommentar), Startwert (`_start`), Schrittweite (`_schritt`), Wand (`_wand`), Stufen `_d1…_d5` (ET: `_t1…_t5`, GL: `_s1…_s5`), Länge bzw. Höhe (`_h`), abgeleitete Teilung (`_teil`). Gemeinsam: `pas_schrift_h` 4, `pas_schrift_t` 0,5, `pas_leiste_b` 6, `pas_leiste_h` 1,2, `pas_name_l` 16, `pas_abstand` 1,5, `pas_teil_min` 10, `pas_schrift_abst_w` 1,1 (Textrahmen zur Blockkante bei den waagerechten Leisten), `pas_lager_fase` 0,4 (bettseitige Fase der durchgehenden Lagersitze L12, L11S, L8, Fase-Feature „Fase bettseitig“).
- Skizzen: Kreise und Rechtecke sind über Ausdrücke voll bemaßt (alle Skizzen „voll bestimmt“ außer den Textskizzen; dort sind die Textrahmen in Lage und Größe bemaßt).
- **Beschriftung parametrisch:** Die Texte sind Ausdrücke der Stufenparameter, z. B. `'' + floor(pas_es_d1 / 1 mm + 0.001) + ',' + round(...)`. Ändert sich ein Nennmaß, ändern sich die eingravierten Werte mit.
- **Parametertest:** `pas_es_nenn` 4 → 4,5, `pas_l11_d` 11 → 12, `pas_gl_start` 0,1 → 0,2, `pas_bd_nenn` 13,5 → 14, `pas_l12_spiel` 0,1 → 0,2 und `pas_lager_fase` 0,4 → 0,3 gleichzeitig (nach Review 1 wiederholt). Die Zeitleiste (243 Elemente) baut ohne Fehler neu auf, je Leiste bleibt 1 Körper. Die Texte zeigen die neuen Werte (EW 4,3…4,7; L11S 11,9…12,3; L12 12,0…12,4; GL 0,2…0,6; BD 14,0). Danach sind alle Werte zurückgesetzt, Volumen und Texte wie vorher.
- **Mannigfaltigkeit:** Bei MW (Wand 1,2 = Leistendicke) berührte die durchgehende Bohrung die Leiste tangential, die STL hatte 5 offene Kanten. Abhilfe: Die Leiste von MW ist 1,0 mm dick (`pas_mw_leiste_h`), die Schrift 0,4 mm tief (`pas_mw_schrift_t`).
- **Schrift frei vom Block (Review 1):** Das Komma der Werte reicht 0,89 mm unter die Grundlinie. Bei den waagerechten Leisten (EW, MW, L11W, SD, KP, GL, BD-Öffnung) lag es deshalb bis 0,49 mm unter Block bzw. Wand, mit kleinen Überhängen bei Z 1,2. Die Textrahmen sitzen jetzt 1,1 mm statt 0,5 mm hinter der Leistenkante (`pas_schrift_abst_w`), das Komma endet 0,11 mm vor dem Block. Bei L11S reichten die Ziffern bis 0,21 mm unter die Ringe (Ring taucht 0,6 mm in die Leiste). Dort ist die Leiste 0,4 mm breiter (`pas_l11s_leiste_b` = 6,4) und die Schrift 0,4 mm weiter außen: Abstand zum Ring 0,18 mm, Komma 0,11 mm vor der Außenkante.
- **STEP:** Der direkte Export der Baugruppe wird im nicht gespeicherten Design verweigert. Die STEP-Datei entsteht deshalb aus Kopien aller 20 Körper in einer Hilfskomponente `passungsproben`, die nach dem Export wieder entfernt wird (1 Komponente, 20 Körper). Die Körpernamen gehen dabei verloren (`Körper1` … `Körper20`); für die Zuordnung zu den Proben gelten die STL-Dateien bzw. die `.f3d`.
- **STL-Feinheit (Review 2):** Bohrungen werden als einbeschriebene Vielecke exportiert, der flächengleiche Ø liegt dadurch ca. 0,02 mm unter dem Nennmaß. Die Fahrzeugteile werden mit derselben Feinheit exportiert, der Versatz gilt dort genauso und hebt sich auf.

## Entscheidungen in der Umsetzung (nicht im Anforderungsdokument vorgegeben)
- **Kennzeichen** statt ausgeschriebener Namen, damit die Schrift mit 4 mm Höhe auf die Leiste passt: ES, EW, ET, MS, MW, L11S, L11W, L12, L8, SF, SD, KP, GL, BD (Zuordnung in der Tabelle oben).
- **Blinddeckel:** Variiert wird der Deckel (die Öffnung Ø 13,5 hängt an der Freigängigkeit der Kardanwelle, `ma_e1_r`). Fünf einzelne Deckel mit eingraviertem Ø statt einer Leiste, weil ein Presssitz-Deckel nicht an einer Leiste hängen kann. Kennzeichen „BD“ und Nennmaß stehen auf der Öffnung.
- **L12** ohne Beschriftungsleiste: Die Ringe mit 9 mm Wand gehen ineinander über (9 mm Material auch zwischen den Sitzen), die Werte stehen auf der Oberseite vor jedem Sitz. Das spart ca. 3 cm³ gegenüber getrennten Ringen.
- **Wände:** Wo ein Teil mehrere Wände hat, wurde die dünnste verwendet (sie bestimmt Nachgiebigkeit und Rissgefahr), außer bei L12 und SF (Nutzerentscheidungen).
- **Masse:** `pas_sd_h` 7 mm, `pas_gl_rand` 1,4 mm (vorher 1,5, Review 1) und `pas_abstand` 1,5 mm halten die Summe unter 40 g PETG (vorher 40,4 g).
