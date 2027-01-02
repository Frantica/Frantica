# Native Android Developer

**Android · Kotlin · Jetpack Compose · Kotlin Multiplatform · Android Auto · Java**

I have 4+ years of experience building and shipping production apps, three of them as a core engineer on a music player with 100M+ installs. I have shipped Android Auto support in two apps.

I build with Jetpack Compose, Coroutines, Flow, Hilt and Room, on MVVM, MVI and Clean Architecture. My open source libraries ship with tests and CI.

I can take an app from an empty project to Google Play and the App Store, bring a crash-prone codebase back to stable, and go below the UI when the work needs it: audio engines, camera pipelines and rendering.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/code-dark.svg"><img src="assets/art/code-light.svg" width="100%" alt="Animated code samples in Kotlin, Jetpack Compose, Kotlin Multiplatform and Android Auto, each next to the screen it drives"></picture>

## How I structure an app

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/layers-dark.svg"><img src="assets/art/layers-light.svg" width="100%" alt="A tap travels down through five layers, UI, presentation, domain, data and platform, and new state comes back up"></picture>

## Beyond the phone

| Screen | Where it stands |
|:--|:--|
| **Android&nbsp;Auto** | Shipped in Muzio Player and Ongaku, with playback and media controls on the car screen |
| **Google Cast** | Shipped in Ongaku |
| **Android TV** | Next: a personal project in Compose for TV |
| **Wear OS** | Next: a personal project in Compose for Wear OS |

## Toolbox

| Area | What I use |
|:--|:--|
| **Languages** | Kotlin, Java, Python, SQL |
| **UI** | Jetpack Compose, Material 3, XML Views, home-screen widgets, animation, accessibility |
| **Architecture** | Clean Architecture, MVVM, MVI, MVP, multi-module apps, SOLID, Hilt, Koin |
| **Async and data** | Coroutines, Flow, Room, DataStore, WorkManager, Paging 3 |
| **Cross-platform** | Kotlin Multiplatform, Compose Multiplatform |
| **Media and camera** | FFmpeg, Media3, ExoPlayer, MediaSession, CameraX, ML Kit, OCR |
| **Cars and other screens** | Android Auto, Cast SDK |
| **Network and backend** | REST, Retrofit, OkHttp, Ktor, WebSockets, Firebase |
| **Testing and delivery** | JUnit, MockK, Espresso, Compose UI tests, Gradle, GitHub Actions, Maven Central |
| **Performance** | Baseline Profiles, LeakCanary, Crashlytics, Android Vitals |

## Open source

### [PaneUI](https://github.com/Frantica/PaneUI)

A Compose Multiplatform UI library with 40+ components and two materials over one API: a quiet Matte and a refractive Glass. The glass steps down to a cheaper version when the phone is hot or saving power. Android is feature-complete and iOS is experimental.

```kotlin
implementation("io.github.frantica.paneui:paneui:0.1.0")
```

<a href="https://frantica.github.io/PaneUI/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Frantica/PaneUI/main/docs/gallery/showcase-wall-dark.png"><img src="https://raw.githubusercontent.com/Frantica/PaneUI/main/docs/gallery/showcase-wall-light.png" alt="Twelve small app screens built with PaneUI"></picture></a>

[Try every component in the browser](https://frantica.github.io/PaneUI/)

### [meitei-calendar-kmp](https://github.com/Frantica/meitei-calendar-kmp)

A Kotlin Multiplatform library that works out the Meitei lunar calendar from new moons, the position of the Sun and sunrise in Imphal. There are no date tables to update. All the logic is in `commonMain`, and tests check it against published new-moon times and known festival dates.

[Try the calendar in the browser](https://frantica.github.io/meitei-calendar-kmp/)

## Closed source

The code is private, so here is the hard part of each app and what I built it with.

| App | The hard part |
|:--|:--|
| <img src="assets/icons/muzio.png" width="44" height="44" alt=""><br>**[Muzio&nbsp;Player](https://play.google.com/store/apps/details?id=com.shaiban.audioplayer.mplayer)**<br>100M+&nbsp;installs | Rebuilding the playback engine to open many more audio formats, and keeping very large libraries in step with MediaStore.<br><br>**Built with:** Kotlin, FFmpeg, IJKPlayer, MediaSession, Android Auto, Room, Hilt |
| <img src="assets/icons/scanit.png" width="44" height="44" alt=""><br>**[SnapScanner](https://play.google.com/store/apps/details?id=com.apps10x.scannerapp)**<br>500K+&nbsp;users | Making a crash-prone app stable with one other engineer, and moving bitmap work off the main thread.<br><br>**Built with:** Kotlin, CameraX, Coroutines, Hilt, MVVM, OCR |
| <img src="assets/icons/ongaku.png" width="44" height="44" alt=""><br>**[Ongaku](https://play.google.com/store/apps/details?id=com.ongaku)**<br>50K+&nbsp;users | Writing an audio engine from scratch: 30+ formats, gapless playback, parametric EQ and 8,664 headphone profiles.<br><br>**Built with:** Kotlin, FFmpeg, audio DSP, Android Auto, Cast |
| <img src="assets/icons/kumsing.png" width="44" height="44" alt=""><br>**Kumsing**<br>10K+&nbsp;downloads | Writing a lunar calendar engine, checking it against the printed calendar, and shipping it on [Android](https://play.google.com/store/apps/details?id=com.kanglalabs.kumsing) and [iPhone](https://apps.apple.com/app/id6804580494).<br><br>**Built with:** Kotlin Multiplatform, Python, widgets, Google Sign-In |
