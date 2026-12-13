# Anforderungen: Passungsproben

- **Kürzel:** PAS
- **Domäne:** Mechanik
- **Status:** umgesetzt
- **Stand:** 2026-12-13

## Zweck
Mehrere Passungen der Druckteile sind in allen Baugruppen nur **vorläufig** angenommen. Laut Doku sollen sie „per Probedruck eingestellt“ werden. Kleine Probeleisten legen diese Werte für den Drucker des Nutzers fest, in PETG (Testteile) und Prusament PC (fertige Teile). So werden Hinterachse, Grundplatte, Mittelantrieb und Vorderachse nur einmal gedruckt. Die Proben selbst sind keine Fahrzeugteile.

## Schnittstellen
| Zu | Art | Beschreibung |
|---|---|---|
| Grundplatte, Hinterachse, Vorderachse, Karosseriehalter | Parameter | Gewindeeinsatz M3 kurz (Pos. 30): `akku_einsatz_d`/`_t`, `ha_einsatz_d`/`_t`, `va_einsatz_d`/`_t`, `kr_einsatz_d`/`_t` (alle Ø 4 × 6, vorläufig) |
| Grundplatte, Hinterachse, Vorderachse, Karosseriehalter | Parameter | Durchgangsbohrung M3: `gp_bohrung`, `ha_bohrung`, `va_bohrung` (3,2), Karosseriehalter 3,4 |
| Hinterachse | Parameter | Lagersitze 5x11x4 und 8x12x3,5 (Pos. 14): `ha_lager_spiel` 0,1 (auch `ha_e2h_spiel`) |
| Hinterachse, Vorderachse | Parameter | Querlenkerstift ISO 2338 Ø 3: `ha_stift_spiel_bock`/`va_stift_spiel_bock` 0,1 (Stift fest im Bock); Querlenkerrohr Ø 3,2 (drehend) |
| Vorderachse | Parameter | `va_lager_spiel` 0,1 (Lagersitze 5x11x4 und 5x8x2,5, Pos. 15); Kingpin-Bund Ø 4: `va_kp_spiel` 0,1 |
| Mittelantrieb | Parameter | Gleitspiel Sockel im Fenster `ma_spiel` 0,3 je Seite; Presssitz Blinddeckel in der E1-Öffnung (Ø 13,5) |

## Anforderungen
| ID | Priorität | Anforderung | Abnahmekriterium |
|---|---|---|---|
| MECH-PAS-001 | MUSS | Je Passung eine eigene Probeleiste mit **5 Stufen**. Die Stufen liegen um den vorläufigen Wert (Standard: vorläufig −0,2 … +0,2 mm in 0,1-mm-Schritten). Ausnahme sind einseitig begrenzte Werte, z. B. Gleitspiel 0,1 … 0,5. Ausnahme Einsatztiefe: 0,2-mm-Schritte (5,6 … 6,4), siehe Entscheidungen. | Stufen im Modell gemessen und in einer Tabelle je Leiste dokumentiert |
| MECH-PAS-002 | MUSS | Abgedeckte Passungen: Gewindeeinsatz M3 (Bohrung Ø und Tiefe), M3-Durchgang (3,0 … 3,4), Lagersitz 5x11, 8x12 und 5x8 (Außenring), Stift Ø 3 fest (Bock) und drehend (Querlenkerrohr), Kingpin-Bund Ø 4, Gleitspiel Sockel/Fenster, Presssitz Blinddeckel | Jede Passung aus der Tabelle „Schnittstellen“ hat eine Leiste |
| MECH-PAS-003 | MUSS | Jede Bohrung wird in der **Druckausrichtung der echten Teile** geprüft. Kommen in den Teilen beide Lagen vor (Achse senkrecht zum Bett und in der Schichtebene), gibt es beide. Das gilt mindestens für den Gewindeeinsatz und die Lagersitze. | Ausrichtung je Leiste mit den Teilen abgeglichen und dokumentiert |
| MECH-PAS-004 | MUSS | Die Wand um die Bohrung entspricht der Wand am echten Teil (z. B. 2 mm um Lagersitze, 1,2 mm um Einsätze). Die Steifigkeit beeinflusst Press- und Einpresssitze. Ausnahmen siehe Entscheidungen 2026-12-13 (Lagersitz 8x12: 9 mm, Stift fest: 3 mm). | Wandstärken im Modell gemessen |
| MECH-PAS-005 | MUSS | Jede Stufe ist **dauerhaft beschriftet** mit ihrem Maß, das Teil mit der Passung. Die Schrift ist mit 0,4-mm-Düse lesbar. | Screenshot; Schrifthöhe ≥ 4 mm, Tiefe ≥ 0,4 mm |
| MECH-PAS-006 | MUSS | Druckbar ohne Stützen, auf dem Bett liegend. Jede Leiste lässt sich einzeln nachdrucken. Alle Proben zusammen brauchen pro Material ≤ 40 g (geändert 2026-12-13, vorher 25 g, siehe Entscheidungen). | Überhänge ≤ 45° oder Brücken ≤ 10 mm; Masse aus dem Volumen |
| MECH-PAS-007 | MUSS | Gegenstücke, die es nicht als Zukaufteil gibt, werden mitgedruckt: Sockel-Ausschnitt mit Fenster für das Gleitspiel, Blinddeckel-Stufen für die E1-Öffnung | Gegenstücke im Modell und als STL vorhanden |
| MECH-PAS-008 | MUSS | Alle Stufen und Maße sind parametrisch (Nennmaß, Startwert, Schrittweite, Wand). Die Nennmaße referenzieren die Werte der Baugruppen bzw. stehen mit Quelle im Kommentar. | Parameterliste; Änderung eines Nennmaßes baut fehlerfrei neu auf |
| MECH-PAS-009 | MUSS | **Prüfanleitung** in `docs/passungsproben.md`: was mit welchem Gegenstück geprüft wird, Kriterium je Passung (z. B. Lager mit Daumen einpressbar und sitzt fest; Stift im Querlenker dreht frei ohne Spiel), Ergebnistabelle zum Eintragen für PETG und PC | Dokument vorhanden, deckt alle Leisten ab |
| MECH-PAS-010 | MUSS | Auch ohne Zukaufteile ist ein Teil der Prüfungen möglich: M3-Bohrung mit Schrauben aus dem Bausatz, Gleitspiel und Blinddeckel mit den gedruckten Gegenstücken, Messung der Bohrungen mit dem Messschieber. Die Anleitung trennt „jetzt prüfbar“ und „nach Lieferung“. | Abschnitte in der Prüfanleitung |
| MECH-PAS-011 | SOLL | Gesamte Druckzeit je Material ≤ 2 h (0,2-mm-Schicht) | Schätzung des Slicers oder aus dem Volumen, dokumentiert |
| MECH-PAS-012 | MUSS | Stückliste und STL nach der Konvention: `print/stl/passungsprobe-<passung>.stl` | Einträge in `bom/stueckliste.csv` |

## Entscheidungen (vom Nutzer)
- 2026-12-13: **Freigabe** der Anforderungen zur Umsetzung, mit Speichern des Fusion-Designs und Export nach `cad/` und `print/`.
- 2026-12-13: Proben in **PETG und Prusament PC**, dieselben STL (Grund: Testteile in PETG, fertige Teile in PC).
- 2026-12-13: **Kleine Leiste je Passung** mit 5 Stufen und eingeprägten Werten, statt einer Sammelplatte (Grund: einzeln nachdruckbar, wenig Material).
- 2026-12-13: Umfang: **Hinterachse und Grundplatte, Mittelantrieb, Vorderachse/Lenkung**.
- 2026-12-13 (nach Durchlauf 1, Rückfrage der Umsetzung): **Lagersitz 8x12 mit der echten Wand ≥ 9 mm** wie im Getriebegehäuse, weil eine dünne Probe beim Einpressen ca. 2-mal so stark nachgibt und einen zu strammen Wert liefert. Dafür **Massegrenze MECH-PAS-006 von 25 g auf ≤ 40 g je Material** (geschätzt 38 g PETG / 36,5 g PC).
- 2026-12-13: **Stift fest (Querlenkerbock): Probe mit 3 mm Wand** (Bock ca. 6,45 mm, nur zur Einsatzbohrung 1,45 mm); ähnlich steif wie der Bock.
- 2026-12-13: **Einsatztiefe in 0,2-mm-Schritten** (5,6 … 6,4), weil bei 0,2-mm-Schichten Tiefen in 0,1-mm-Schritten paarweise gleich ausfallen; als Parameter einstellbar.
- 2026-12-13: Zukaufteile (Einsätze, Lager, Stifte) sind noch **nicht da**. Proben werden jetzt gedruckt, die Prüfung mit Zukaufteilen folgt nach Lieferung.

## Annahmen (abgeleitet, noch nicht bestätigt)
- Eigenes Fusion-Design „open-rc-car-passungsproben“, nicht vom Skelett abgeleitet (die Proben haben keine Fahrzeuglage). Nennmaße als Kopie mit Quelle im Kommentar.
- Stufenweite 0,1 mm reicht. Liegt das Optimum am Rand, wird die Leiste mit verschobenem Startwert nachgedruckt (Parameter).
- Die Proben werden mit denselben Slicer-Einstellungen wie die Teile gedruckt (Schicht 0,2 mm, Düse 0,4 mm). Die Einstellungen werden in der Ergebnistabelle notiert.
- Die gefundenen Werte werden **nicht in diesem PR** in die Baugruppen übernommen. Das geschieht in den Folge-PRs je Baugruppe (z. B. Vorderachse Fassung 2), sobald die Ergebnisse vorliegen.
- Gleitspiel: Ein gerader Steg mit dem Querschnitt des Sockels in einer Nut genügt. Die Rundung des Sockels ändert das Spiel nicht.

## Offene Punkte
- (keine, die die Umsetzung blockieren)

## Nachweis
Umsetzung 2026-12-13, Einzelheiten in `docs/passungsproben.md`. Gemessen im Fusion-Modell (Prüfskript über die Zylinderflächen, `pointContainment`) und an den STL.

| ID | Status | Nachweis |
|---|---|---|
| MECH-PAS-001 | ✅ erfüllt | 14 Leisten mit je 5 Stufen, gemessen und je Leiste tabelliert (`docs/passungsproben.md`, Ergebnis). Standard ±0,2 in 0,1-Schritten um den vorläufigen Wert, z. B. ES Ø 3,8…4,2, L11S Ø 10,9…11,3, L12 Ø 11,9…12,3, BD Ø 13,3…13,7. Einseitig: GL Spiel 0,1…0,5 je Seite (Fenster 6,19…6,99 bei Steg 6,0; nach Review 1 Fensterboden Z 1,4 und Decken Z 7,6…8,4 auf Schichtgrenzen, damit jede Stufe beim Slicen eindeutig bleibt). Einsatztiefe ET 5,6…6,4 in 0,2-Schritten (Entscheidung 2026-12-13) |
| MECH-PAS-002 | ✅ erfüllt | Jede Passung aus „Schnittstellen“ hat eine Leiste: Einsatz Ø (ES, EW), Einsatz Tiefe (ET), M3-Durchgang 3,0…3,4 (MS, MW), Lager 5x11 (L11S, L11W), 8x12 (L12), 5x8 (L8), Stift fest (SF), Stift drehend (SD), Kingpin (KP), Gleitspiel (GL), Blinddeckel (BD) |
| MECH-PAS-003 | ✅ erfüllt | Abgleich mit den Druckhinweisen aller Baugruppen (Tabelle „Druckausrichtung und Wand“). Beide Lagen bei Einsatz (ES/ET senkrecht, EW waagerecht), M3 (MS, MW) und Lager 5x11 (L11S, L11W). Nur eine Lage im echten Teil: 8x12, 5x8, Stift fest senkrecht; Stift drehend, Kingpin waagerecht; GL-Wand und BD-Öffnung stehend |
| MECH-PAS-004 | ✅ erfüllt | Wände gemessen: Einsatz 1,20; M3 1,20; L11S 2,50; L11W 2,00; L12 9,00 (auch zwischen den Sitzen); L8 2,00 (L12, L11S, L8 bettseitig auf 0,4 mm Höhe um die Fase 0,4 × 45° dünner, Review 1); SF 3,00; SD 1,90; KP 1,95; GL-Wand 4,00, Sockel 4,00; BD-Wand 1,50, Deckel 1,50. Jeweils die dünnste Wand des echten Teils, Ausnahmen L12 und SF laut Entscheidungen |
| MECH-PAS-005 | ✅ erfüllt | Werte und Kennzeichen eingraviert (Screenshots `docs/images/passungsproben-*.png`). Texthöhe gemessen: Ziffern und Großbuchstaben 4,0–4,1 mm (Textrahmen 4 mm, mit Komma-Unterlänge 4,9 mm), Tiefe 0,5 mm (MW 0,4 mm, siehe `docs/passungsproben.md`). Arial fett. Nach Review 1 liegt die Schrift ganz in der Leiste (Komma nicht mehr unter Block/Wand, Prüfskript ohne Überhangflächen). Die Werte hängen als Ausdruck an den Parametern |
| MECH-PAS-006 | ✅ erfüllt | Ohne Stützen: Brücken ≤ 10 mm (GL-Fenster 10,0; E1-Öffnung 9,5; L11W 8,0), sonst keine Überhänge > 45° (Prüfskript: außer den 5 GL-Fensterdecken keine ebenen Flächen mit Normale −Z über dem Bett). Jede Leiste als eigene STL. Masse aus dem STL-Volumen 30,65 cm³: **38,9 g PETG / 37,4 g PC** ≤ 40 g. Alle 16 STL mannigfaltig |
| MECH-PAS-007 | ✅ erfüllt | Gegenstücke im Modell und als STL: `passungsprobe-gleitspiel-sockel.stl` (Sockel-Ausschnitt 8 × 6 × 4) zur Fensterleiste `passungsprobe-gleitspiel.stl`, `passungsprobe-blinddeckel.stl` (5 Deckel) zur Öffnung `passungsprobe-blinddeckel-oeffnung.stl` |
| MECH-PAS-008 | ✅ erfüllt | Parameter `pas_<k>_nenn/_start/_schritt/_wand/_d1…5` mit Quelle im Kommentar (Liste in `docs/passungsproben.md`). Parametertest: 5 Nennmaße und die Lagerfase gleichzeitig geändert, Zeitleiste (243 Elemente) ohne Fehler, Texte folgen, zurückgesetzt wie vorher |
| MECH-PAS-009 | ✅ erfüllt | Prüfanleitung in `docs/passungsproben.md`: Gegenstück und Kriterium je Leiste, Ergebnistabelle für PETG und PC samt Slicer-Einstellungen |
| MECH-PAS-010 | ✅ erfüllt | Abschnitte „Jetzt prüfbar“ (Messschieber/Bohrerschäfte, M3 mit Bausatzschrauben, Gleitspiel, Blinddeckel, Vorprüfung mit Bohrerschäften) und „Nach Lieferung“ (Einsätze, Lager, Stift, Kingpin) |
| MECH-PAS-011 | 🔧 am Prototyp prüfen | Schätzung aus dem Volumen: 30,7 cm³ bei ca. 5–6 mm³/s → ca. 1,5–1,75 h je Material (≤ 2 h). Die Slicer-Schätzung trägt der Nutzer vor dem Druck in die Ergebnistabelle ein |
| MECH-PAS-012 | ✅ erfüllt | 16 STL `print/stl/passungsprobe-<passung>.stl` und 16 Zeilen in `bom/stueckliste.csv` (Pos. 92–107) |

**Offen:** Das Fusion-Design ist nicht in der Cloud gespeichert. Der MCP-Server lehnt das erste Speichern eines neuen Designs ab („must be saved by the user first“). Der Nutzer speichert es einmal als „open-rc-car-passungsproben“ im Projekt „open-rc-car“. Der vollständige Stand liegt in `cad/fusion/passungsproben.f3d`.
