# PaulaReaper

A VST3 instrument for Windows and Linux built around Paula, the Amiga's sound chip. It can load a module, recover the instruments it uses, and let you play, change and save them.

It imported 190 of the 213 module formats it was tried with. The Amiga's own formats are played by their original replayers on an emulated Amiga, which shows exactly what they tell the chip. Tracker modules from the PC and other computers are played through Paula as well, on as many chips as they need.

> **Beta:** PaulaReaper is beta software and has bugs. Some modules may not load, and some may play incorrectly.

> **Source code:** this repository holds the release bundles only. The source code will be provided here later.

## Download

Get the latest bundle for your system under [Releases](../../releases):

- `PaulaReaper-<version>-windows-x64.zip`
- `PaulaReaper-<version>-linux-x64.zip`

Each contains the plug-in, the `PaulaReaper Modules` folder, the `mod-to-reaper` tool, and the licence and credits.

## Install

Copy the folders `PaulaReaper.vst3` and `PaulaReaper Modules` to:

- **Windows:** `C:\Program Files\Common Files\VST3`
- **Linux:** `~/.vst3`

Rescan plug-ins in your host. PaulaReaper appears as an instrument by Ridge Lab. It needs a 64-bit host. On Linux the editor needs X11 or XWayland.

## Use a module's instruments

1. Open the **MODULE** tab and click a module. **BROWSE...** opens files from anywhere else. On Windows you can also drop a file on the panel.
2. PaulaReaper plays two minutes of it, which takes about a second, and lists the instruments. Each line shows the note it was mostly heard at and how often it was played. Use the arrows to switch to another song in the file.
3. Click an instrument to load and hear it. **PLAY MODULE** plays the original, for comparison.

A WAV, AIFF or 8SVX file opens the same way, as one instrument.

### Add your own modules

Put them into the folder `PaulaReaper Modules`, next to `PaulaReaper.vst3` in your plug-in folder. They appear in the list within a few seconds, ahead of the bundled ones. Subfolders work too. Updating the plug-in leaves this folder alone.

- **Windows:** `C:\Program Files\Common Files\VST3\PaulaReaper Modules` (Windows asks for administrator rights to write here)
- **Linux:** `~/.vst3/PaulaReaper Modules`

Twenty well-known modules come with the plug-in. The `README.md` in their folder says whose they are.

### Formats

| Played by | Formats |
| --- | --- |
| Original replayers on an emulated Amiga ([UADE](https://gitlab.com/uade-music-player/uade)) | ProTracker and its packers, TFMX, Future Composer, SidMon, SoundMon, Delta Music, JamCracker, Digital Mugician, Sonic Arranger, Musicline, PreTracker, Jochen Hippel, David Whittaker, Rob Hubbard, Ben Daglish, Richard Joseph, Tim Follin, Mark Cooksey, Delitracker custom modules and about 150 more |
| [OpenMPT](https://openmpt.org) and [libxmp](https://github.com/libxmp/libxmp) | MOD, XM, S3M, IT, MPTM, MED and OctaMED, Oktalyzer, DigiBooster Pro, Symphonie, STM, MTM, 669, ULT, FAR, AMF, DMF, DSM, MDL, MT2, PSM, PTM, AMS, GDM, IMF, MO3, UMX and many more |
| [Hively](https://github.com/pete-gordon/hivelytracker) | AHX and HivelyTracker |

Files packed with ZIP, LHA, LZX, gzip, bzip2, xz, PowerPacker, XPK-SQSH, MMCMP or StoneCracker open directly. RAR does not.

Not every file works:

- Some formats keep their samples in a second file, such as `mdat.title` and `smpl.title`. Keep both in one folder. If one is missing, PaulaReaper names it.
- Formats that UADE only knows by name need that name: `dw.title` or `title.dw` for David Whittaker, for example.
- Instruments for an FM chip stay silent, as in some S3M files. Impulse Tracker's filters are left out, because Paula has none.
- Sound Club, PlayerPro, MikMod UNI, Ace Tracker and a few other rare formats are not supported.

### Good to know

The loaded module is stored in your project, with the files beside it that it needs.

Modules from trackers contain their instruments, with names. Most other Amiga formats contain a program instead, so the instruments are worked out from what it does to the chip. The name of each is then a guess at its role, and notes that are cut short can show up as extra entries.

Some replayers mix more voices than Paula has. Channels they mix give no instruments. **PLAY MODULE** plays them.

## Play a module from REAPER

`mod-to-reaper`, next to the plug-in in the download, turns a module into a REAPER project:

```bash
./mod-to-reaper elysium.mod elysium.RPP
```

It writes the whole song, up to where it ends or repeats. `--song 3` takes another song of the file, and `--seconds 60` stops earlier. Install PaulaReaper first, then open the project in REAPER.

The project holds one PaulaReaper in Multi mode for every four channels, with all the samples. Below each are four MIDI tracks, one per voice. Everything that changes within a note is an automation lane: volume, pitch, samples and panning. You can move notes, mute voices or change the samples.

REAPER's render of a ProTracker or FastTracker module came out the same as the module itself in tests. Three things differ in others:

- Channels that the replayer mixes are left out.
- A plug-in holds 256 samples. Replayers that calculate their waveforms can use more, as AHX does, and then rare ones are replaced by similar ones.
- Where a replayer lets a waveform run on instead of restarting it, the notes are guessed from changes in volume and pitch. Notes of the same pitch with no rest between them become one long note. A note after a rest starts its waveform again, where the original let it run on silently, which can change the sound slightly.

## Save a sound

Press **SAVE AS NEW**, type a name and press Enter. The sound appears under **MY SOUNDS**, with its samples. It is an ordinary `.vstpreset` file, so your host's preset browser can open it too:

- **Windows:** `Documents\VST3 Presets\Ridge Lab\PaulaReaper`
- **Linux:** `~/.vst3/presets/Ridge Lab/PaulaReaper`

## The panel

Drag a knob up or down. Hold Shift for fine steps, use the wheel, or right-click for the default. The line under the name shows the full name and value of whatever is under the mouse.

- **Voice 1–4** are Paula's four voices. Each plays one of the instrument's samples. The arrows choose it, and the picture shows its loop and where it is playing.
  - **START** skips the beginning, in steps of 256 bytes like the 9xx command. **HOLD** lets a sample without a loop ring to its end after the key goes up. With **TRACK** off, a voice ignores the keyboard.
  - **ATTACH** uses the chip's own modulation: the voice falls silent, and its sample sets the volume or the period of the next voice.
  - Vibrato, tremolo and the envelope are added by the player, as on the Amiga.
- **Program** is what gives chip music its character: a table that changes sample, pitch or volume on every player tick. Draw in it with the mouse. Click the ruler to set where it repeats from, or right-click the ruler to hold the last step. In the sample program, right-click a step to start its sample at once. In the pitch program, right-click a step to fix its pitch, as in a drum.
- **Play** decides how notes reach the chips:
  - **Stack:** every note gets a whole chip, with all four voices. **PAULAS** sets how many notes can sound.
  - **Poly:** four notes share a chip, all using voice 1's settings.
  - **Multi:** MIDI channels 1 to 4 play voices 1 to 4.
  - **PLAYER** is the number of ticks per second. Most modules use 50. Higher is smoother.
  - **WIDTH** goes from mono to the Amiga's hard left and right. **SPREAD** places notes that sound together in different places.
- **Machine** selects the output filter of an A500 or A1200, or none, the **LED FILTER** and the clock. **PERIODS** on *Paula* tunes in whole clock steps, as the chip does. *Fine* is exact.

The top right shows the output, with a second trace for the right side when it differs, and what each voice of the chip is doing.

One chip with four voices takes about 0.3% of one modern processor core.

## Licence and credits

PaulaReaper is licensed under GPL-2.0-or-later, because it contains UADE. The licence and the full credits (`LICENSE` and `THIRD-PARTY.md`) are in every bundle.

- [UADE](https://gitlab.com/uade-music-player/uade) (modified): GPL-2.0-or-later, its sound core LGPL-2.1-or-later
- The Amiga replayers that come with UADE: licences of their own, listed in `THIRD-PARTY.md`
- [OpenMPT](https://github.com/OpenMPT/openmpt) (modified): BSD-3-Clause
- [libxmp](https://github.com/libxmp/libxmp) 4.7.4 (modified): MIT
- [HivelyTracker](https://github.com/pete-gordon/hivelytracker)'s replayer (modified): BSD-3-Clause
- [VST3 SDK](https://github.com/steinbergmedia/vst3sdk) 3.8.1: MIT
- [stb_truetype](https://github.com/nothings/stb): MIT or public domain
- [DejaVu fonts](https://dejavu-fonts.github.io): Bitstream Vera licence

The bundled modules come from [Modland](https://ftp.modland.com), except `AHX.Cruisin`, which Pink of Abyss wrote as a test tune for UADE. The music belongs to its composers and publishers and is not covered by PaulaReaper's licence.

VST is a registered trademark of Steinberg Media Technologies GmbH.
