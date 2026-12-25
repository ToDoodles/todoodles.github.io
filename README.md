# Share page

The web side of "Send to a friend". A shared task is a link like

    https://todoodles.github.io/add/?t=Book%20club%20%7C%202026-12-14%20%7C%20every%20Mon

- If the friend has the app, Android opens it straight on the "Add these tasks?" screen (an App Link).
- If not, this page lists the tasks with a button to the Play Store. The tasks go along as the Play install
  referrer, and the app offers them on its first launch (`share/InstallReferrer.kt`).

`privacy/` is the app's privacy policy, at <https://todoodles.github.io/privacy/>. The app's ⋮ menu and the Google Play
listing link to it, so keep it at that address, and change its date whenever the policy changes.

## Publishing it on GitHub Pages (once)

1. Create a public repository named `todoodles.github.io` in the free `todoodles` GitHub organization (a repo with that name only serves at the site root when its owner is called `todoodles`).
2. Copy everything in this folder into it, including `.nojekyll` and `.well-known/` (without `.nojekyll`,
   GitHub Pages hides folders that start with a dot).
3. In that repository: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Before the Play release

- Put the real application id in `add/index.html` (`PACKAGE`) and `.well-known/assetlinks.json`.
- Put the app signing key's SHA-256 in `.well-known/assetlinks.json`: Play Console → Test and release → App
  integrity → App signing. Until then, links open this page and its button opens the app.

## Moving to your own domain

Change `shareHost` in `app/build.gradle.kts` and publish this folder at the root of that domain.
