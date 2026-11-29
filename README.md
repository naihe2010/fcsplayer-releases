# fcsplayer

Website: https://naihe2010.github.io/fcsplayer-releases/

An audio and video player that analyzes media offline to find silence and non-voice segments, and can play only the spoken parts or loop the spoken clips.

## Download

Every release on the [Releases](https://github.com/naihe2010/fcsplayer-releases/releases) page carries one file per platform:

- `fcsplayer-<version>-arm64-v8a-release.apk` — Android phone and TV
- `fcsplayer-<version>-x86_64.AppImage` — Linux, needs libmpv installed (`mpv-libs` on Fedora, `libmpv2` on Debian/Ubuntu)
- `fcsplayer-<version>-windows-x64-setup.exe` — Windows

The two "Source code" archives GitHub adds to every release are automatic copies of this README; fcsplayer's source is not published here.

An installed copy upgrades itself from Settings → About → Check for updates, or from the terminal with `fcsplayer -upgrade`.

## Command line

`fcsplayer [options] [file|directory|URL ...]` plays the given files and exits at the end of the list. `fcsplayer -h` lists the options and playback keys, and `fcsplayer -version` prints the version.
