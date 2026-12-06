<h1 align="center">Klangfärg</h1>

<p align="center">
An additive and PCM synthesizer plugin compatible with Kawai K5000 patches.<br>
<sub>by AmateurToolsDSP</sub>
</p>

<p align="center">
<strong>Public beta</strong> &nbsp;·&nbsp; CLAP · VST3 · Standalone &nbsp;·&nbsp; Linux and macOS &nbsp;·&nbsp; Tested in REAPER
</p>

---
Important: Some of the presets you may find on the internet are very loud. Until I figure out why, you should put a limiter after Klangfärg. Many of the effects are provisional and will require revision one by one, which will happen in due time. The DEMO button does not play the K5000 jukebox but it places the unit on standby and it will play the K5000 demo midi tracks if placed into your DAW. The beginning of those MIDI files are silent but contain sysex that instructs either the K5000 or Klangfärg to play the demos. VST3 apparently does not work with incoming sysex though, so use the CLAP plugin to do this. I might discontinue vst in future versions for this reason.
---

<h1 align="center">Note about Public Beta</h1>

<p align="center">
I used to own the original synth. I do not now. However, one of the most important features of Klangfärg is that it can be used to program the real unit via sysex. This needs to be tested. It does not flash the OS or anything like that, it strictly sends sysex control messages like SoundDiver or Midiquest or Ctrlr. but you want to back up your banks on your real K5000 if you haven't already.
  
Ever wonder how it would be if you could create a preset on your hardware K5000 from an audio clip? Now you can, and this feature itself has its own evolutionary trajectory and it has begun.

I'm hoping that Klangfärg, in the right sound designer's hands, can be used to create new presets for a classic synth that had more potential than it was ever fully able to realize due to its complexity and difficulty.
</p>

## About

<p align="center">
Klangfärg is an emulation that closely matches the behavior of the original Kawai K5000. It was rebuilt from measurements of how the real instrument's operating system and sound engine behave. It was then tuned by ear and by comparison against recordings of the real synth, so that K5000 patches sound and respond as they do on the hardware. Not transpiled or anything like that because there's no existing dsp out there anyway. There isn't even a reliable way to know things like decibel scales, actual ranges of parameters even if you know all the parameter bytes. The filters are all a result of trial and error. The effects are stand-ins. 
</p>

Some patches do not yet sound right, Creaturz among them. 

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
