<h1 align="center">Klangfärg </h1>
<p align="center">An additive + PCM synthesizer plugin compatible with Kawai K5000 patches.<br><sub>by AmateurToolsDSP</sub></p>
<p align="center"><strong>Public ALFA(tm)</strong> &nbsp;&middot;&nbsp; CLAP &middot; Standalone &nbsp;&middot;&nbsp; Linux, Windows, macOS &nbsp;&middot;&nbsp; Tested in REAPER</p>
<p align="center">Unadvertised and Un-hyped since October 2026</p>

You may want to put a limiter after Klangfärg. Some K5000 presets from the internet come out very loud, and I haven't found out why yet.


What's new in 0.3.1

major: Fixed DAW lag with multiple instances, yuck!

Arp page improvements


Roadmap: when I create the custom WAVs then I guess it will be around version 1.0 -- should I do it? Sure.
Additive edit page needs some more thinking. features are there, just ... needs more thinking.


Old ALFA releases are not kept: only the latest one is useful.


What it is


An emulation of the Kawai K5000, rebuilt from measurements of how the real instrument's OS and sound engine behave, then tuned by ear against recordings of the real synth. No ROMs, no transpiled code: there was nothing to transpile. Nobody publishes the dB scales, LFO ranges or rates, so the filters came from trial and error, and the effects are stand-ins that will be revised one at a time. If you are with Kawai I want to hear from you.


PCM sources play from any General MIDI SoundFont you give them, so each user's synth sounds a bit different. The K5000's own custom waves are being recreated by hand, and you can drop in your own (see Files).
Resynthesis turns an audio clip into an additive source or patch. It's primitive and it's where the most research still goes.
Programming a real K5000 over SysEx, like SoundDiver or Ctrlr. Untested, because I no longer own one. It never sends firmware. Back up your banks before trying.
LAWS (under GLOBAL) exposes a lot of the engine's guts for tweaking.
MORF is there, but it's the part I understand least.


Some patches still don't sound right, Creaturz among them. I need a real K5000 to find out why. Working on it.


Getting started


Load presets from the LIBRARY.
Put a General MIDI SoundFont (.sf2) in the soundfonts/ folder (see Files). I recommend GeneralUser GS.
Play. Patch levels vary a lot, so keep the volume within reach.


DEMO doesn't play the K5000 jukebox. It puts the plugin on standby so the K5000 demo MIDI files play it from your DAW. Their silent start holds SysEx that sets up the demo, so use the CLAP version.


Screenshots


<table>
<tr>
<td align="center"><a href="main.jpg"><img src="main.jpg" width="300" alt="Main"></a><br>Main</td>
<td align="center"><a href="library.jpg"><img src="library.jpg" width="300" alt="Library"></a><br>Library</td>
<td align="center"><a href="patch.jpg"><img src="patch.jpg" width="300" alt="Patch"></a><br>Patch</td>
</tr>
<tr>
<td align="center"><a href="source.jpg"><img src="source.jpg" width="300" alt="Source"></a><br>Source</td>
<td align="center"><a href="add_edit.jpg"><img src="add_edit.jpg" width="300" alt="Additive editor"></a><br>Additive editor</td>
<td align="center"><a href="formant_edit.jpg"><img src="formant_edit.jpg" width="300" alt="Formant editor"></a><br>Formant editor</td>
</tr>
<tr>
<td align="center"><a href="effects.jpg"><img src="effects.jpg" width="300" alt="Effects"></a><br>Effects</td>
<td align="center"><a href="arp.jpg"><img src="arp.jpg" width="300" alt="Arpeggiator"></a><br>Arpeggiator</td>
<td align="center"><a href="global.jpg"><img src="global.jpg" width="300" alt="Global"></a><br>Global</td>
</tr>
<tr>
<td align="center"><a href="info.jpg"><img src="info.jpg" width="300" alt="Info"></a><br>Info</td>
<td align="center"><a href="laws.jpg"><img src="laws.jpg" width="300" alt="Laws"></a><br>Laws</td>
<td align="center"><a href="resynth.jpg"><img src="resynth.jpg" width="300" alt="Resynth"></a><br>Resynth</td>
</tr>
</table>


Files





Linux
Windows
macOS




Settings
~/.config/AmateurToolsDSP/Klangfarg/
%APPDATA%\AmateurToolsDSP\Klangfarg\
~/Library/Application Support/AmateurToolsDSP/Klangfarg/


Data
~/.local/share/AmateurToolsDSP/Klangfarg/
%LOCALAPPDATA%\AmateurToolsDSP\Klangfarg\
same as settings




In the data folder:


user/: everything you save: presets, banks, multis, favourites. Resynth patches go to user/presets/resynth/. Source presets go to user/source presets/.
user/custom wavs/: your own PCM waves. A file named <wave number> <name>.wav replaces that K5000 wave. Then press GLOBAL › DISK › RESCAN.
factory/: read-only.
soundfonts/: your .sf2 files.


An older K5000 folder is renamed to Klangfarg on first start.


MIDI it sends


As a synth it sends no MIDI. It only sends in CONTROLLER MODE, which asks for confirmation first, and only to the output your host routes it to.
Edits go out as K5000 SysEx parameter changes to the patch being edited. Nothing is written to the K5000's memory.
SEND PATCH replaces the K5000's edit buffer (after confirmation). Whole-bank send and receive is not active yet. When it is, it will ask first and offer a backup.
Every SysEx message carries Kawai's maker ID and the K5000's model ID, so other synths ignore it. Otherwise it sends only notes, wheels, MIDI thru, and bank select plus program change. It never sends firmware or OS data.


Feedback


Bug reports and comparisons with a real K5000 are very welcome. Please include your host and its version, the patch (attach the .ka1), and what you expected to hear. Contact links are under ABOUT in the plugin and on Patreon. More of my work is at github.com/amateurtools.


License


Copyright © 2026 AmateurToolsDSP. All rights reserved. This public ALFA is free for making music, provided as is without warranty. The source isn't released yet: its license will be announced when it is, so there's no need to clone this repository. Please don't redistribute or modify the binaries without permission.


Klangfärg contains no Kawai ROMs, operating system files or factory data. Presets you load remain subject to their authors' terms.


Third-party components (license texts under ABOUT › VIEW): JUCE 8.0.8 (JUCE license, Starter tier) · CLAP SDK (MIT) · clap-juce-extensions (MIT) · Comic Neue font (SIL OFL 1.1).


Kawai and K5000 are trademarks of Kawai Musical Instruments Manufacturing Co., Ltd. CLAP is a trademark of its respective owners. Klangfärg is an independent project, not affiliated with or endorsed by Kawai. The names only say which instrument it is compatible with.


<p align="center"><sub>Made in Sweden.</sub></p>
