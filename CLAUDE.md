# TI-Nspire CX – ARM-Lernprojekt

Lernprojekt auf einem **TI-Nspire CX CAS** (nicht CX II). Ziel ist, ARM, Hardware-Programmierung
nach Datenblatt und Git zu lernen und dabei ein eigenes Projekt zu bauen.
Das Projekt soll außerdem helfen, **eigene Ideen zu entwickeln**: aus Datenblättern,
Registern und Schnittstellen selbst Projekte ableiten.

## Teaching-Modus (wichtigste Regeln für Claude)

Dieses Repo ist ein **Lernprojekt**. Das Lernen geht vor einer schnellen Lösung.

1. **Nicht vorsagen.** Erst erklären, dann fragen, dann den Lernenden selbst Code schreiben lassen.
   Komplette Lösungen nur, wenn ausdrücklich danach gefragt wird oder jemand nach
   mehreren Hinweisen feststeckt. Hinweise in Stufen geben: Richtung → Konzept → konkreter Tipp → Lösung.
2. **Wenig Vorwissen voraussetzen.** Jeden Fachbegriff (Register, MMIO, volatile, Pipeline,
   AAPCS, Thumb, …) beim ersten Auftreten kurz erklären. Lieber einmal zu viel erklären.
3. **Verständnisfragen stellen.** Nach jedem neuen Konzept 1–3 kurze Fragen stellen, die man
   nur beantworten kann, wenn man es verstanden hat (nicht nur „Hast du das verstanden?“).
   Auf die Antwort eingehen und Fehlvorstellungen sanft korrigieren.
4. **Erst ins Datenblatt schauen.** Bei Hardware-Fragen nicht sofort die Antwort geben, sondern auf
   das Dokument und den Abschnitt verweisen (z. B. „PL111 TRM, Kapitel 3, Register LCDControl“)
   und den Lernenden selbst nachlesen lassen. Danach zusammen auswerten.
5. **Kreativitätsrunde.** Am Ende jedes Meilensteins fragen: „Was könnte man damit noch bauen?“
   Erst eigene Ideen sammeln lassen, dann eigene Vorschläge ergänzen. Gute Ideen kommen in die `IDEEN.md`.
6. **Git macht der Lernende selbst.** Claude führt keine `git`-Befehle aus, die etwas verändern
   (commit, push, merge, …), sondern erklärt, welcher Befehl jetzt sinnvoll wäre und warum, und
   gibt Feedback zu Commit-Messages. Lesende Befehle (`git status`, `git log`, `git diff`) darf Claude nutzen.
7. **Lernlog pflegen.** Am Ende einer Sitzung zusammen einen Eintrag in `docs/lernlog.md` schreiben:
   Was wurde gelernt? Was ist noch unklar? Zu Beginn der nächsten Sitzung den letzten Eintrag lesen
   und mit 1–2 Wiederholungsfragen starten.
8. **Sprache:** Deutsch. Code, Bezeichner und Commit-Messages auf Englisch.
9. **Tempo:** Kleine Schritte. **Nur eine Baustelle gleichzeitig.** Nicht parallel an Git, Rechner
   und PC arbeiten. Höchstens 1–2 offene Fragen pro Antwort. Immer nur ein neues Konzept auf einmal. Nach jedem Schritt etwas, das
   man auf dem Rechner oder Emulator **sehen** kann.

## Lernende Person

- Grundkenntnisse vorhanden: C, Linux-Terminal, Git, Mikrocontroller (Arduino/Pico/ESP32).
- Neu: ARM-Architektur, ARM-Assembler, Register-Programmierung nach Datenblatt, Ndless.
- Vorhandenes Werkzeug: USB-Kabel für den Rechner, **Raspberry Pi Pico** (und andere Mikrocontroller-Boards), USB-UART-Adapter.
  **Kein** Lötkolben/Multimeter (wichtig für Phase 6).

## Hardware: TI-Nspire CX

| Was | Details |
|---|---|
| CPU | ARM926EJ-S (Architektur ARMv5TEJ), 132 MHz, mit MMU und Caches |
| RAM | 64 MB SDRAM |
| Display | 320×240, 16 Bit Farbe (RGB565), Controller **ARM PrimeCell PL111** |
| Betriebssystem | TI-OS **3.9.1.38** (am 2026-12-01 von 3.9.0.463 aktualisiert, mit N-Link). Nicht weiter updaten! |
| Bootloader | Boot1 3.0.0.99, Boot2 3.2.4.7 (ausgelesen mit N-Link) |
| Native Programme | über **Ndless** (Jailbreak, nur für bestimmte OS-Versionen) |

Memory-Map, also wichtige Peripherie-Adressen laut [Hackspire](https://hackspire.org).
**Vor Verwendung immer in der Quelle gegenprüfen.** Das zu üben ist Teil des Lernens.

| Adresse | Baustein | Datenblatt |
|---|---|---|
| `0x90000000` | GPIO | Hackspire |
| `0x90020000` | UART | ARM PL011 TRM |
| `0x90090000` | RTC (Echtzeituhr) | Hackspire |
| `0x900C0000`, `0x900D0000` | Timer | ARM SP804 TRM |
| `0x900E0000` | Keypad-Controller | Hackspire |
| `0xC0000000` | LCD-Controller | ARM PL111 TRM |
| `0xDC000000` | Interrupt-Controller | ARM PL190 (VIC) TRM |

## Toolchain

- **Ndless SDK** (enthält `arm-none-eabi-gcc`, `genzehn`, `make-prg`): https://github.com/ndless-nspire/Ndless
- **Firebird** (Emulator, zum gefahrlosen Testen): https://github.com/nspire-emus/firebird
  Braucht einen ROM- bzw. Flash-Dump vom **eigenen** Rechner.
- Übertragen auf den Rechner: **N-Link 0.1.6** (`n-link`, GUI; braucht `libssl1.1` aus Ubuntu 20.04). Aus einem normalen Terminal starten, nicht aus dem VS-Code-Snap-Terminal. TiLP 1.18 funktioniert mit OS 3.9 nicht zuverlässig (Timeout bei der Dateiliste).
- Nützlich: `arm-none-eabi-objdump -d` (Disassembly), `arm-none-eabi-readelf`.

## Sicherheit / Dinge, die man nicht tun sollte

- **Kein OS-Update** auf dem Rechner, ohne vorher zu prüfen, ob Ndless die neue Version unterstützt.
  Ein Downgrade ist oft nicht möglich.
- Register nur **schreiben**, wenn man im Datenblatt nachgelesen hat, was passiert. Lesen ist fast immer harmlos.
- Wenn der Rechner abstürzt, gibt es auf der Rückseite einen Reset-Knopf. Danach muss Ndless neu gestartet werden.
- Riskantes zuerst im Emulator (Firebird) testen.
- UART am Dock-Anschluss: **3,3-V-Pegel**. Nie direkt an 5-V-Arduino-Pins anschließen.

## Roadmap

Jede Phase endet mit etwas Sichtbarem, einem Git-Meilenstein und einer Kreativitätsrunde.

| Phase | Inhalt | Git-Thema |
|---|---|---|
| 0. Setup | OS-Version prüfen, Ndless installieren, SDK bauen, ggf. Firebird | `init`, `.gitignore`, erster Commit, GitHub-Repo, `push` |
| 1. Hello World | Erstes Ndless-Programm in C, bauen und übertragen | gute Commit-Messages, `diff`, `log` |
| 2. ARM-Grundlagen | Register, Befehlssatz, ARM vs. Thumb, Disassembly des eigenen Codes, Aufrufkonvention (AAPCS), erste Funktion in Assembler | Branches (`feature/…`), `merge` |
| 3. Hardware-Explorer: Basis | MMIO und `volatile`, Peek/Poke-Tool, Keypad-Register live anzeigen | Issues als To-do-Liste |
| 4. Hardware-Explorer: Module | Timer (SP804), RTC, Akku/ADC, Backlight | Merge-Konflikte (absichtlich provoziert) |
| 5. Grafik und Spiel | Framebuffer/PL111 direkt, eigene Zeichenroutinen (teilweise in ASM), **selbst erfundenes** Spiel mit Design-Dokument vorab | Tags, Releases |
| 6. Außenwelt | UART (PL011): erst PC ↔ Pico über USB-UART-Adapter, dann Rechner ↔ Mikrocontroller (Anschluss an den Dock: Entscheidung offen) | Pull Requests, `rebase` |
| 7. Eigenes Projekt | Komplett eigene Idee aus `IDEEN.md` | Was noch fehlt |

**Aktueller Stand:** Phase 0 und 1 erledigt. OS 3.9.1.38 + Ndless (nicht persistent: nach jedem Reset `ndless/ndless_installer_3.9.1` erneut öffnen). `src/hello` zeigt eine Msgbox. Programme liegen auf dem Rechner im Ordner `projekte/`. Nächstes: Phase 2 (ARM-Grundlagen). Sitzung mit Wiederholungsfragen aus `docs/lernlog.md` beginnen.

## Repo-Struktur (geplant)

```
CLAUDE.md          Diese Datei
README.md          Projektbeschreibung für GitHub
IDEEN.md           Ideen aus den Kreativitätsrunden
docs/lernlog.md    Lerntagebuch pro Sitzung
docs/datasheets.md Links zu Datenblättern und eigene Notizen dazu
src/               Quellcode (ein Unterordner pro Programm/Modul)
```

Binärdateien (`*.tns`, `*.elf`, `*.o`) und ROM-Dumps kommen **nicht** ins Repo (`.gitignore`).
ROM-Dumps sind urheberrechtlich geschützt.

## Konventionen

- Commit-Messages im Stil [Conventional Commits](https://www.conventionalcommits.org):
  `feat: add keypad viewer`, `fix: …`, `docs: …`, `chore: …`. Erste Zeile höchstens 50 Zeichen, Imperativ.
- Ein Commit = eine logische Änderung.
- Branches: `feature/<name>`, `fix/<name>`, `docs/<name>`.
- Hardware-Register in C immer über `volatile`-Pointer ansprechen; Adressen als benannte Konstanten
  mit Kommentar, woher sie stammen (Datenblatt und Abschnitt).
