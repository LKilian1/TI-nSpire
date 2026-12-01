# Ideen

Gesammelt in den Ideenrunden am Ende jeder Phase.
Status: 💭 Idee · 🔨 in Arbeit · ✅ umgesetzt

## 💭 Nspire als Musikinstrument (Leo, Phase 1)

Der Rechner wird zum Keyboard: Die Tasten spielen Noten, ein angeschlossener
Raspberry Pi oder Pico erzeugt den Klang.

- Nspire liest Tasten direkt aus dem Keypad-Controller, auch mehrere gleichzeitig (Akkorde)
- Schickt Noten-Ereignisse per UART an einen Mikrocontroller
- Variante: Pico meldet sich am PC als USB-MIDI-Gerät, dann funktioniert jedes Musikprogramm
- Display zeigt Klaviatur bzw. gespielte Noten

Benötigt: Phase 3 (Keypad), 4 (Timer), 5 (Grafik), 6 (UART). Ein Kandidat für Phase 7.

## 💭 Step-Sequencer / Drumcomputer (Phase 1)

16-Schritte-Raster auf dem Farbdisplay, mit den Pfeiltasten editieren, läuft im Takt.
Passt zur Musik-Idee, und das Timing lässt sich mit dem SP804-Timer lernen.

## 💭 Mini-Oszilloskop (Phase 1)

Pico misst eine Spannung per ADC und schickt die Werte per UART, der Nspire zeichnet die Kurve live.

## 💭 Tastatur-Visualisierer (Phase 1)

Zeigt live an, welche Tasten gedrückt sind. Erster Baustein für das Musikinstrument. Passt zu Phase 3.
