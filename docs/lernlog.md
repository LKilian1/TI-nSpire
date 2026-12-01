# Lernlog

Ein Eintrag pro Sitzung: Was wurde gelernt? Was ist noch offen?
Die nächste Sitzung beginnt mit Wiederholungsfragen aus „Noch offen“.

---

## Sitzung 1 (2026-11-30 bis 2026-12-01): Setup und Hello World

**Phasen:** 0 (Setup) und 1 (Hello World) abgeschlossen.

### Was ich selbst als das Wichtigste mitnehme

- **MMU**: Programme sehen virtuelle Adressen; die MMU übersetzt sie, und nur der Kernel darf die
  Tabellen ändern. Auf dem Nspire laufen Ndless-Programme privilegiert, mit 1:1-Abbildung der Hardware.
- **Build-Kette**: `main.c` → `main.o` → `hello.elf` → `hello.tns` → Rechner.
- Eigentlich alles. Einiges ist noch nicht ganz klar, das kommt mit der Zeit.

### Was wir gemacht und gelernt haben

**Hardware und System**
- Der Rechner startet in Stufen: Boot1 (ROM) → Boot2 (Flash) → OS. Das OS wird beim Start
  aus dem Flash in den RAM kopiert.
- RAM ist flüchtig, Flash nicht. Register sind winzige Speicherstellen *in* einem Chip (CPU oder Peripherie).
- Ndless nutzt eine Sicherheitslücke und lebt im RAM, deshalb ist es nach einem Reset weg.
- OS-Dateien sind ZIP-Archive mit einer Signatur. Deshalb kann man kein eigenes OS aufspielen.
- Ndless braucht pro OS-Version eine Adresstabelle der OS-Funktionen (Syscalls).

**Linux und Werkzeuge**
- `PATH` und Umgebungsvariablen werden vom Eltern- an den Kindprozess vererbt; `.bashrc` wird nur beim
  Start einer Shell gelesen, `source` führt sie in der aktuellen Shell aus.
- Fehlercode **127** = Befehl nicht gefunden. Bei `make`-Kaskaden zählt die **erste** Fehlerzeile.
- Shared Libraries (`.so`) und `ldd`: N-Link brauchte `libssl.so.1.1`.
- Nur ein Programm kann gleichzeitig ein USB-Gerät benutzen (`pgrep`, `pkill`).
- Der Snap von VS Code vererbt seine eigenen GTK-Variablen, deshalb GUI-Programme aus einem normalen Terminal starten.
- Editor (IntelliSense) und Compiler sind zwei Paar Schuhe; bei Widerspruch hat der Compiler recht.

**Vorgehen beim Debuggen**
- Erst das Einfache und Ungefährliche testen (Lesen), dann das Riskante (OS schreiben).
- Erst die simplen Ursachen prüfen: Der Akku war bei 2 %!
- Quellen gegenprüfen: Die Zusammenfassung von ndless.me war falsch, die README im Repo war richtig.
- Fehlermeldungen lügen manchmal („udev rules required“ war in Wahrheit ein zweiter N-Link-Prozess).

**Git**
- Repo lokal anlegen, leeres GitHub-Repo, `remote add`, `push -u`.
- Conventional Commits: `typ: beschreibung`, Englisch, Imperativ, höchstens 50 Zeichen.
- Ein Commit = eine logische Änderung.
- `.gitignore`: Muster pro Zeile, Kommentare nur mit `#` am Zeilenanfang; gilt nur innerhalb des Repos.
- Gepushte Commits nicht umschreiben, sondern einen neuen Commit machen (`fix:`).

### Noch offen (Wiederholungsfragen für die nächste Sitzung)

- Warum läuft `hello.elf` nicht auf dem PC? Was bedeutet „Cross-Compiling“?
- Warum steht `amd64` im Paketnamen, obwohl im PC ein Intel-Prozessor steckt?
- Warum ist es heikel, einen schon gepushten Commit mit `--amend` zu ändern?
- Was ist die Zahl, die `pgrep -a` vor jedem Prozess ausgibt?
- Welches Wort steht in den Bytes `72 65 61 64 79`?

### Ideen aus der Ideenrunde

Siehe `IDEEN.md`. Favorit: **der Nspire als Musikinstrument**, mit dem Pico als USB-MIDI-Brücke.
