# Third-Party Licenses

ArtemisSDR inherits and bundles a number of third-party libraries from upstream
Thetis and PowerSDR, plus the standard .NET NuGet ecosystem. This document is
a roll-up of the notable third-party components, their authors, their licenses,
and where to find the canonical upstream.

The ArtemisSDR codebase itself (the SunSDR2 DX native protocol implementation
in `Project Files/Source/ChannelMaster/sunsdr.c` / `sunsdr.h`, the ArtemisSDR
rebrand, and related integration work authored by Kosta Kanchev K0KOZ) is
covered by `LICENSE` (GPL v2) plus the dual-licensing statement in
`DUAL-LICENSING-K0KOZ.md`.

Upstream Thetis contributions by Richard Samphire (MW0LGE) are covered by
`LICENSE` (GPL v2) plus the dual-licensing statement in `DUAL-LICENSING-MW0LGE.md`.

---

## DSP engine

### WDSP — Warren Pratt (NR0V)
DSP engine at the heart of everything. License: **GPL v2+**.
Upstream: https://github.com/TAPR/OpenHPSDR-wdsp

### PowerSDR — FlexRadio Systems / Doug Wigley (W5WC)
Ancestor of the whole Thetis lineage. License: **GPL v2+**.
Retains copyright notices in every source file header.

### rnnoise — Xiph.Org Foundation / Jean-Marc Valin
RNN-based noise reduction. License: **BSD 3-Clause**.
Upstream: https://github.com/xiph/rnnoise
Bundled under `Project Files/lib/NR_Algorithms_x64/src/rnnoise/`

### libspecbleach — Luciano Dato
Spectral noise reduction library (`specbleach.dll`). License: **LGPL 2.1**
(see `Project Files/lib/NR_Algorithms_x64/src/libspecbleach/LICENSE`).
Upstream: https://github.com/lucianodato/libspecbleach
Bundled under `Project Files/lib/NR_Algorithms_x64/src/libspecbleach/`

### FFTW — Matteo Frigo & Steven G. Johnson
Fast Fourier Transform library. License: **GPL v2+**.
Upstream: https://www.fftw.org/
Bundled under `Project Files/lib/fftw_x64/`

### PortAudio — PortAudio Community
Cross-platform audio I/O library. License: **MIT**.
Upstream: http://www.portaudio.com/
Bundled under `Project Files/lib/portaudio-19.7.0/`
`PA19.dll` is built with ASIO support on 64-bit Windows, so it also contains
code compiled from the Steinberg ASIO SDK (not redistributed in this
repository; see `Project Files/Source/cmASIO/ASIO-SDK-README.md`).

---

## Audio / I/O

### NAudio — Mark Heath and contributors
.NET audio library (ASIO, WASAPI, MIDI, WinForms integration). License: **MIT**.
Upstream: https://github.com/naudio/NAudio

### cmASIO — BV4 / upstream Thetis contributors
ASIO host bridge for ChannelMaster. License: **GPL v2+** (inherited).
It is built against the Steinberg ASIO SDK, which is **not** redistributed in
this repository; builders download it from Steinberg under Steinberg's own
licence terms (see `Project Files/Source/cmASIO/ASIO-SDK-README.md`).
ASIO is a trademark and software of Steinberg Media Technologies GmbH.

### FTD2XX.NET — FTDI Ltd. wrapper
USB-serial bridge wrapper (`FTDI2XX.dll`). License: **FTDI licence** — may be
used only with products based on FTDI parts and redistributed with its licence
information unmodified (see
`Project Files/Source/packages/FTD2XX.Net.1.2.1/License.txt`). Inherited from
Thetis.

---

## Graphics / display

### SharpDX — Alexandre Mutel
.NET DirectX wrapper used by the panadapter / waterfall / metering. License:
**MIT**.
Upstream: http://sharpdx.org/

### SkiaSharp — Microsoft / Google / Skia contributors
2D rendering library, used for meter rendering and image handling. License:
**MIT**.
Upstream: https://github.com/mono/SkiaSharp

### Svg — SVG.NET contributors
SVG rendering library (`Svg.dll`, SVG.NET 3.4.7). License: **Microsoft Public
License (MS-PL)** (see the package's nuspec).
Upstream: https://github.com/svg-net/SVG

---

## Text / markup / HTTP

### Newtonsoft.Json — James Newton-King
JSON serialization used across the codebase. License: **MIT**.
Upstream: https://www.newtonsoft.com/json

### Markdig — Alexandre Mutel
Markdown parser (for release-notes rendering). License: **BSD 2-Clause**.
Upstream: https://github.com/xoofx/markdig

### HtmlAgilityPack — contributors
HTML parser (used in skin-server HTML scraping). License: **MIT**.
Upstream: https://html-agility-pack.net/

### ExCSS — Tyler Brinks and contributors
CSS parser. License: **MIT**.
Upstream: https://github.com/TylerBrinks/ExCSS

### System.Reactive — .NET Foundation
Rx for .NET. License: **MIT**.
Upstream: https://github.com/dotnet/reactive

---

## System / OS integration

### WindowsFirewallHelper — Soroush Falahati
Windows Firewall rule management. License: **MIT**.
Upstream: https://github.com/falahati/WindowsFirewallHelper

### RawInput — Emma Burrows, Steve Messer (CodeProject), via Thetis
Low-level Windows Raw Input wrapper (`RawInput.dll`). License: **GNU LGPL v3**
(see the header of `Project Files/Source/RawInput/RawInput.cs`). Inherited from
Thetis.

### Microsoft .NET Framework BCL packages
Various `Microsoft.*` and `System.*` packages from NuGet: **MIT** unless
otherwise noted in each package's `LICENSE.TXT` file inside
`Project Files/Source/packages/`.

---

## Trademark identification

The following third-party trademarks are mentioned in the codebase and
documentation purely to identify compatibility or heritage. No endorsement,
sponsorship, or affiliation is implied.

- **SunSDR®**, **SunSDR2 DX®**, **ExpertSDR™** — Expert Electronics
- **Thetis™** — Richard Samphire (MW0LGE)
- **ANAN®**, **Apache Labs™** — Apache Labs / Abhi Dholakia
- **Hermes**, **Hermes Lite 2™** — TAPR / OpenHPSDR / Steve Haynal
- **PowerSDR™**, **FlexRadio™**, **FLEX-6xxx** — FlexRadio Systems
- **Discord**, **Windows**, **DirectX**, **.NET**, **Visual Studio** —
  Microsoft Corporation / Discord Inc. (usage is incidental; no bundled code)

ArtemisSDR is **not affiliated with, endorsed by, or otherwise connected to**
NASA, the Artemis program, Expert Electronics, FlexRadio Systems, Apache Labs,
or any of the trademark holders above.

---

## Questions

Anything missing or incorrectly attributed? Open an issue at
https://github.com/kk68/ArtemisSDR/issues — corrections welcome.

---

## Additional components shipped in the installer

### Midi2Cat — Andrew Mansfield (M0YGG), via Thetis
MIDI-to-CAT controller support (`Midi2Cat.dll`). License: **GPL v2+** (header of
`Project Files/Source/Midi2Cat/Midi2Cat.Data/Database.cs`). The bundled Midi2Cat
PDF guides come from upstream Thetis; their licence is not stated.

### Roslyn (Microsoft.CodeAnalysis*) — Microsoft / .NET Foundation
License: **MIT**, with Microsoft's third-party notices in the NuGet packages.

### System.Interactive.Async / System.Linq.Async — .NET Foundation
License: **MIT**.

### RNNoise model weights
`rnnoise_weights_small.bin` and `rnnoise_weights_large.bin` belong to RNNoise.
License: **BSD 3-Clause**, as for RNNoise above.

### SkiaSharp native components
`libSkiaSharp.dll` contains Skia and other third-party libraries (including
libjpeg-turbo, which requires the acknowledgement "This software is based in part
on the work of the Independent JPEG Group"). See
`Project Files/Source/packages/SkiaSharp.NativeAssets.Win32.3.119.2/THIRD-PARTY-NOTICES.txt`.

### Microsoft Visual C++ runtime
Installed through Microsoft's VC++ redistributable merge module under Microsoft's
redistribution terms.

### Default skin (OE3IDE "TheBlue") — OE3IDE
`default-skin.zip`, inherited from Thetis. **Licence not stated**; permission to
redistribute is being confirmed.

### Thetis documentation PDFs — Thetis contributors
`Thetis manual.pdf`, `Thetis-CAT-Command-Reference-Guide-V3.pdf`, `PureSignal.pdf`,
`cmASIO Guide.pdf`, `APFtypes.pdf`, `Thetis Network Settings_0.2.pdf`, inherited
from Thetis. **Licence not stated**; permission is being confirmed.
