# Steinberg ASIO SDK (not included)

cmASIO is compiled against the Steinberg ASIO SDK. The SDK is Steinberg's
software and is **not redistributed** in this repository.

To build cmASIO:

1. Download the ASIO SDK from Steinberg's developer site
   (https://www.steinberg.net/developers/) and accept its licence.
2. Extract it so that these folders exist next to `cmASIO.vcxproj`:
   - `asiosdk_2.3.3_2019-06-14\common` (contains `asio.cpp`)
   - `asiosdk_2.3.3_2019-06-14\host` (contains `asiodrivers.cpp`)
   - `asiosdk_2.3.3_2019-06-14\host\pc` (contains `asiolist.cpp`)

   The folder name is kept for the project file; a newer SDK release with
   the same layout can be extracted under that name.

PortAudio (`PA19.dll`, 64-bit builds use ASIO) needs the same SDK files in a
second place. Extract the SDK again so that these exist:

- `Project Files\lib\portaudio-19.7.0\src\hostapi\asio\ASIOSDK\common`
- `Project Files\lib\portaudio-19.7.0\src\hostapi\asio\ASIOSDK\host`
- `Project Files\lib\portaudio-19.7.0\src\hostapi\asio\ASIOSDK\host\pc`

Both folders are listed in `.gitignore` so the SDK is never committed.
ASIO is a trademark and software of Steinberg Media Technologies GmbH.
