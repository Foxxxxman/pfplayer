# PaulaFrame (pfplayer) 0.2.1

ProTracker modules and sound effects for the Amiga, 68000 and up, for your own games and demos.
[Deutsch weiter unten](#deutsch)

**Download: [PaulaFrame-0.2.1.zip](PaulaFrame-0.2.1.zip)**

**Test disk: [PF-Test-0.2.1.zip](PF-Test-0.2.1.zip)**, shows how fast the player is on your Amiga, see [below](#help-with-measuring)

- Offers the calls of ptplayer 6.4: `mt_install`, `mt_init`, `mt_playfx` and so on, with the same registers. A program switches
  by linking another object file.
- Contains no code from ptplayer. It was written from scratch in 68000 assembler, from the public manual and from how the
  finished program behaves.
- Works with and without AmigaOS. Examples in C (vbcc and gcc) and assembler.
- Extras: request numbers for effects, choice of left or right side, lowering the music during important effects, a clean way
  to let effects finish.
- Includes PFPlay, a small module player for Workbench and Shell, and a disk that boots on the A500 and A1200.

The ZIP holds object files, header, documentation and examples. **The source code of the player is not included at the
moment.**

## CPU time

Share of a PAL frame in percent, lower is better.

**Real A4000 with 68060** (Kickstart 47.102, normal Workbench, caches on, 24 December 2026), average of 9 test songs of my own:

| | ptplayer 6.4 | pfplayer 0.2.1 |
|---|---:|---:|
| music only | 0.201 | **0.160** |
| + 12 effects per second | 0.259 | **0.250** |
| + 50 effects per second | 0.335 | **0.284** |
| + 200 effects per second, 50 on each voice | 0.528 | **0.474** |
| + 200 effects per second, automatic voice | **0.440** | 0.502 |
| &nbsp;&nbsp;&nbsp;of these audible, each on a voice of its own | 54 of 200 | **187 of 200** |

The first three rows use the automatic voice. In the last case four effects are requested at the same moment. ptplayer mostly
gives them the same voice, so the last one is heard and more voices stay with the music. pfplayer spreads them over the voices.

**Real A1200 with 68040** (Warp1240 accelerator, AmigaOS 3.2.3, graphics card Workbench, caches on), measured by a forum member with
PF-Test 2 on 25 December 2026, 9 test songs, average and most expensive frame:

| pfplayer 0.2.1 | 25 MHz: average | peak | 50 MHz: average | peak |
|---|---:|---:|---:|---:|
| music only | 0.085 | 0.44 | 0.060 | 0.31 |
| + 12 effects per second | 0.117 | 0.51 | 0.078 | 0.32 |
| + 50 effects per second | 0.198 | 0.44 | 0.137 | 0.28 |
| + 200 effects per second, automatic voice | 0.478 | 0.86 | 0.334 | 0.53 |
| + 200 effects per second, 50 on each voice | 0.394 | 0.65 | 0.293 | 0.44 |


**Emulator** (FS-UAE, original Kickstart ROMs), average of 14 test songs of my own, automatic voice:

| | A500, 68000: ptplayer 6.4 | pfplayer 0.2.1 | A1200 without Fast RAM: ptplayer 6.4 | pfplayer 0.2.1 |
|---|---:|---:|---:|---:|
| music only | 1.74 | **1.08** | 0.90 | **0.59** |
| + 12 effects per second | 2.07 | **1.49** | 1.10 | **0.77** |
| + 50 effects per second | 3.29 | **2.24** | 1.79 | **1.18** |
| + 200 effects per second | 5.63 | **5.16** | 2.95 | **2.53** |

## Help with measuring

I am still missing figures from real machines, above all A500, A600, A1200 and A2000, with and without accelerator.
[PF-Test-0.2.1.zip](PF-Test-0.2.1.zip) holds a small test disk for that:

1. Write `PF_TEST.adf` to a disk or copy it to your Gotek and boot the Amiga from it. Kickstart 1.3 and 512 KB Chip RAM are enough.
2. Wait about 2 minutes and do not press anything. The screen turns green, you hear music and many effects.
3. Take a photo of the table and post it in the forum or as an [issue](https://github.com/Foxxxxman/pfplayer/issues) here, with
   the name of your machine and accelerator.

With a 68040 or 68060 it is better to start `PFTest` from the hard disk, because the data cache usually stays off when you boot
from the disk. The figures are then also written to `PF-Result.txt`.

Update of 25 December 2026: the test (now "PF-Test 2") always measures at the normal frame rate of your Amiga and shows it above
the table, for example 49.9 Hz. If your table shows no frame rate, please download it again.

## Good to know

- This is a pre-1.0 version. Reports from real machines are very welcome: machine, CPU, Kickstart version, and what sounded
  or looked wrong.
- PaulaFrame follows ProTracker. Tremolo (7xy) and vibrato with volume slide (6xy) sound slightly different than with ptplayer.
  If you tuned your song for that, link one of the `ptplayerklang` objects.
- Made with the help of AI (Claude). If you write your program with an AI, give it `include/paulaframe.h` and `REFERENCE.txt`.

## Free for everyone

Use it, sell your game with it, pass it on. You don't have to ask, pay or credit anyone. See [LICENSE.txt](LICENSE.txt).

Built with vasm, vlink and vbcc. Thanks to their authors.

---

## Deutsch

ProTracker-Module und Soundeffekte auf dem Amiga, ab 68000, für eigene Spiele und Demos.

**Herunterladen: [PaulaFrame-0.2.1.zip](PaulaFrame-0.2.1.zip)**, Anleitung in `LIESMICH.txt`, alle Aufrufe in `REFERENZ.txt`.

- Bietet die Aufrufe von ptplayer 6.4 mit denselben Registern. Ein Programm wechselt, indem es eine andere Objektdatei linkt.
- Enthält keinen Code von ptplayer. Der Player ist neu in 68000-Assembler geschrieben, nach dem öffentlichen Handbuch und dem
  Verhalten des fertigen Programms.
- **Messdiskette: [PF-Test-0.2.1.zip](PF-Test-0.2.1.zip)** zeigt, wie schnell der Player auf deinem Amiga ist. `PF_TEST.adf` auf eine
  Diskette oder den Gotek kopieren, damit starten, rund 2 Minuten warten und die Tabelle fotografieren. Mit 68040 oder 68060
  besser `PFTest` von der Festplatte starten. Steht über der Tabelle keine Bildrate (zum Beispiel 49.9 Hz), ist es noch die erste
  Fassung, dann bitte neu herunterladen. Werte von echten Rechnern gern ins Forum oder hier als
  [Issue](https://github.com/Foxxxxman/pfplayer/issues).
- Läuft mit und ohne AmigaOS. Beispiele in C (vbcc und gcc) und Assembler liegen bei.
- Dazu PFPlay, ein kleines Abspielprogramm für Workbench und Shell, und eine Diskette, die auf A500 und A1200 bootet.
- Der Quelltext des Players ist im Moment nicht dabei.
- Noch keine 1.0. Oben stehen Messwerte von einem echten A4000 mit 68060, einem echten A1200 mit 68040
  und aus dem Emulator (A500, A1200). Rückmeldungen von
  anderen echten Rechnern sind sehr willkommen.

**Frei für jedermann:** benutzen, ins eigene Spiel einbauen, verkaufen, weitergeben. Niemand muss fragen, bezahlen oder jemanden
nennen. Der Text steht in [LICENSE.txt](LICENSE.txt).
