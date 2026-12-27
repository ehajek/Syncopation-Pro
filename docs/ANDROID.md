# Syncopation for Android

Syncopation for Android plays the music you own on an Android phone, tablet or foldable.
The music comes from the Syncopation Pro Desktop App on your own computer, sent over your
own Wi-Fi network by Syncolink. There are no ads, no accounts and no cloud, and the app is
free, with nothing to buy inside it.

This page is the guide and the support reference for the Android app. Its privacy policy is
on a page of its own: [PRIVACY-ANDROID.md](../PRIVACY-ANDROID.md).

## Where it stands

Syncopation for Android is in closed testing on Google Play. The first test version, 1.0,
was sent to Google for review on December 27, 2026. It is not open to everyone yet.

The app needs the Syncopation Pro Desktop App, version 2.1 or later. Version 2.1 is in
testing as well and is not on the Mac App Store yet.

## Joining the test

1. Join the testers' group: <https://groups.google.com/g/syncopation-testers>
2. Open the opt-in link on your Android device and accept:
   <https://play.google.com/apps/testing/com.ejhajek.syncopation>
3. Install Syncopation from Google Play.

The opt-in link starts working once Google has approved the first test version. Please stay
opted in for at least 14 days, because Google counts the days before it lets an app go public.

## What you need

- An Android phone, tablet or foldable running Android 12 or later.
- The Syncopation Pro Desktop App, version 2.1 or later, with Syncopation Pro unlocked or
  its free 3-day trial running. Syncolink is a Pro feature.
- The phone and the computer on the same Wi-Fi network.

## Trying it without a computer

On the empty first screen, tap **Try it with sample music**. Three public-domain recordings
from 1923 to 1925 go on the shelves, so you can see how the app plays. They leave by
themselves when your own music arrives. They are credited in the app under Settings, then
Credits, then Sample music.

## Pairing

You pair once.

1. Open Syncopation on the Android device and tap **Pair with a Mac**. The app shows a
   6-digit code.
2. In the Desktop App, type that code.
3. From then on the device turns up in the Desktop App under Destination, then Syncolink,
   whenever Syncopation is open on it.

Android asks for the *Nearby devices* permission the first time. The app needs it to be
found on your network. If you refuse it, the rest of the app still works, but Syncolink
does not.

## Syncing

- Choose the full library or one playlist in the Desktop App and press Sync.
- Syncing only adds songs. Match takes off the device what your library no longer has, and
  it shows you the list first.
- Every song is checked when it arrives. A sync that stops picks up where it left off, so
  press Sync again and it carries on.
- A sync carries on when the app leaves the screen. A notification shows how far it has got.
- Apple Lossless and AIFF files arrive as FLAC. The sound is the same, bit for bit, and the
  files in your library are not touched.
- Playlists come across with the music. Podcasts and audiobooks keep their place on both
  sides, and each sync brings the two up to date.

## Playing

- **Formats.** MP3, AAC, FLAC, WAV, Ogg Vorbis and Opus play as they are, hi-res included.
- **The badge** on every song says what you are hearing: purple for hi-res, pink for CD
  quality, and green for lossy or for anything changed on the way out.
- **A USB DAC.** With a USB-C DAC plugged in (Android 14 or later), the app asks Android to
  run the DAC at each song's own sample rate, so nothing is resampled. Settings also has
  **Bit-perfect output**, which sends each song's samples untouched. With it on there is no
  equalizer and no leveling, and you set the volume on the DAC. Bit-perfect output has not
  yet been verified against DAC hardware.
- **Auditoré** is a ten-band equalizer with parametric bands, presets, gain and Sound
  Leveling. It works on the sound as it leaves the app and never changes a file.
- **Search, Quick Shuffle and Up Next** sit in the controls at the foot of the screen.
  **Shook to Shuffle** shuffles the library when you shake the phone. It is a setting, and
  it can stay off.
- The lock screen, your launcher's widget and your headphones' buttons control playback.

## If something is not right

**The device does not show up in the Desktop App.**
- Keep Syncopation open and on screen on the Android device. It can only be found while it
  is open.
- Check that both are on the same Wi-Fi network. A guest network usually keeps devices from
  seeing each other, and so does a VPN on either side.
- Check that Syncopation has the *Nearby devices* permission in Android's Settings, under
  Apps, then Syncopation, then Permissions.

**A sync stopped.** Press Sync again. Songs that already arrived are not sent twice.

**An Apple Lossless album shows as FLAC.** That is how it travels to Android. Nothing was
lost.

**A CD-quality song shows green and "48 kHz" on the phone's own speaker or headphone
output.** Many Android phones run their own audio at 48 kHz and resample everything else.
The badge is telling you so. A USB DAC plays the song at its own rate.

**No progress notification.** Allow notifications for Syncopation in Android's Settings.

## Not there yet

- Android Auto has not been tested yet.
- A request spoken to the phone's assistant does not reach the app yet.

## Getting help

- Open an issue: <https://github.com/ehajek/Syncopation-Pro/issues>. Please say that it is
  about the Android app, and give the device, its Android version, and the app's version.
- Or write to syncosupport@synco.uno.
