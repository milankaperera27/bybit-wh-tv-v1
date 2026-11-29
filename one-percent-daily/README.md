# One Percent Daily

A small, installable habit tracker built around the ideas in *Atomic Habits*:

- **Identity votes.** Each habit names who it makes you ("I am a reader"); every check-in is a vote.
- **The four laws.** Habits are designed with a cue (make it obvious), a habit stack (make it attractive), a two-minute version (make it easy) and a reward (make it satisfying).
- **Never miss twice.** A habit you skipped yesterday is flagged today.
- **1% compounding.** A full day adds 1%, a blank day takes 1% off, and the curve shows where that leads.

It is a static Progressive Web App: plain HTML, CSS and JavaScript, no build step and no server.

## Install on your phone

1. Open the hosted URL (see below) in Safari on iPhone or Chrome on Android.
2. **iPhone:** Share → *Add to Home Screen*. **Android:** menu → *Install app* (or accept the install prompt).
3. Launch it from the home screen. It opens full-screen and works offline.

## Your data

Everything is stored on the device, in the browser's local storage for this site. Nothing is sent anywhere.
Use **Habits → Export backup** now and then, and **Import backup** to restore on a new phone.
Uninstalling the app or clearing site data deletes it.

## Hosting with GitHub Pages

1. Repository **Settings → Pages**.
2. *Source:* **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The app appears at `https://<user>.github.io/<repo>/` after a minute.

All paths are relative, so it also works from any other static host or sub-folder.

## Updating

After changing `index.html` (or any file listed in `sw.js`), bump `VERSION` in `sw.js`
so installed copies pick up the new version on their next launch.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```
