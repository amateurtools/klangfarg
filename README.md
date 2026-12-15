14 December update: We've been in contact with Snupps at https://www.youtube.com/@snuppssynthchannel and since he uses Windows, a Windows build is coming a.s.a.p. Snupps is notable for his works with the K5000 on Youtube.

13 December 2026: what's going on:

Working on Phaser effect: the LFO of it was sine, didn't like that so changed to tri. The phaser was making a peak and I like notch, so switched to a 'Small Stone' type. Not released yet but it's better. Working on Chorus because it sounded too much like a phaser like a lot of cheap bad choruses do. I've made it more lush and am continuing to lushify it. These effects should be released as 'guitar pedal' type effects which will be alacarte later. Thanks for your enthusiasm and generosity, I'm in a new tax bracket now that half the world's population have subscribed to my Patreon.

"BREAKING NEWS: News Wire 9 December 2026:

Investors were jostled by AmateurTools' sudden announcement that Klangfärg is being reclassified as Alfa, not Beta, as previously promised. Critics have called the move 'amateurish' and the privately traded company who reportedly has more than a million subscribers on Patreon, has the duty of holding the CEO to account. Some calls have been made for the CEO's resignation in the wake of the scandal which is now being called 'Betagate' but there has been no official comment from AmateurTools on the matter."

<h1 align="center">Klangfärg</h1>
<p align="center">An additive and PCM synthesizer plugin compatible with Kawai K5000 patches.<br><sub>by AmateurToolsDSP</sub></p>
<p align="center"><strong>Public ALFA(tm)</strong> &nbsp;&middot;&nbsp; CLAP &middot; VST3 &middot; Standalone &nbsp;&middot;&nbsp; Linux and macOS &nbsp;&middot;&nbsp; Tested in REAPER</p>

---

**Important:** Some of the presets you may find on the internet are very loud. Until I figure out why, put a limiter after Klangfärg. Many of the effects are pro-visional and will require re-vision one by one, which will happen in due time.

The **DEMO** button does not play the K5000 jukebox, but it places the unit on standby and plays the K5000 demo MIDI tracks if placed into your DAW. The beginning of those MIDI files is silent, but contains SysEx that instructs either the K5000 or Klangfärg to play the demos. VST3 apparently does not work with incoming SysEx, though, so use the CLAP plugin to do this. I might discontinue VST3 in future versions for this reason.

---

<h2 align="center">Note about Public Alfa™</h2>

<p align="center">I useta own the original synth. I don't now (waiting till I get rich and famous again.) However, one of the most important features of Klangfärg is that it can be used to program the real unit via SysEx. This needs to be tested. It does not flash the OS or anything that could conceivably brick your K5000 or some other synth downwind; it strictly sends SysEx control messages pre-appended with the manufacturer's byte like SoundDiver, MidiQuest, or Ctrlr—though you should back up your banks on your real K5000 if you haven't already if you try to write a bank directly to your hardware over MIDI which is still untested so tread lightly. Ever wonder how it would be if you could create a preset on your hardware K5000 from an audio clip? Now you can, and the Resynthesis feature itself has its own evolutionary trajectory and has begun. There's lots and lots of approaches to resynthesizing stuff even with 64 band additive each with 4 or so envelope points and deserves more research and trials. I'm hoping that Klangfärg, in the right sound designer's hands, can be used to create new presets for a classic synth that had more potential than it was ever fully able to realize due to its complexity and difficulty.</p>

## About

Klangfärg is an emulation that closely matches the behavior of the original Kawai K5000. It was rebuilt from measurements of how the real instrument's operating system and sound engine behave. It was then tuned by ear and by comparison against recordings of the real synth, so that K5000 patches sound and respond as they do on the hardware. Not transpiled or anything like that because there's no existing dsp out there anyway. There isn't even a reliable way to know things like dB scales, LFO ranges, rates of this and that, actual ranges of parameters even if you know all the parameter bytes. The filters are all a result of trial and error. The effects are stand-ins and the unknowns far outweigh the knowns. Hey, I figured out how to get most of the PCMs by reading the last page of the manual and being like "Hey this part looks like General MIDI, let's put a soundfont player in this so every user can use any soundfont they want which means each user's synth will sound different" but there's still lots of custom PCMs that I have to actually compose without knowing their peak level, RMS or length. You do have a way of creating your own custom waveforms as well. Man, this needs a manual. Um, the 'morf' function is kind of there, I tried, but it's the one thing I don't understand so I haven't dumbed it down for myself with a stupid easy interface yet. Hopefully that's proof that this is being developed by a human and not just slippity slop.

Some patches do not yet sound right, Creaturz among them. I've tried and tried to figure out why but I need a real K5000. If someone in Göteborg lets me borrow one that would be nice -- could it be you? And in Global there's an extensive custom laws page that can be used to adjust a whole lot of the guts of the thing.

## Getting Started

1. Load some presets from the Library.
2. Find a good General MIDI SoundFont (`.sf2`) for the PCM sources and place it in the `soundfonts/` folder (see [Files](#where-klangfärg-keeps-its-files)). I recommend [GeneralUser GS](https://github.com/mrbumpy409/GeneralUser-GS/blob/main/GeneralUser-GS.sf2).
3. Play. Patch levels vary from quiet to loud, so keep the volume slider within reach.

## Screenshots

Click a thumbnail to view it at full size.

<table>
<tr>
<td align="center"><a href="main.jpg"><img src="main.jpg" width="300" alt="Main"></a><br>Main</td>
<td align="center"><a href="patch.jpg"><img src="patch.jpg" width="300" alt="Patch"></a><br>Patch</td>
<td align="center"><a href="add_edit.jpg"><img src="add_edit.jpg" width="300" alt="Additive editor"></a><br>Additive editor</td>
</tr>
<tr>
<td align="center"><a href="formant_edit.jpg"><img src="formant_edit.jpg" width="300" alt="Formant editor"></a><br>Formant editor</td>
<td align="center"><a href="library.jpg"><img src="library.jpg" width="300" alt="Library"></a><br>Library</td>
<td align="center"><a href="resynth.jpg"><img src="resynth.jpg" width="300" alt="Resynth"></a><br>Resynth</td>
</tr>
<tr>
<td align="center"><a href="arp.jpg"><img src="arp.jpg" width="300" alt="Arpeggiator"></a><br>Arpeggiator</td>
<td align="center"><a href="effects.jpg"><img src="effects.jpg" width="300" alt="Effects"></a><br>Effects</td>
<td align="center"><a href="global.jpg"><img src="global.jpg" width="300" alt="Global"></a><br>Global</td>
</tr>
</table>

---

## What's New in 0.2.3

- Init Patch button
- Effects Algorithm 1 routing fixed
- Drag and drop to swap effects
- Movable on-screen keyboard, with key zones that follow it
- Redundant effects internals removed
- Effects tuning
- Missing PCM waves are highlighted
- Multi and Single merged under the Patch tab
- Perform page refinements
- Fixed an internal clip before the main output

## In Development

**Resynthesis page.** Turn any audio file into a compatible, if primitive, additive source or patch.

---

## Where Klangfärg Keeps Its Files

Files are kept in one folder per purpose:

| Purpose  | Location                                      |
|----------|-----------------------------------------------|
| Settings | `~/.config/AmateurToolsDSP/Klangfarg/`        |
| Data     | `~/.local/share/AmateurToolsDSP/Klangfarg/`   |

Inside the data folder:

- **`user/`**: your presets, banks, multis, `favorites.txt`, and everything else you save from the plugin. Resynth patches are saved under `user/presets/resynth/`.
- **`user/custom wavs/`**: your own PCM waves. Name a file `<wave number> <name>.wav` and it replaces that K5000 PCM wave. Then press **GLOBAL › DISK › RESCAN**.
- **`user/source presets/`**: source presets saved from the SOURCES page.
- **`factory/`**: read-only.
- **`soundfonts/`**: place your `.sf2` files here.

> If you used an earlier version that kept these files in a `K5000` folder, Klangfärg moves that folder to `Klangfarg` the first time it starts.

---

## What It Sends to Your MIDI Gear

- **As a synth (the normal mode), Klangfärg sends no MIDI at all.**
- It sends MIDI only in **CONTROLLER MODE**, and only to the MIDI output you route it to in your host. Turning CONTROLLER MODE on asks for confirmation first.
- **Edits** are sent as Kawai K5000 SysEx parameter changes. They change only the patch being edited on the K5000; nothing is stored in its memory.
- **SEND PATCH** replaces the patch being edited on the K5000 with the one on the panel. It asks for confirmation first.
- **Whole-bank send and receive** is not active in this . When it is, sending a bank will replace that bank in the K5000's memory, and it will ask for confirmation and offer to receive a backup first.
- Every SysEx message carries Kawai's maker ID and the K5000's model ID. Synths from other makers, and other Kawai models, ignore them.
- Besides SysEx, it sends only ordinary MIDI: notes, wheels, MIDI thru from your host, and bank select plus program change when you pick a patch. On any other synth these can only play notes or switch patches; they cannot change its memory.
- It never sends firmware or operating system data.

---

## Feedback and Bug Reports

This project is in public 'ALFA' (sic) because it benefits from outside opinions. Bug reports are very welcome, and so are comparisons with a real K5000. Please include:

- which host and version you use
- which patch it happens with (attach the `.ka1` if you can)
- what you expected to hear

Support and contact links are in the **ABOUT** window inside the plugin, and on the project's Patreon: <https://www.patreon.com/c/amateurtools>. More of my work is at [github.com/amateurtools](https://github.com/amateurtools).

If you own a real K5000 and would like to help improve the emulation, please get in touch.

---

## License

Copyright © 2026 AmateurToolsDSP. All rights reserved.

This public ALFA is provided free of charge for making music, and *as is*, without warranty of any kind. The source code has not been released yet; its license will be announced when it is published. There is no need to clone the repository yet, as the source is still being organized. Until it is released, please do not redistribute the plugin binaries or modify them without permission.

Klangfärg contains no Kawai ROMs, operating system files or factory data. Presets you load are yours and remain subject to their own authors' terms.

## Third-Party Components

Each license text can be read in the plugin under **ABOUT › VIEW**.

| Component              | License                                        |
|------------------------|------------------------------------------------|
| JUCE 8.0.8             | JUCE license (Starter tier)                    |
| CLAP SDK               | MIT                                            |
| clap-juce-extensions   | MIT                                            |
| VST3 SDK               | Steinberg VST3 license                         |
| [Comic Neue](https://fonts.google.com/specimen/Comic%20Neue) (font) | SIL Open Font License 1.1 |

## Trademarks

Kawai and K5000 are trademarks of Kawai Musical Instruments Manufacturing Co., Ltd. VST is a trademark of Steinberg Media Technologies GmbH. CLAP is a trademark of its respective owners.

Klangfärg is an independent project by AmateurToolsDSP and is not affiliated with, endorsed by, or sponsored by Kawai or Steinberg. The names are used only to say which instrument the plugin is compatible with.

---

<p align="center"><sub>Made in Sweden.</sub></p>
