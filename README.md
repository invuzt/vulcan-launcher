<div align="center">

<img src="docs/icon.svg" width="112" height="112" alt="Odfiz logo">

# Odfiz

**A personal, fully rebranded fork of Vulcan.**<br>
A full launcher in half a megabyte: grids, gestures, icon packs, widgets and smart search, with no libraries and no internet access.

> Odfiz is not affiliated with the Vulcan project. Original code © Krishnanunni R and contributors, MIT licensed.

[![Build](https://github.com/invuzt/vulcan-launcher/actions/workflows/build-apk.yml/badge.svg)](https://github.com/invuzt/vulcan-launcher/actions/workflows/build-apk.yml)
[![Latest release](https://img.shields.io/github/v/release/invuzt/vulcan-launcher?label=release&color=E8721C)](https://github.com/invuzt/vulcan-launcher/releases/latest)
[![Android 8+](https://img.shields.io/badge/Android-8%2B-4E8F3A?logo=android&logoColor=white)](docs/GUIDE.md#install)
[![No internet permission](https://img.shields.io/badge/internet%20permission-none-2A2A28)](docs/PERMISSIONS.md)
[![License: MIT](https://img.shields.io/github/license/invuzt/vulcan-launcher?color=595752)](LICENSE)

### 0 third-party libraries · 0 network permissions · signed personal builds

<a href="https://github.com/invuzt/vulcan-launcher/releases/latest/download/odfiz.apk"><img src="https://img.shields.io/badge/Download%20APK-E8721C?style=for-the-badge&logo=android&logoColor=white" height="44" alt="Download the latest Odfiz APK"></a>
&nbsp;
<a href="https://github.com/invuzt/vulcan-launcher/releases"><img src="https://img.shields.io/badge/All%20releases-2A2A28?style=for-the-badge&logo=github&logoColor=white" height="44" alt="All Odfiz releases on GitHub"></a>

<img src="docs/screenshots/home.jpg" width="40%" alt="Home screen: a clock widget over a sunset wallpaper, a row of apps with a Media folder, five dock apps and the search bar">
&nbsp;
<img src="docs/screenshots/settings.jpg" width="40%" alt="Settings: the Odfiz logo and version above home screen, app drawer, folder, search, gesture, Now page and badge options">

</div>

## Features

- **Your layout:** grids up to 12×12, up to 9 pages with transition effects, widgets you can resize, stack or overlap, a dock with pages of its own that you can hide, and a layout lock.
- **App drawer:** a vertical grid, a list or horizontal pages, with search, tabs, folders, favourites, a frequently used row and hidden apps.
- **Smarter search:** forgives typos, matches initials, finds shortcuts, settings and contacts, does sums and unit conversions, sets timers and alarms.
- **Gestures:** swipe, double-tap, pinch, or swipe and rotate with two fingers to open apps, shortcuts, notifications, the flashlight or the screen lock.
- **Your look:** icon packs, themed icons, shapes, custom icons and labels, folder previews, app launch animations, night mode on a schedule.
- **Notification badges:** dots, counts or the notification's own picture on app icons.
- **Now page:** date, music, upcoming events, favourite contacts and cards of your own.
- **Import and backups:** bring your home screen, app drawer, gestures and icon shape across from Nova, Lawnchair or Octopi, and back up or share your whole setup.
- **Private by design:** no internet permission, no ads, no analytics. [What each permission is for](docs/PERMISSIONS.md).

## Performance

**Starts about 4× faster than Nova and needs less than half the home-screen memory of any other launcher tested, from a 0.7 MB download.**

| Lower is better | **Odfiz** 0.34 | Octopi 1.955 | Lawnchair 15 Beta 3 | Nova 9.0.2 |
|---|---|---|---|---|
| Cold start | **144 ms** | 157 ms | 467 ms | 565 ms |
| Memory, home screen idle | **69 MB** | 376 MB | 144 MB | 308 MB |
| Memory, app drawer open | **122 MB** | 236 MB | 173 MB | 378 MB |
| Janky frames, drawer scroll | **1.5%** | 4.0% | 2.4% | 2.1% |

Galaxy S23, Android 17, 29 Nov 2026. Cold start is the median of 5 runs; memory and jank are one run each and vary by a few MB and a few percent between runs, so the jank gap is small: all four scroll smoothly. Method and charts: [docs/benchmark.html](docs/benchmark.html). Re-run it with `tools/perf/release-check.sh`.

## Install

Download the latest [APK](https://github.com/invuzt/vulcan-launcher/releases/latest/download/odfiz.apk) (Android 8+), or build it from the **Actions** tab. Then press **Home** and pick **Odfiz → Always**. Coming from another launcher? See the [guide](docs/GUIDE.md#coming-from-another-launcher).

## Learn more

- [Guide](docs/GUIDE.md): install options, importing from another launcher, sharing a style, AI-assisted layouts, what Odfiz won't do
- [Privacy and permissions](docs/PERMISSIONS.md)
- [Building from source](docs/BUILDING.md) and [architecture](docs/ARCHITECTURE.md)
- [Translating](docs/TRANSLATING.md)

## License

[MIT](LICENSE). Odfiz is a personal fork of [Vulcan](https://github.com/krishnanunnir/vulcan-launcher), © Krishnanunni R and contributors.
