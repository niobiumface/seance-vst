# Séance

Tape delay with a talking board as its interface: every echo that comes back moves the planchette to the next letter and leaves a fading ghost behind. Host sync, ping-pong, wow and flutter, darkening repeats and controlled self-oscillation above 100 % feedback. 12 factory presets from SLAPBACK to POSSESSED.

<img src="docs/screenshot.png" alt="Séance plugin window" width="720">

Free VST3 effect for Windows by [n-f.pro](https://n-f.pro/tools/seance/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 support or the Standalone x64 executable; Built with C++20 & JUCE · DSP unit test (dsp_test) in the repository.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/seance-vst/releases/tag/v0.1.0) (latest) | 2026-11-13 | [Seance-0.1.0-VST3.zip](https://github.com/niobiumface/seance-vst/releases/download/v0.1.0/Seance-0.1.0-VST3.zip) · [Seance-0.1.0-Standalone.exe](https://github.com/niobiumface/seance-vst/releases/download/v0.1.0/Seance-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/seance/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Seance-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Seance.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## Source code

[niobiumface/nf-vst-plugins/tree/seance/plugins/Seance](https://github.com/niobiumface/nf-vst-plugins/tree/seance/plugins/Seance)

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
