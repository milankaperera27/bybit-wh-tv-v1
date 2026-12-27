# Deploying Svādhyāya to Firebase Hosting

Svādhyāya goes in the **same Firebase project as the self-inquiry app**, as a second Hosting site, so it gets its own address (for example `svadhyaya-mp.web.app`).

Everything Firebase needs is already in this folder: `firebase.json` (the hosting target is `svadhyaya`, and the files are served from this folder), plus a web manifest and icons for "Add to Home Screen".

## Steps (on the computer where `firebase` is already signed in)

```bash
git clone -b ccr-5371284d-9klb39 https://github.com/milankaperera27/bybit-wh-tv-v1.git
cd bybit-wh-tv-v1/svadhyaya

firebase projects:list                       # find the self-inquiry project's ID
firebase use --add <PROJECT_ID>              # pick it; alias "default"
firebase hosting:sites:create <SITE_ID>      # e.g. svadhyaya-mp (must be globally unique)
firebase target:apply hosting svadhyaya <SITE_ID>
firebase deploy --only hosting:svadhyaya
```

The app will be live at `https://<SITE_ID>.web.app`. To update it later, pull the latest changes and run the last command again.

Deploying only `hosting:svadhyaya` leaves the self-inquiry site untouched.
