# PaulaFrame (pfplayer) 0.3.0

ProTracker modules and sound effects for the Amiga, 68000 and up, for your own games and demos.
[Deutsch weiter unten](#deutsch)

**Download: [PaulaFrame-0.3.0.zip](PaulaFrame-0.3.0.zip)**

**Test disk: [PF-Test-0.2.4.zip](PF-Test-0.2.4.zip)**, shows how fast the player is on your Amiga, see [below](#help-with-measuring)

**Hear the effect mixer: [PF-Mix-0.3.0.zip](PF-Mix-0.3.0.zip)**, for disk and hard disk, see [below](#new-in-030-the-effect-mixer)

- Offers the calls of ptplayer 6.4: `mt_install`, `mt_init`, `mt_playfx` and so on, with the same registers. A program switches
  by linking another object file.
- Contains no code from ptplayer. It was written from scratch in 68000 assembler, from the public manual and from how the
  finished program behaves.
- Works with and without AmigaOS. Examples in C (vbcc and gcc) and assembler.
- Extras: request numbers for effects, choice of left or right side, lowering the music during important effects, a clean way
  to let effects finish.
- Effect mixer (new, optional): up to four sound effects at once on one voice.
- Includes PFPlay, a small module player for Workbench and Shell, and a disk that boots on the A500 and A1200.

The ZIP holds object files, header, documentation and examples. **The source code of the player is not included at the
moment.**

## New in 0.3.0: the effect mixer

Up to four sound effects play at once on one Paula voice. They are started with the same calls as before.

Without the mixer each effect needs a voice of its own. When much is going on, the music loses several voices or the effects cut
each other off. In PF-Mix, with about 8 effects per second, 63 of 92 effects did not sound to their end (emulator). With the mixer
all 92 did, and mixed effects never take more than one voice from the music.

What it costs, average share of a PAL frame in percent, music and effects together:

| | music only | effects as before | mixed, 11 kHz | mixed, 22 kHz |
|---|---:|---:|---:|---:|
| A4000 with 68060, real | 0.29 | 0.38 | 0.71 | 1.12 |
| A1200 with 68040, 50 MHz, real | 0.11 | 0.15 | 0.51 | 0.80 |
| A1200 with 68040, 25 MHz, real | 0.17 | 0.26 | 0.79 | 1.20 |
| A1200, 68020, without Fast RAM, emulator | 1.09 | 1.50 | 3.15 | 4.01 |
| A500, 68000, emulator | 2.10 | 3.05 | 6.60 | 8.60 |

- Mixed effects are a little quieter because they share one voice. Fewer effects at once or quieter music make up for it.
- All mixed effects come from the same side.
- The sounds are converted once while loading, on an A500 in about 0.7 seconds per second of sound (11 kHz).
- Converted sounds can live in Fast RAM. The mixer itself only needs 1 KB of Chip RAM, or 2 KB at 22 kHz.
- The mixer is in two extra object files, `paulaframe_mixer.o` and `paulaframe_os_mixer.o`, with an example in `mixer.c`. If you do
  not need it, there is nothing to update: the other twelve object files are the same as in 0.2.4.

[PF-Mix-0.3.0.zip](PF-Mix-0.3.0.zip) lets you hear the difference and measures it on your Amiga. Double-click `PFMix`, or boot from
`PF_MIX.adf` (Kickstart 1.3, 1 MB of memory).

### Using the mixer

The mixer mixes sound effects with each other, not with the music. While an effect plays on its voice, the music is silent there.
The other three voices are not touched.

- **Off by default.** Without a call to `pf_mixer` everything works as before. The other object files do not contain the mixer.
- **On:** `pf_mixer(CUSTOM, ring, -1, 4);` with 1024 bytes of Chip RAM for `ring`, up to 4 effects at once, 11 kHz. A game can check
  the CPU at the start and leave this call out on slow machines. A voice from 0 to 3 instead of -1 always uses this voice.
- **Off again:** `pf_mixer(CUSTOM, 0, 0, 0);`
- **For each effect:** only effects converted with `pf_prepare` are mixed. All others play on a voice of their own. Converted effects
  are silent without the mixer, so keep the original as well if your game should support both.
- **Loop and effects on one voice:** `pf_prepare(&engine, room, 1);` and `mt_loopfx(CUSTOM, &engine);`. The loop takes one of the
  four places. Give it a higher priority than the other effects, otherwise a new effect can replace it when all places are taken.
- **Volume:** with 4 places each effect has a quarter of the loudness of a voice, with 2 places half. Set the volume higher before
  `pf_prepare`, up to 255.

CPU time is only needed while a mixed effect plays, with a loop as long as it runs. All details are in `REFERENCE.txt`.

If your Amiga has a network or sound card, please replace 0.2.1. Since 0.2.3 the driver of such a card gets its interrupt (6)
while the player owns the hardware, before that the program could stand still.

## CPU time

Share of a PAL frame in percent, lower is better.

**Real A4000 with 68060** (Kickstart 47.102, normal Workbench, caches on, 24 December 2026), average of 9 test songs
made for PaulaFrame:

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

Version 0.2.4 ran on the same A4000 with PF-Test on 26 December 2026: 0.2 to 0.5 % on average, 0.73 % in the most expensive frame,
186 of 200 effects on a voice of their own, the same as 0.2.3. PF-Test measures in another way, so please do not compare these
figures with the table above.

**Real A1200 with 68040** (Warp1240 accelerator, AmigaOS 3.2.3, graphics card Workbench, caches on), measured by a forum member with
PF-Test 2 on 25 December 2026, 9 test songs, average and most expensive frame:

| pfplayer 0.2.1 | 25 MHz: average | peak | 50 MHz: average | peak |
|---|---:|---:|---:|---:|
| music only | 0.085 | 0.44 | 0.060 | 0.31 |
| + 12 effects per second | 0.117 | 0.51 | 0.078 | 0.32 |
| + 50 effects per second | 0.198 | 0.44 | 0.137 | 0.28 |
| + 200 effects per second, automatic voice | 0.478 | 0.86 | 0.334 | 0.53 |
| + 200 effects per second, 50 on each voice | 0.394 | 0.65 | 0.293 | 0.44 |

**Emulator** (FS-UAE, original Kickstart ROMs), the same 9 test songs, average and most expensive frame:

| A500, 68000 | ptplayer 6.4: average | peak | pfplayer 0.2.4: average | peak |
|---|---:|---:|---:|---:|
| music only | 1.629 | 6.35 | **0.983** | **5.22** |
| + 12 effects per second | 1.959 | 7.13 | **1.375** | **6.23** |
| + 50 effects per second | 3.162 | 6.93 | **2.140** | **5.22** |
| + 200 effects per second, automatic voice | 5.347 | **8.24** | **4.683** | 8.31 |
| + 200 effects per second, 50 on each voice | 4.511 | **6.31** | **4.077** | 6.33 |

| A1200, 68020, without Fast RAM | ptplayer 6.4: average | peak | pfplayer 0.2.4: average | peak |
|---|---:|---:|---:|---:|
| music only | 0.858 | 3.22 | **0.557** | **2.74** |
| + 12 effects per second | 1.046 | 3.85 | **0.764** | **2.83** |
| + 50 effects per second | 1.758 | 3.72 | **1.258** | **2.99** |
| + 200 effects per second, automatic voice | 2.820 | **4.42** | **2.446** | 4.57 |
| + 200 effects per second, 50 on each voice | 2.291 | **3.20** | **2.155** | 3.35 |

In these two tables the average is lower in every line. The most expensive single frame is lower up to 50 effects per second. With
200 effects per second it is about the same on the A500 and slightly higher on the A1200.

## Help with measuring

Figures from real machines are still needed, above all A500, A600, A1200 and A2000, with and without accelerator.
[PF-Test-0.2.4.zip](PF-Test-0.2.4.zip) holds a small test disk for that:

1. Write `PF_TEST.adf` to a disk or copy it to your Gotek and boot the Amiga from it. Kickstart 1.3 and 512 KB Chip RAM are enough.
2. Wait about 2 minutes and do not press anything. The screen turns green, nine boxes show the progress,
   and you hear music and many effects.
3. Take a photo of the table and post it in the forum or as an [issue](https://github.com/Foxxxxman/pfplayer/issues) here, with
   the name of your machine and accelerator.

With a 68040 or 68060 it is better to start `PFTest` from the hard disk, because the data cache usually stays off when you boot
from the disk. The figures are then also written to `PF-Result.txt`.

The test always measures at the normal frame rate of your Amiga and shows it above the table, for example 49.9 Hz.
`PF-Test-0.2.1.zip` is the same file under its old name, so that older links keep working.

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

**Herunterladen: [PaulaFrame-0.3.0.zip](PaulaFrame-0.3.0.zip)**, Anleitung in `LIESMICH.txt`, alle Aufrufe in `REFERENZ.txt`.

- Bietet die Aufrufe von ptplayer 6.4 mit denselben Registern. Ein Programm wechselt, indem es eine andere Objektdatei linkt.
- Enthält keinen Code von ptplayer. Der Player ist neu in 68000-Assembler geschrieben, nach dem öffentlichen Handbuch und dem
  Verhalten des fertigen Programms.
- **Messdiskette: [PF-Test-0.2.4.zip](PF-Test-0.2.4.zip)** zeigt, wie schnell der Player auf deinem Amiga ist. `PF_TEST.adf` auf eine
  Diskette oder den Gotek kopieren, damit starten, rund 2 Minuten warten und die Tabelle fotografieren. Mit 68040 oder 68060
  besser `PFTest` von der Festplatte starten. Werte von echten Rechnern gern ins Forum oder hier als
  [Issue](https://github.com/Foxxxxman/pfplayer/issues).
- Läuft mit und ohne AmigaOS. Beispiele in C (vbcc und gcc) und Assembler liegen bei.
- Dazu PFPlay, ein kleines Abspielprogramm für Workbench und Shell, und eine Diskette, die auf A500 und A1200 bootet.
- **Neu in 0.3.0: Effektmischer.** Bis zu vier Soundeffekte klingen zugleich auf einer Stimme, gestartet mit denselben Aufrufen
  wie bisher. In PF-Mix mit rund 8 Effekten je Sekunde klangen ohne Mischer 63 von 92 Effekten nicht bis zum Ende, mit Mischer
  alle 92 (Emulator). Das kostet Rechenzeit, im Mittel zusammen mit der Musik: echter A4000 mit 68060 0,7 statt 0,4 %, A1200 3,1
  statt 1,5 %, A500 6,6 statt 3,1 % (beide Emulator, 11 kHz). Gemischte Effekte sind etwas leiser und kommen alle von derselben
  Seite. Umgerechnete Klänge dürfen im Fast-RAM liegen, der Mischer selbst braucht nur 1 KB Chip-RAM, bei 22 kHz 2 KB.
  Der Mischer steckt in zwei zusätzlichen Objektdateien, die übrigen zwölf sind seit 0.2.4 unverändert.
- **Mischer benutzen:** Er mischt Effekte untereinander, nicht mit der Musik. Solange ein Effekt auf seiner Stimme klingt, schweigt
  die Musik dort, die anderen drei Stimmen bleiben unberührt. Ohne Aufruf ist er aus. Einschalten mit
  `pf_mixer(CUSTOM, ring, -1, 4);` (`ring`: 1024 Byte Chip-RAM), ausschalten mit `pf_mixer(CUSTOM, 0, 0, 0);`. Gemischt werden nur
  Effekte, die mit `pf_prepare` umgerechnet sind, und ohne Mischer bleiben diese stumm. Auch eine Schleife passt dazu:
  `pf_prepare(&motor, platz, 1);` und `mt_loopfx(CUSTOM, &motor);`. Sie braucht eine höhere Priorität als die übrigen Effekte, sonst
  kann ein neuer Effekt sie verdrängen. Alles Weitere steht in `REFERENZ.txt`.
- **Hörprobe: [PF-Mix-0.3.0.zip](PF-Mix-0.3.0.zip)** macht den Unterschied hörbar und misst ihn. `PFMix` doppelt anklicken oder mit
  `PF_MIX.adf` starten (Kickstart 1.3, 1 MB Speicher).
- Mit einer Netzwerk- oder Soundkarte bitte 0.2.1 ersetzen (seit 0.2.3 bekommt ihr Treiber Interrupt 6 weiter).
- Der Quelltext des Players ist im Moment nicht dabei.
- Noch keine 1.0. Oben stehen Messwerte von einem echten A4000 mit 68060, einem echten A1200 mit 68040
  und aus dem Emulator (A500, A1200). Rückmeldungen von
  anderen echten Rechnern sind sehr willkommen.

**Frei für jedermann:** benutzen, ins eigene Spiel einbauen, verkaufen, weitergeben. Niemand muss fragen, bezahlen oder jemanden
nennen. Der Text steht in [LICENSE.txt](LICENSE.txt).
