# Klangfärg

An additive and PCM synthesizer plugin compatible with Kawai K5000 patches, by AmateurToolsDSP.

Status: public beta. Linux only for now. Tested in REAPER.

## What it is

Klangfärg plays K5000-style sounds: up to six sources per patch, each either a 64-harmonic additive voice or a PCM wave, with the formant filter, morphing, envelopes, LFOs, arpeggiator, effects and multi mode you know from the original.

It is a high-level emulation. It was rebuilt from measurements of how the original instrument's operating system behaves. It is not a chip or ROM emulation, and it needs no Kawai ROMs, OS files or factory data.

## Features

- Use it as a synth on its own, in your DAW or as a standalone application.
- Use it as an editor and controller for a real K5000: edits are sent as SysEx.
- Loads and saves Kawai's own formats (.ka1, .kaa, .kba, .kca and SysEx dumps) without changing them.
- Additive editor for harmonics, harmonic envelopes and the formant filter.
- A separate effects plugin with the K5000 effects, for use on any track.

## Formats

- CLAP
- VST3
- Standalone

## Installing

1. Download the latest release from the Releases page.
2. Copy the `.clap` file to `~/.clap/`.
3. Copy the `.vst3` folder to `~/.vst3/`.
4. Optionally, put the standalone program anywhere you like.
5. Rescan plugins in your host.

## Before you play: load a SoundFont

Most PCM waves play from a General MIDI SoundFont (.sf2) of your choice. One is not included. A free option is GeneralUser GS.

Load it in the plugin under GLOBAL > PCM samples > LOAD..., or from the About screen (click the logo in the top-left corner). Additive sources, and the waves the plugin generates itself, play without one.

## Patches

No factory patches are included. Load your own .ka1, .kaa, .kba or .kca files, or receive patches from a K5000 over MIDI.

## Your files

- Settings: `~/.config/AmateurToolsDSP/K5000/`
- Source presets, favourites and custom waves: `~/.local/share/AmateurToolsDSP/K5000/user/`

## Known limitations

- This is a beta. Expect bugs, and keep copies of patches you care about.
- Some PCM waves are approximations of the originals, and some are not available yet.
- Only Linux builds are available at the moment.

## Feedback

Please report bugs and suggestions on the Issues page of this repository. Include the line you get from COPY INFO on the About screen, your host and what you did.

## Support

Klangfärg is made by one person. If it is useful to you, you can support its development on Patreon:
https://www.patreon.com/c/amateurtools

## License

Klangfärg is free to download and use. © 2026 AmateurToolsDSP. All rights reserved. Please do not redistribute the files; link to this repository instead.

Third-party software:

- JUCE, used under the JUCE licence (Starter tier)
- CLAP SDK, MIT licence
- clap-juce-extensions, MIT licence
- VST3 SDK, Steinberg VST3 licence
- Comic Neue typeface, SIL Open Font License 1.1

The full licence texts are available in the plugin's About screen.

## Trademarks

Kawai and K5000 are trademarks of Kawai Musical Instruments Mfg. Co., Ltd. Klangfärg is not affiliated with or endorsed by Kawai. VST is a registered trademark of Steinberg Media Technologies GmbH.

Made in Sweden.
