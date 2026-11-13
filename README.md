# Graaho Growth OS — GitHub workflow repair pack

This ZIP contains replacement GitHub Actions workflows and the minimal Capacitor
configuration expected by those workflows.

## Important: merge, do not blindly overwrite

Your original application source was not included with the error screenshot, so this
is a workflow/configuration repair pack, not a rebuilt copy of the full app.

1. In your repository, make sure the app's `index.html`, CSS, JS, manifest and service
   worker are inside a folder named `www/`.
2. Upload/replace `.github/workflows/Android.yml` and `.github/workflows/Pages.yml`
   with the files in this ZIP.
3. If your repository already has `package.json`, merge the Capacitor dependencies
   from the included `package.json` into it. Do not delete your existing dependencies
   or scripts. If it has no package.json, you can use the included one.
4. Add `capacitor.config.json` at the repository root if you do not already have a
   Capacitor config. If one exists, ensure `webDir` is `www`.
5. In GitHub: Settings > Pages > Build and deployment > Source: select **GitHub Actions**.
6. Commit the changes, then open Actions and run both workflows manually once.

## Expected repository structure

    .github/
      workflows/
        Android.yml
        Pages.yml
    www/
      index.html
      manifest.json
      sw.js
      ...other app assets...
    package.json
    capacitor.config.json

## What each workflow does

- Pages.yml deploys the static site from `www/` to GitHub Pages.
- Android.yml installs Node and Java, installs Capacitor dependencies, creates the
  Android project if it is not present, syncs the `www/` app into Android, builds a
  debug APK, and uploads it as a GitHub Actions artifact.

## If a workflow still fails

Open the failed run > expand the first red step > copy the first actual error and
last 30-50 log lines. A workflow cannot compensate for missing or differently named
application files. The exact original repository is needed to make a guaranteed
project-specific fix.

## Notes

- The APK produced is a debug APK, suitable for testing/installing on your own device.
- A release APK/AAB needs signing configuration and should be added separately.
- Keep the repository private if it contains business prospect or client information.
