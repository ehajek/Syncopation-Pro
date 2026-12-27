# Syncopation — Privacy Policy

This policy covers Syncopation Pro and Syncopation Pro (Classic) for the Mac,
and Syncopation for iPhone/iPad. Syncopation for Android has its own page:
[PRIVACY-ANDROID.md](PRIVACY-ANDROID.md).

**Syncopation collects no data. None.**

- The apps have no accounts, no analytics, no advertising, and no tracking.
- Your music, your files, and your iPod's contents stay on your own devices.
  They go only where you send them: the iPod, card, player or folder you
  chose, or, with Syncolink, your own iPhone or iPad.
- **Syncolink** copies music from Syncopation Pro on your Mac to Syncopation
  on your own iPhone or iPad. The two devices talk directly over your local
  network, encrypted with TLS from Apple's Network framework, after you pair
  them once with a 6-digit code. No server is involved and nothing passes
  through the developer. Both devices ask once for Local Network access.
- One feature reaches the internet, and only when you use it. Synco-cair
  (from version 1.2) looks up missing album covers and album names. It sends
  album, artist, and track names from your own files as search terms — and,
  when a name isn't enough, an audio signature — to public music databases
  (Apple's catalog through MusicKit or the iTunes Search API, Deezer,
  MusicBrainz, Cover Art Archive, and Apple's ShazamKit) over HTTPS. No
  account, no identifiers, no device information. MusicKit and ShazamKit
  work under macOS's Media & Apple Music permission; Syncopation only looks
  things up in Apple's public catalog and never reads or changes your Apple
  Music library. Nothing is retained by the developer. A switch in Settings,
  **Prevent Syncopation from Internet Access**, turns all of it off; nothing
  else in the app has ever needed the network.
- **Purchases** are made through the App Store and handled by Apple. That
  covers buying an app and, in Syncopation Pro, Pro Features and the free
  3-day trial. The app learns only whether Pro is owned or on trial, from the
  App Store on your device. The developer never sees your payment details or
  who you are.
- **Siri** (Syncopation for iPhone/iPad) learns your artist, album and
  playlist names only if you allow it, and Settings says exactly what it is
  told. What Siri does with them is covered by Apple's privacy policy; none
  of it comes to us.
- Everything the apps read — your music folder, the iPod you connect, and the
  music Syncolink brings to your iPhone or iPad — is accessed only with
  permission you grant through macOS or iOS, used only for what you asked,
  and stored nowhere else.
- The only things the apps write are the files and database on the
  destination you chose, the names, tags and cover art that Synco-cair puts
  right in your own files and the folders it files them into (the audio
  itself is never re-encoded), and their own records on your device: your
  folder paths and settings, the library index, Cair's log of what it
  changed, Auditoré's loudness measurements, and the paired device.

There is nothing to opt out of, because nothing is collected. If you would
rather the Mac app never touch the network at all, flip the switch.

Questions: open an issue at
https://github.com/ehajek/Syncopation-Pro/issues

*Last updated: 27 December 2026.*
