# Actually Absorb — update feed & releases

Public distribution channel for [Actually Absorb](https://github.com/clarkhager/actually-companion) (source stays private).

Each release here carries the notarized DMG plus a Sparkle `appcast.xml` signed with the app's EdDSA key. The app's `SUFeedURL` points at:

```
https://github.com/clarkhager/actually-companion-releases/releases/latest/download/appcast.xml
```

Releases are published automatically by the `release.yml` workflow in the source repo on each `vX.Y.Z` tag. Do not create releases here by hand.
