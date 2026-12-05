# wordhunt-site

Public pages for **صيد الكلمات / Arabic Word Search** (iOS word search), served by GitHub Pages. Arabic, right to left.

- Landing: https://smdash.github.io/wordhunt-site/
- Support: https://smdash.github.io/wordhunt-site/support.html
- Privacy: https://smdash.github.io/wordhunt-site/privacy.html

The privacy policy must match the app's real data behaviour: Google AdMob (banner under the grid, an interstitial
between some finished puzzles, an optional rewarded video for extra hints), UMP consent and ATT (both deferred until
the first finished puzzle); no in-app purchase, no analytics, no account, no iCloud, everything else on-device.
Update it in the same release as any change, and keep it consistent with the App Store privacy label.

The contact address is filled in from an environment variable before publishing:

    CONTACT_EMAIL=you@example.com sh set-contact.sh

`app-ads.txt` is NOT here: it lives at the domain root in the `smdash.github.io` repo (account-wide, same publisher).
