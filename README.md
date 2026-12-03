# Klangfärg

An additive and PCM synthesizer plugin compatible with Kawai K5000 patches.
*By AmateurToolsDSP.*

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
- **Whole-bank send and receive** is not active in this beta. When it is, sending a bank will replace that bank in the K5000's memory, and it will ask for confirmation and offer to receive a backup first.
- Every SysEx message carries Kawai's maker ID and the K5000's model ID. Synths from other makers, and other Kawai models, ignore them.
- Besides SysEx, it sends only ordinary MIDI: notes, wheels, MIDI thru from your host, and bank select plus program change when you pick a patch. On any other synth these can only play notes or switch patches; they cannot change its memory.
- It never sends firmware or operating system data.

---

## Reporting Bugs

Bug reports are very welcome, and so are comparisons with a real K5000. Please include:

- which host and version you use
- which patch it happens with (attach the `.ka1` if you can)
- what you expected to hear

Support and contact links are in the **ABOUT** window inside the plugin.

---

## License

Copyright © 2026 AmateurToolsDSP. All rights reserved.

This public beta is provided free of charge for making music, and *as is*, without warranty of any kind. The source code has not been released yet; its license will be announced when it is published. Until then, please do not redistribute the plugin binaries or modify them without permission.

Klangfärg contains no Kawai ROMs, operating system files or factory data. Presets you load are yours and remain subject to their own authors' terms.

---

## Third-Party Components

Each license text can be read in the plugin under **ABOUT › VIEW**.

| Component              | License                                        |
|------------------------|------------------------------------------------|
| JUCE 8.0.8             | JUCE license (Starter tier)                    |
| CLAP SDK               |
