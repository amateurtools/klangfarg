<p align="center">
<img src="screens/intro.jpg" width="49%" alt="The Klangfärg intro game">
<img src="screens/main.jpg" width="48%" alt="The main page of Klangfärg">
</p>

<pre>
  ░▒▓█ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ █▓▒░

                                                      ██ ██
  ██╗  ██╗██╗      █████╗ ███╗   ██╗ ██████╗ ███████╗ █████╗ ██████╗  ██████╗
  ██║ ██╔╝██║     ██╔══██╗████╗  ██║██╔════╝ ██╔════╝██╔══██╗██╔══██╗██╔════╝
  █████╔╝ ██║     ███████║██╔██╗ ██║██║  ███╗█████╗  ███████║██████╔╝██║  ███╗
  ██╔═██╗ ██║     ██╔══██║██║╚██╗██║██║   ██║██╔══╝  ██╔══██║██╔══██╗██║   ██║
  ██║  ██╗███████╗██║  ██║██║ ╚████║╚██████╔╝██║     ██║  ██║██║  ██║╚██████╔╝
  ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝ ╚═════╝ ╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝

           ▁▂▃▄▅▆▇█▇▆▅▄▃▂▁  AmateurToolsDSP presents  ▁▂▃▄▅▆▇█▇▆▅▄▃▂▁

  ░▒▓█ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ █▓▒░
</pre>

<p align="center">
<samp>[ <a href="../../releases">DOWNLOAD</a> ] ── [ <a href="../../issues">BUGS</a> ] ── [ <a href="https://www.patreon.com/c/amateurtools">COOKIES</a> ]</samp>
</p>

<pre>
  RELEASE ......: Klangfärg 0.4.0
  TYPE .........: Synthesizer, plus an effects plugin (Klangfärg FX)
  PLAYS ........: Kawai K5000 patches, and a few sounds of its own
  SYSTEM .......: Linux, Mac, Windows
  FORMAT .......: CLAP, VST3, LV2, AU (Mac only), Standalone
  STATUS .......: Early public ALFA(tm). Things will break.
  SOURCE .......: Not included
  FUEL .........: Cookies
</pre>

## ░▒▓█ PLAY █▓▒░

A music toy for your computer. It makes lots of funny sounds!

<pre>
  [1]  Open it. The first time, there is a game!
  [2]  Click the piano keys.
  [3]  Click the big arrows. New sound! (oh, if you make presets)
  [4]  Turn a knob. It sounds different!
  [5]  Click ARP and hold a key. It plays by itself!
</pre>

You can also play with these letters:
<kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> <kbd>F</kbd> <kbd>G</kbd> <kbd>H</kbd> <kbd>J</kbd> <kbd>K</kbd>

Do you like it? Ask a grown-up to give AmateurTools a cookie: [Patreon](https://www.patreon.com/c/amateurtools)

<p align="center"><samp>── from here on, grown-ups only ──</samp></p>

## ░▒▓█ INSTALL █▓▒░

Run the Standalone, or copy a plugin to its folder and rescan in your DAW.

<pre>
  LINUX
    CLAP ......: ~/.clap
    VST3 ......: ~/.vst3
    LV2 .......: ~/.lv2

  MAC
    CLAP ......: ~/Library/Audio/Plug-Ins/CLAP
    VST3 ......: ~/Library/Audio/Plug-Ins/VST3
    LV2 .......: ~/Library/Audio/Plug-Ins/LV2
    AU ........: ~/Library/Audio/Plug-Ins/Components

  WINDOWS
    CLAP ......: C:\Program Files\Common Files\CLAP
    VST3 ......: C:\Program Files\Common Files\VST3
    LV2 .......: C:\Program Files\Common Files\LV2
</pre>

> [!TIP]
> If a plugin is a folder, copy the whole folder.

## ░▒▓█ MORE SOUNDS █▓▒░

<pre>
  K5000 SOUNDS
    Open LIBRARY and load your own .ka1, .kaa, .kba, .kca or SysEx
    files. None are included.

  A PART IS SILENT?
    Most sampled sounds need a General MIDI SoundFont, such as the
    free <a href="https://github.com/mrbumpy409/GeneralUser-GS">GeneralUser GS</a>. Load it in GLOBAL &gt; PCM samples &gt; LOAD.
</pre>

<details>
<summary><samp>[ + ] Where your files live</samp></summary>

<pre>
  LINUX
    Sounds ....: ~/.local/share/AmateurToolsDSP/Klangfarg
    Settings ..: ~/.config/AmateurToolsDSP/Klangfarg

  MAC
    Both ......: ~/Library/AmateurToolsDSP/Klangfarg

  WINDOWS
    Sounds ....: %LOCALAPPDATA%\AmateurToolsDSP\Klangfarg
    Settings ..: %APPDATA%\AmateurToolsDSP\Klangfarg
</pre>

</details>

## ░▒▓█ GOT A REAL K5000? █▓▒░

> [!WARNING]
> **Back up all its banks first.** Controlling one has not been tested on real hardware yet.

<pre>
  CONTROLLER MODE ...: sends your edits to it
  SEND PATCH ........: replaces the patch being edited on it
  FIRMWARE ..........: never sent
  USE ...............: the CLAP or the Standalone
                       (VST3 and LV2 often do not work for this)

  Own one and want to help? Please get in touch.
</pre>

## ░▒▓█ BUGS █▓▒░

Tell me in [Issues](../../issues):

<pre>
  [x]  your DAW and its version
  [x]  the patch (attach the .ka1 if you can)
  [x]  what you expected to hear
</pre>

More contact links are in the ABOUT window.

## ░▒▓█ LOOKING FOR THE CODE? █▓▒░

Klangfärg is not open source. This page is for downloads, news and bug reports. Get the plugin under [Releases](../../releases).

## ░▒▓█ THANKS █▓▒░

<samp>░▒▓</samp> The MusicBox sound was modelled on [Music Box Samples](https://freesound.org/people/UbikPhonik/packs/11206/) by UbikPhonik ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

<pre>
  JUCE ...................: JUCE Starter license
  CLAP SDK ...............: MIT
  clap-juce-extensions ...: MIT
  VST3 SDK ...............: MIT
  LV2 ....................: ISC
  Comic Neue .............: OFL 1.1

  Full texts: ABOUT &gt; VIEW
</pre>


## ░▒▓█ SMALL PRINT █▓▒░

<pre>
  Copyright © 2026 AmateurToolsDSP. All rights reserved. You may use it to
  make music. Please do not share or change the plugin files without
  permission. The source code is not released.

  Provided as is, without warranty of any kind. You use it at your own risk,
  and the author is not liable for any damage or data loss.

  Contains/needs no Kawai ROMs, operating system files or factory data.
  Sounds you load stay under their own authors' terms.

  Kawai and K5000 are trademarks of Kawai Musical Instruments Manufacturing
  Co., Ltd. VST is a trademark of Steinberg Media Technologies GmbH. CLAP is
  a trademark of its respective owners. Klangfärg is independent: not
  affiliated with, endorsed by or sponsored by Kawai or Steinberg.
</pre>

<pre>
  ░▒▓█ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ █▓▒░
                Made in Sweden. Turn it up. Share your cookies.
  ░▒▓█ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ █▓▒░
</pre>
