# daniilique.github.io

The download page of [Splitframe](https://github.com/Daniilique/Splitframe) for the computer: https://daniilique.github.io

- One page, no build step. GitHub Pages serves the `main` branch.
- It has no link to the source code or the Android app: the app on Google Play opens this page, and it should offer only the computer program.
- The links in `index.html` work as they are. A script then moves them to the newest release, so a new version needs no change here.
- The Android app shows this address (`COMPUTER_PAGE` in its MainActivity.kt), so keep it working.
- `privacy.html` is the only full copy of Splitframe's privacy policy, for the app and the computer program. Change its date with it.
- `SpaceGrotesk.ttf` is under the SIL Open Font License (`SpaceGrotesk-OFL.txt`).

## Languages

The English texts are in `index.html`; the others are in `texts.js`, by the names in the `data-t` attributes. The page picks the browser's language; `?lang=de` in the address or the list at the top picks another. When an English text changes, change it in `texts.js` too. `privacy.html` is only in English.
