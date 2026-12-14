# Money

A phone money app: pay from shift times, spending by category with budgets and bills,
savings, term deposits and a first home deposit goal.

## Privacy
- Everything you enter stays in this phone's browser storage. Nothing is sent anywhere.
- With a passcode set, records are encrypted (AES-GCM) with a key that only the passcode, or Face ID, can unlock. The passcode itself is never stored.
- Backups saved while the passcode is on are encrypted too.
- This repository holds only the app's code, never anyone's data.

## Install on iPhone
Open the GitHub Pages address in Safari, tap Share, then Add to Home Screen.
`sw.js` keeps it working offline. When `index.html` changes, bump `VERSION` in `sw.js`.
