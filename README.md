Klangfärg: An additive and PCM synthesizer plugin compatible with Kawai K5000 patches, by AmateurToolsDSP.

Recent fixes in 0.2.3:

Init Patch button,
Fixed effects algo1,
Drag and drop swap effects,
movable gui keyboard and keyzones follow,
Removed redundant effects internals,
Tuning up of the effects,
Highlight missing PCMs,
Merge Multi and Single under Patch tab,
Perform page tweaks,
Removed internal clip before main output (bug),

Under construction:
Resynthesis page - turn any audio file into a compatible (but primitive) additive source or patch

No need to clone this repo yet: the source is being organized, so forgive me in advance.
Don't hesitate to tell me about bugs.
If you own a real K5000 and want to help improve this project, please get in touch.

TLDR: start finding presets, find a good .sf2 General MIDI soundfont.
I recommend this one: https://github.com/mrbumpy409/GeneralUser-GS/blob/main/GeneralUser-GS.sf2
Some patches are quiet, some are loud, get ready to use the volume slider.
I'm trying to design it so you don't need a book to figure out how it works, and there's some way to go before then.

This is on the way to being good and usable, and it is in public beta because it can use opinions.

Klangfärg is an emulation that closely matches the behavior of the original K5000. It was rebuilt from measurements of how the real instrument's operating system and sound engine behave, and tuned by ear and by comparison against recordings of the real synth, so that K5000 patches sound and respond the way they do on the hardware. Some patches do not sound the same as the original, such as Creaturz, so please bear with me as I find out why.

Status: public beta. Linux and OSX only for now (CLAP, VST3 and Standalone). Tested in REAPER.

Screenshots

Click a thumbnail to see it full size.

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
  <tr>
    <td align="center"><a href="laws.jpg"><img src="laws.jpg" width="300" alt="Laws"></a><br>Laws</td>
    <td align="center"><a href="info.jpg"><img src="info.jpg" width="300" alt="info"></a><br>info</td>
    <td></td>
  </tr>
</table>

What you need to know first


Klangfärg contains no ROMs and nothing proprietary from Kawai™. It is written from the ground up.
You need to bring your own presets, or make your own if you're brave. The K5000 is one of the most complex synthesizers ever made (up to six sources per patch, 128 harmonics per additive source with their own envelopes, a formant filter, morphing, multi mode, and more), and owners of the real thing know what that means. Even describing the scope of this project is dizzying.
Presets and banks in Kawai's own formats (.ka1, .kaa, .kba, .kca and SysEx dumps) load and save unchanged.


Warning: early beta


This software is provided as is, without warranty of any kind. You use it at your own risk, and the author is not liable for any damage or data loss that results from using it.


Controlling a real K5000 has not been tested on real hardware yet. If you use Klangfärg to edit your synth, back up all of its banks first.


What it is


Klangfärg plays K5000-style sounds: up to six sources per patch, each either a 64-harmonic additive voice or a PCM wave, with the formant filter, morphing, envelopes, LFOs, arpeggiator, effects and multi mode you know from the original.


It is a high-level emulation. It is not a chip or ROM emulation, and it needs no Kawai ROMs, OS files or factory data.


Features


Use it as a synth on its own, in your DAW or as a standalone application.
Use it as an editor and controller for a real K5000: edits are sent as SysEx.
Loads and saves Kawai's own formats (.ka1, .kaa, .kba, .kca and SysEx dumps) without changing them.
Additive editor for harmonics, harmonic envelopes and the formant filter.
Source, filter, amplifier, pitch and LFO editing, arpeggiator, effects, multi mode and a preset library.
A companion effects plugin, Klangfärg FX, with the K5000 effect algorithms.


Setting it up (Linux)


Install the plugin. Copy the files to your plugin folders:

Klangfarg.clap to ~/.clap/
Klangfarg.vst3 to ~/.vst3/
or run the Standalone application directly, which needs no installation.


Rescan in your host. In REAPER: Options > Preferences > Plug-ins > VST (or CLAP) > Re-scan. Add Klangfärg to a track as an instrument and arm the track for MIDI input.
Load a patch. Open the LIBRARY page, or use LOAD / SAVE on the PATCH page, and pick a .ka1 patch or a .kaa / .kba bank. Without a MIDI keyboard you can play from the on-screen keyboard, or from the computer keyboard (A W S E D F T G Y H U J K).
PCM sources need a SoundFont. Additive sources need nothing extra, but PCM sources play their waves from a SoundFont. Use GLOBAL > DISK > LOAD SOUNDFONT to choose one (a General MIDI SoundFont such as GeneralUser GS works), or drop .sf2 files in the soundfonts folder inside the data folder below and press RESCAN. Klangfärg's own generated waves live in k5k_custom.sf2 in the same data folder.


Where your files live


Klangfärg keeps its files in one folder per purpose:


Settings: ~/.config/AmateurToolsDSP/Klangfarg/
Data: ~/.local/share/AmateurToolsDSP/Klangfarg/

user/ holds your presets, banks, multis, favorites.txt, and everything you save from the plugin. Resynth patches are saved under user/presets/resynth/.
user/custom wavs/ holds your own PCM waves: name a file <wave number> <name>.wav and it replaces that K5000 PCM wave (press GLOBAL > DISK > RESCAN).
user/source presets/ holds source presets saved from the SOURCES page.
factory/ is read-only.
soundfonts/ is where .sf2 files go.




If you used an earlier version that kept these files in a K5000 folder, Klangfärg moves that folder to Klangfarg the first time it starts.


What it sends to your MIDI gear


As a synth (the normal mode), Klangfärg sends no MIDI at all.
It only sends MIDI in CONTROLLER MODE, and only to the MIDI output you route it to in your host. Turning CONTROLLER MODE on asks for confirmation first.
Edits are sent as Kawai K5000 SysEx parameter changes. They change only the patch being edited on the K5000; nothing is stored in its memory.
SEND PATCH replaces the patch being edited on the K5000 with the one on the panel. It asks for confirmation first.
Sending and receiving whole banks is not active yet in this beta. When it is, sending a bank will replace that bank in the K5000's memory, and it will ask for confirmation and offer to receive a backup first.
Every SysEx message carries Kawai's maker ID and the K5000's model ID. Synths from other makers, and other Kawai models, ignore them.
Besides SysEx it sends only ordinary MIDI: notes, wheels, MIDI thru from your host, and bank select plus program change when you pick a patch. On any other synth those can only play notes or switch patches; they cannot change its memory.
It never sends firmware or operating system data.


Reporting bugs


Bug reports are very welcome, and so are comparisons with a real K5000. Please say which host and version you use, which patch it happens with (attach the .ka1 if you can), and what you expected to hear. Support and contact links are in the ABOUT window inside the plugin.


License


Copyright © 2026 AmateurToolsDSP. All rights reserved.


This public beta is provided free of charge for making music, and as is, without warranty of any kind (see the warning above). The source code has not been released yet; its license will be announced when it is published. Until then, please do not redistribute the plugin binaries or modify them without permission.


Klangfärg contains no Kawai ROMs, operating system files or factory data. Presets you load are yours and remain subject to their own authors' terms.


Third-party components


Each license text can be read in the plugin: ABOUT > VIEW.


JUCE 8.0.8 (JUCE license, Starter tier)
CLAP SDK (MIT)
clap-juce-extensions (MIT)
VST3 SDK (Steinberg VST3 license)
Comic Neue font (SIL Open Font License 1.1)


Trademarks


Kawai and K5000 are trademarks of Kawai Musical Instruments Manufacturing Co., Ltd. VST is a trademark of Steinberg Media Technologies GmbH. CLAP is a trademark of its respective owners. Klangfärg is an independent project by AmateurToolsDSP and is not affiliated with, endorsed by, or sponsored by Kawai or Steinberg. The names are used only to say which instrument the plugin is compatible with. One important note: The font is used is Comic Neue: https://fonts.google.com/specimen/Comic%20Neue


Made in Sweden.
