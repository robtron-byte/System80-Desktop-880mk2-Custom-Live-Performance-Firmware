# Test-Checkliste 880 Perform (eine Seite)

Erst die Grundfunktionen, dann die neuen Funktionen. Was nicht klappt, bitte mit Nummer melden.
Rückweg jederzeit: [Original-Firmware aufspielen](UPDATE-ANLEITUNG.md#wenn-etwas-schiefgeht).

## A. Grundfunktionen (vor allem anderen)
- [ ] A1 Nach dem Update sind deine Patterns noch da (einige Patterns in verschiedenen Banks anhören).
- [ ] A2 START/STOP und Tempo-Regler funktionieren wie gewohnt, alle Patterns laufen in 16teln (Pre-Scale fest).
- [ ] A3 Sync: MIDI Master (MIDI-Clock raus), MIDI Slave, DIN-Sync Master/Slave – so wie du es nutzt.
- [ ] A4 Shuffle (SHIFT + Step 1–6) und Variation A/AB/B (SHIFT + BASIC-VAR).
- [ ] A5 Aus- und wieder einschalten: letztes Pattern/Bank wird wieder geladen.
- [ ] A6 Neue Firmware aktiv: MODE schaltet MANUAL PLAY → 1st PART → MANUAL PLAY (ohne 2nd PART).

## B. EDIT
- [ ] B1 Steps setzen/löschen, Accent, Instrument wählen (Tom/Conga umschalten) – auch bei gestopptem Sequencer (wird 1 s später gespeichert).
- [ ] B2 TAP-Einspielen landet auf dem erwarteten Step (knapp davor und knapp danach probieren), auch im gerade spielenden anderen Part.
- [ ] B3 CLEAR klicken löscht nur das Instrument und nur im aktuellen Part, CLEAR zweimal das ganze Pattern.
- [ ] B4 Länge: CLEAR + Step. SHIFT + MODE: 2nd PART ist eine Kopie, ohne Änderung wieder raus = weg. Mit Änderung: MODE schaltet danach PERFORM → 1st → 2nd → PERFORM.
- [ ] B5 Ratchet: Step halten + TAP (1×–4×), Odds: Step halten + SHIFT – hörbar richtig? Zwei Steps gleichzeitig halten + TAP/SHIFT ändert beide. Nur halten zeigt beide Werte im Wechsel. In der Step-Reihe flackern solche Steps einmal pro Sekunde: 1× = Odds, 2× = Ratchet, 3× = beides.
- [ ] B6 SHIFT + CLEAR kopiert Variation A nach B. PRE-SCALE-LEDs zählen beim Abspielen 1–2–3–4.
- [ ] B7 Änderungen sind nach Pattern-Wechsel und nach Aus/Ein gespeichert.

## C. Wechsel und Patterns
- [ ] C1 MODE mehrfach während des Spielens: Pattern und Takt ändern sich **nicht**.
- [ ] C2 BASIC-VAR klicken, Step 1–12: Pattern wechselt am Pattern-Ende.
- [ ] C3 BASIC-VAR halten + Step: Bank wechselt.
- [ ] C4 I/F-VAR + TAP (Reload) bringt das Pattern auf den Stand beim Auswählen, in EDIT und PERFORM. SHIFT + TAP schaltet die Aufnahme ein/aus; dabei blinken A/B bei I/F-VAR abwechselnd im Beat.

## D. PERFORM
- [ ] D1 Instrument 2–12 muten sofort, Instrument 1 hebt alles auf, CLEAR + Instrument = Solo.
- [ ] D2 Instrument-Tasten muten in A und B; nur A + STEPS SETZEN wählt Instrumente. I/F-VAR klicken → B: Step 2–12 spielen BD…CH, gehalten als 16tel-Wirbel im Takt; Step 1 halten = Accent; Pad 4–6 starten als Congas; SHIFT + Instrument-Taste 4–8 schaltet das jeweilige Pad um (Conga-LED an/aus); Step 13–16 = Mute-Szenen (siehe D6); gespeicherte leuchten, leere sind dunkel. SHIFT + TAP (Aufnahme an) und Pads spielen: Schläge landen im Pattern. Zurück auf A (MUTE): SHIFT klicken → Steps setzen.
- [ ] D3 Step-Loop: ein Step gehalten wiederholt 16tel, mehrere laufen nacheinander, Loslassen läuft nahtlos weiter.
- [ ] D4 TAP spielt ein Fill (Fill-Pattern 13–16 vorher in EDIT gewählt/programmiert; beim Bearbeiten blinkt dessen Step).
- [ ] D5 Pattern-Kette: Pattern halten + zweites drücken.
- [ ] M1 MIDI (Kanal passend einstellen): Noten 0–15 und GM-Noten (z. B. 36 = BD, 38 = SD, 42 = CH) spielen bei Stop und bei laufendem Sequencer im Takt; Velocity > 64 = Accent; bei Aufnahme landen sie im Pattern.
- [ ] M2 CC 20–30 mutet/entmutet (Tom + Conga zusammen), CC 31 hebt alle auf, CC 40–50 Solo an/aus, CC 60 Fill, CC 61–64 Szenen, CC 65 Reload.
- [ ] M3 MIDI-Monitor am MIDI-Out: Mute/Solo am Gerät ändern → CC 20–30 / 40–50 kommen einmal; CC 119 senden → alle 22 CCs kommen; MIDI-Clock bleibt dabei stabil.
- [ ] M4 Als MIDI-Slave: Continue vom Master startet die 880.
- [ ] D6 Mute-Szenen wechseln sofort beim Drücken (auch nach Aus/Ein). Leere Szene drücken schaltet alle Mutes aus und bleibt dunkel; leere Szene halten + muten speichert (leuchtet dann); belegte halten + muten ändert sie; CLEAR + Szene löscht.
- [ ] D7 Kopieren (SHIFT + Quelle, SHIFT + Ziel) und Löschen (CLEAR + Pattern 2×).
- [ ] D8 Toms/Congas pro Pad über SHIFT + Instrument-Taste 4–8 umschalten, LED zeigt es, Aufnahme nimmt die eingestellte Stimme.
- [ ] D9 Aufnahme (I/F-VAR + TAP): Einspielen landet auf dem richtigen 16tel, kein Doppelschlag.
- [ ] D10 Abspielrichtung: I/F-VAR + Step 13–16.

## E. Sonstiges
- [ ] E1 TRIGGER OUT 1 = Low Tom, OUT 2 = Low Conga, gemutet = stumm.
- [ ] E2 MIDI-Noten von außen lösen Sounds aus (Sequencer gestoppt), Program Change wechselt Pattern.
- [ ] E3 Eine Stunde laufen lassen mit Pattern-Wechseln: keine Aussetzer, kein Neustart.
