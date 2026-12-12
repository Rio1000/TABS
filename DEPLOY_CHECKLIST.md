# TABS deployment checklist

TABS ships as four separate pieces, and each one deploys a different way.
Work through the sections in order: the backend and the website have to be
live before the iOS app goes to review, because the app loads the live site.

| Piece | Where it lives | How it deploys |
|---|---|---|
| Website | repo root (`index.html`, `script.js`, `firebase-setup.js`, `styles.css`, …) | **GitHub Pages** from `main`, custom domain `tabsonfriends.com` (`CNAME`). Every push to `main` publishes. |
| Cloud Functions + database rules | `functions/`, `database.rules.json`, `reminder-messages.json` | **GitHub Actions** (`.github/workflows/deploy-functions.yml`) on push to `main` when those paths change, or by hand from Actions → *Deploy Firebase Functions* → *Run workflow*. Firebase project `tabs-4a0eb`. |
| iOS app | `ios/` (native Swift `WKWebView` wrapper, bundle id `com.tabsonfriends.app`) | Archive in **Xcode on a Mac** → App Store Connect. |
| Android / legacy app | `mobile/` (Expo) | `eas build --platform android`. Optional for launch. |

Shells: **PowerShell** = your Windows machine (git, Node checks). The Linux
deploy steps all run on the GitHub Actions runner, so nothing needs to be
run by hand on a server. TABS is hosted only on GitHub Pages + Firebase.

---

## 0. Blockers found while writing this (fix first)

- [ ] **Functions deploys are failing.** The last run on `main`
      (2026-11-24, commit `2bb2c6d`) stopped with
      `Runtime Node.js 20 was decommissioned on 2026-10-30`. Nothing in
      `functions/` or `database.rules.json` has reached production since
      2026-07-18. This branch moves the runtime to **Node.js 22**
      (`firebase.json`, `functions/package.json`, workflow). After merging,
      confirm the *Deploy Firebase Functions* run on `main` is green.
- [ ] **AdMob is still on Google's test IDs** (`ca-app-pub-3940256099942544…`)
      in `ios/TABS/Info.plist` (`GADApplicationIdentifier`) and
      `ios/TABS/WebViewController.swift` (`bannerAdUnitID`). Test ads earn $0.
- [ ] **Push your local Xcode project to GitHub.** The app icon and Swift
      package setup exist on your Mac but not in the repo yet (GitHub's
      `AppIconset` has only `Contents.json`, and `project.pbxproj` has no
      package references). Commit at least:
      - `ios/TABS/Assets.xcassets/AppIcon.appiconset/` (the 1024×1024 PNG)
      - `ios/TABS.xcodeproj/project.pbxproj`
      - `ios/TABS.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`

      Not `GoogleService-Info.plist`; it's gitignored on purpose. Check with
      `git status` that it isn't staged.

## 1. Before anything ships

- [ ] Everything you want live is merged to `main`. Pages and the functions
      workflow both deploy from `main` only.
      ```powershell
      git fetch origin
      git log --oneline origin/main -5
      ```
- [ ] No open PR you meant to include
      (https://github.com/Rio1000/TABS/pulls).
- [ ] Remember the repo root **is** the website: every file committed there is
      public at `https://tabsonfriends.com/<file>` (including `*.md` and
      `tabsfixes.patch`). Don't commit logs, keys, or exports to the root.
- [ ] `reminder-messages.json`: templates were only **appended**, never
      reordered or removed (clients send an index; see `SETUP.md`).

## 2. Firebase backend (functions + rules)

One-time (already done if earlier deploys worked, re-check if a deploy fails):

- [ ] Project `tabs-4a0eb` is on the **Blaze** plan.
- [ ] GitHub secret **`FIREBASE_SERVICE_ACCOUNT`** holds the full service
      account JSON (Settings → Secrets and variables → Actions).
- [ ] That service account has Cloud Functions Admin, Cloud Run Admin,
      Service Account User, Artifact Registry Administrator, Firebase Realtime
      Database Admin (or Editor).
- [ ] Old Twilio secrets (`TWILIO_*`) deleted; nothing reads them.

Every release:

- [ ] Merge to `main`, then open Actions → *Deploy Firebase Functions* and
      check the run is green. If no function/rules file changed, start it with
      *Run workflow*.
- [ ] In the run log, check: `Copied N reminder templates`,
      `rules syntax … is valid`, and all five functions deployed:
      `sendReminderPush`, `deleteAccount`, `disableAccount`,
      `sendFriendEventPush`, `reportUser`.
- [ ] Firebase Console → Functions shows those five on **Node.js 22**, and no
      stray `sendReminderSms`.

Optional local check before merging (PowerShell, needs Node 22):
```powershell
npm --prefix functions install
node functions/scripts/copy-reminder-messages.js
node -e "console.log(Object.keys(require('./functions/index.js')))"
Remove-Item functions/reminder-messages.json
```

## 3. Website (GitHub Pages)

- [ ] Actions → *pages build and deployment* for your `main` commit is green.
- [ ] `https://tabsonfriends.com` loads over HTTPS with no console errors.
- [ ] `https://tabsonfriends.com/firebase-messaging-sw.js` returns the worker
      (needed for web push).
- [ ] `/privacy`, `/terms`, `/support` load (App Store review opens these).
- [ ] Browsers cache `script.js` / `firebase-setup.js` (no version query on
      the `<script>` tags). Test in a private window, or hard-refresh
      (Ctrl+Shift+R).
- [ ] Smoke test on desktop and on iPhone Safari: sign up, log in
      (email, Google, Apple), add a person, edit an amount, currency
      conversion, send a friend request, accept it, send a reminder, Export
      Data, delete a test account.
- [ ] Firebase Console → Authentication → Settings → Authorized domains
      includes `tabsonfriends.com`.
- [ ] Web push: `FCM_VAPID_KEY` in `firebase-setup.js` is the real key (it
      is set) and a reminder actually arrives in a second browser.
- [ ] AdSense: site approved, GDPR consent message published (AdSense →
      Privacy & messaging). Until approval the landing shows the house card;
      that is expected.

## 4. Firebase console settings (one-time, check before launch)

- [ ] Project settings → General → Public-facing name = `TABS`.
- [ ] Authentication → Templates → Password reset uses the TABS wording from
      `SETUP.md` §2.
- [ ] Authentication → Sign-in method: Email/Password, Google, **Apple**
      enabled; Apple "OAuth code flow configuration" filled in (Team ID,
      Key ID, private key, Services ID).
- [ ] Cloud Messaging → APNs Authentication Key (`.p8`) uploaded.
- [ ] **User-report email alert** (required, App Store Guideline 1.2): Cloud
      Logging alert on `USER_REPORT` exists, and a test report reached your
      inbox. Delete the test reports from `reports/` afterwards. Steps in
      `SETUP.md` §1 D.

## 5. iOS app (Mac + Xcode)

Build setup:

- [ ] Swift packages added in Xcode, and the local project pushed (see §0).
- [ ] `GoogleService-Info.plist` for `com.tabsonfriends.app` is in the TABS
      target (it's gitignored, so it only exists on your Mac).
- [ ] `REVERSED_CLIENT_ID` from that plist matches the URL scheme in
      `Info.plist`.
- [ ] Signing & Capabilities: paid team selected; Push Notifications and
      Sign in with Apple listed.
- [ ] Real AdMob IDs swapped in (§0); `SKAdNetworkItems` list complete; the
      UMP `DebugSettings` block in `gatherConsentThenLoadAd()` is commented out.
- [ ] AdMob console: GDPR consent message published for the app.
- [ ] App icon is in the asset catalog and pushed (§0).
- [ ] Bump `MARKETING_VERSION` (currently `1.0`) and
      `CURRENT_PROJECT_VERSION` (currently `1`) for every upload after the
      first; App Store Connect rejects a reused build number.

Test on a **real iPhone** (push does not work in the simulator):

- [ ] Launch: no white flash, site fills the screen.
- [ ] Google sign-in and Apple sign-in both finish.
- [ ] Push: turn on notifications, receive a reminder from another account.
- [ ] Airplane Mode → "Can't reach TABS" screen → Retry works.
- [ ] Venmo / PayPal / Cash App / `mailto:` / `sms:` links open their apps;
      Privacy page links open in Safari.
- [ ] Export Data opens the share sheet (iPhone, and iPad where it's a
      popover).
- [ ] Delete account works for an Apple sign-in user (token revocation).
- [ ] Banner ad shows and the page insets for it.

Ship:

- [ ] Product → Archive → Distribute App → App Store Connect.
- [ ] App Store Connect: privacy nutrition labels declare AdMob's identifier
      and usage-data collection; ATT text in `NSUserTrackingUsageDescription`
      is accurate.
- [ ] Privacy policy URL `https://tabsonfriends.com/privacy`, support URL
      `https://tabsonfriends.com/support`.
- [ ] Review notes: a demo account, plus the native features (push, native
      Google/Apple sign-in, share-sheet export, offline screen) to answer a
      Guideline 4.2 "just a website" concern.
- [ ] Export compliance is pre-answered (`ITSAppUsesNonExemptEncryption = NO`).

## 6. Android / Expo (only if shipping Android now)

PowerShell, from the repo:
```powershell
npm install -g eas-cli
cd mobile
npx expo install
eas init        # writes extra.eas.projectId into app.json
eas build --platform android
```
- [ ] Push works on a real Android build (not Expo Go).
- [ ] Google sign-in is not available inside the Expo WebView; email/password
      is. Decide if that's acceptable for launch.

## 7. After launch

- [ ] Functions logs (Firebase Console → Functions → Logs) show no errors for
      the first reminders and friend requests.
- [ ] The report-alert email inbox is one you actually read daily.
- [ ] Rollback plan:
  - Website: revert the commit on `main` (`git revert <sha>`, push). Pages
    republishes in a minute or two.
  - Functions/rules: revert on `main`; the workflow redeploys the previous
    code. Don't remove or reorder `reminder-messages.json` templates in a
    revert.
  - iOS: the app loads the live site, so most fixes ship through the website
    without a new App Store build. Native fixes need a new build and review.
