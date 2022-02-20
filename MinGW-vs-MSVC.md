For Windows, Strawberry provides two different versions, MinGW and MSVC. These are compiled using two different compilers. The libraries included might vary, and currently the MSVC version has some gstreamer plugins missing.

Currently MinGW is the best choice. If you are unsure which one to pick, use the MinGW version.

In the long run we might switch to the MSVC builds as the "best" choice as performance is a little better and WASAPI 2 is possible, so if you would like to help test and report any issues related to them it's very welcome.

### MinGW-W64 - Minimal GCC for Windows

MinGW is a port of GCC to Windows. GCC is a free compiler by the GNU Project, usually found on all major Linux distributions.

Currently this is the most stable choice. It's what all previous releases of Strawberry have used.

- Known to be stable.
- All included libraries are compiled by the Strawberry project.
- All libraries are at the latest versions at the time of release.
- It always uses the latest versions of Qt 6, OpenSSL 3, Glib 2, GStreamer, and libsoup 3.
- WASAPI 2 is not supported.
- GStreamer plugins for all audio formats supported by GStreamer are included.
- Both 64 and 32 bit releases are available.
- Debug versions of the setups including GDB debugger.
- More likely to be picked up by anti-virus software as false-positive.

### MSVC - Microsoft Visual C++

MSVC is Microsoft Visual C++, a proprietary compiler by Microsoft.

- So far very little testing has been done.
- Slightly better performance.
- It uses the latest versions of Qt 6 and GStreamer from the official binaries, but it has slightly older versions of Glib, and uses OpenSSL 1 instead of 3 and libsoup 2 instead of 3.
- WASAPI 2 support (device selection is currently not working).
- WavPack support is currently broken.
- No FAAC support included (MP4 encoder).
- Only 64 bit release available.
- More unlikely to be picked up by anti-virus software as false-positive.

None of them currently has CD-support.
