# CUE8 iOS shell

Personal iOS WebView shell that opens CUE8 solo mode directly:

https://cue8.club/play?section=solo

- SwiftUI + WKWebView, portrait, fullscreen
- Bundle ID: `com.erd.cue8`
- GitHub Actions builds an **unsigned** IPA on every push to `main`
- Sign the IPA with AltStore / SideStore / Sideloadly before installing

The game itself is loaded from cue8.club at runtime; nothing of the game is
bundled in this repository.
