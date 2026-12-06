# Behemoth

An IPTV player for Fire TV (Fire OS 6 or newer; not Vega OS) and Android TV.

Behemoth comes with no channels, movies or subscriptions. Add your own playlist or provider login after installing.

**Download:** https://github.com/KalloudaR/behemoth/releases/latest/download/Behemoth.apk · Downloader code **3107488**

It is also part of [Sakina + Behemoth](https://github.com/KalloudaR/sakina-behemoth), one app with prayer times and weather.
This version does not install over that one.

## What it connects to

The provider you enter, and themoviedb.org only if you add your own key. If you choose a Free channels list in Playlist
settings, it loads that list from GitHub (raw.githubusercontent.com, the Free-TV/IPTV project) and its TV guide from
epgshare01.online. Every 6 hours or so it also asks GitHub
(api.github.com) whether a newer Behemoth is out, and asks you before installing it. There are no ads and no tracking.

## Building

JDK 17 and Android SDK 34 are needed. Put `sdk.dir=...` in `local.properties`, then run `./gradlew :app:assembleRelease`.
Releases are signed with a private copy of a debug key, so your own build will not install over a release.

## License

Copyright (C) 2026 KalloudaR. This program is free software: you can redistribute it and/or modify it under the terms of
the GNU General Public License, version 3. It comes with no warranty. See [LICENSE](LICENSE) and
[THIRD-PARTY.md](THIRD-PARTY.md).
