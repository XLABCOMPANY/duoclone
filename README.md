<p align="center">
  <img src="docs/assets/icon-192.png" width="96" height="96" alt="Duo Clone app icon">
</p>

<h1 align="center">Duo Clone</h1>

<p align="center">
  The official developer repository for Duo Clone, an Android app cloner for running multiple accounts of the same app on one phone.
</p>

<p align="center">
  <a href="https://xlabcompany.github.io/duoclone/"><img src="https://img.shields.io/badge/developer%20page-xlabcompany.github.io%2Fduoclone-00a95c" alt="Developer page"></a>
  <img src="https://img.shields.io/badge/platform-Android%206%20to%2017-0e2a1f" alt="Platform: Android 6 to 17">
  <a href="https://play.google.com/store/apps/details?id=com.xlab.duoclone&amp;referrer=utm_source%3Dgithub.com%26utm_medium%3Dweb%26utm_campaign%3Dduoclone%26utm_content%3Dbadge"><img src="https://img.shields.io/badge/official%20channel-Google%20Play-ff48b0" alt="Official channel: Google Play"></a>
</p>

---

Duo Clone lets you clone an app you already use, sign in with a different account in each copy, and keep work, personal and shop accounts apart. It is developed by [XLAB](https://xlabcompany.com/). This repository holds the developer page, the release notes and the developer notes, and it is the place to report bugs.

> **Official channel.** Duo Clone is [published on Google Play](https://play.google.com/store/apps/details?id=com.xlab.duoclone&referrer=utm_source%3Dgithub.com%26utm_medium%3Dweb%26utm_campaign%3Dduoclone%26utm_content%3Dreadme), its official channel. This page does not offer an APK download.

## What Duo Clone does

- **Clones apps you already have**, so you can use multiple accounts of the same app at the same time.
- **Groups copies by Account.** Apps in the same Account share one Google sign-in; a new Account gets its own.
- **Private Space** hides copies behind a fingerprint or PIN lock.
- **Encrypted backup** saves a copy to a password-protected file you can restore later.
- **Memory and storage per copy**, with force stop and clear cache.
- **Quick switch** between running copies from a quiet notification or a floating bubble.
- **Custom icon and name** for each copy, to keep it private on your home screen.
- **Account names and colors**, so each group of copies is easy to tell apart.
- **Bulk clone** makes copies of several apps in several accounts in one step.
- **Any account number**: add an app straight into account 70 without making the ones before it.
- **Bulk actions**: select many clones or accounts and stop, clear, reset or delete them in one step.
- **Apps with only 32-bit code** run in a clone through a small free helper.
- **23 languages**, with light and dark themes.

Good to know: apps that ask not to run in a virtual space cannot be cloned, including many banking and payment apps. Copies keep accounts apart but share one Android user ID, so they are separate logins, not a security sandbox. Google sign-in inside copies uses [microG](https://github.com/microg/GmsCore), an open-source project under the Apache License 2.0.

## Latest release

**Version 0.2.1 (build 89), 21 December 2026**

- Open all: open the copies in an account one after another.
- Proxies: set a SOCKS5, HTTP or HTTPS proxy for an account. This needs Plus, Unlimited or the one-time Proxies purchase. A gift code for Plus or Unlimited includes proxies. Plus days from invites include them too. Proxies from a gift code or from invite days end when the plan or the days end.
- VPN apps now work in copies. A VPN covers the copies of one account.
- Notifications use the app language.
- Fixed a fault that could stop the internet of clones after a proxy was saved.
- Fixes for apps that stop or behave wrongly in copies.

The full list for this version is in the changelog.

Every version, newest first: [Duo Clone changelog](https://xlabcompany.github.io/duoclone/changelog/).

## Developer notes

How an Android app cloner works underneath, written by the developer:

- [REQUIRE_SECURE_ENV: how an Android app opts out of app cloners](https://xlabcompany.github.io/duoclone/notes/require-secure-env/)
- [How app copies stay separate, and where the limits are](https://xlabcompany.github.io/duoclone/notes/how-app-copies-stay-separate/)
- [What Android 15 and 16 changed for app cloners](https://xlabcompany.github.io/duoclone/notes/android-15-16-app-cloners/)
- [Shipping microG inside an app cloner: licence, Accounts and limits](https://xlabcompany.github.io/duoclone/notes/microg-in-an-app-cloner/)
- [Chunked backup encryption: why large clone backups failed and how Duo Clone fixed it](https://xlabcompany.github.io/duoclone/notes/chunked-backup-encryption/)
- [Push notifications in app copies, including copies you have closed](https://xlabcompany.github.io/duoclone/notes/push-notifications-in-app-clones/)
- [Choosing honest foreground service types in an app cloner](https://xlabcompany.github.io/duoclone/notes/foreground-service-types-app-cloner/)
- [Fingerprint and face prompts inside an app copy: why they did not show and what changed](https://xlabcompany.github.io/duoclone/notes/biometric-prompts-in-app-clones/)
- [Keeping the copy number in order next to right-to-left text](https://xlabcompany.github.io/duoclone/notes/copy-number-right-to-left-text/)
- [What happens when an app crashes inside an app cloner](https://xlabcompany.github.io/duoclone/notes/when-a-cloned-app-crashes/)

## Guides on duoclone.com

The notes above are written for developers. If you use Duo Clone rather than build on Android, [duoclone.com](https://duoclone.com/) has the plain-language version: start with [a short explanation of what an app cloner is](https://duoclone.com/blog/what-is-app-cloner/), then follow [a walk-through of cloning an app for the first time](https://duoclone.com/blog/clone-app-android/). Before you rely on a copy, it is worth reading [how to keep a copy's data safe with a backup](https://duoclone.com/blog/backup-restore-cloned-app/), and if your phone slows down, there are [tips for keeping battery and memory use down](https://duoclone.com/blog/cloned-apps-battery-ram/). Every screen and button is covered, in the app's own words, in the [step-by-step user guide](https://duoclone.pages.dev/).

## Report a bug or suggest an idea

[Open an issue](https://github.com/XLABCOMPANY/duoclone/issues) and include:

1. Your phone model and Android version.
2. The app you were cloning, and its version if you know it.
3. What you did, what you expected, and what happened instead.

You can also turn on crash reports in Duo Clone's Settings; they help us find problems with specific apps faster.

## Privacy

What Duo Clone collects and why is set out in the [privacy policy](https://duoclone.com/privacy/). The installed-app list Duo Clone shows never leaves your phone, and crash reports are sent only if you turn them on.

## About this repository

The site in `docs/` is published with GitHub Pages at [xlabcompany.github.io/duoclone](https://xlabcompany.github.io/duoclone/). It is plain HTML and CSS generated by the scripts in `src/` (`python3 src/build.py`, then `python3 src/covers.py` and `python3 src/og.py` for the drawings and share images). Fonts are Bricolage Grotesque and Be Vietnam Pro under the SIL Open Font License 1.1 (`docs/assets/fonts/LICENSES.txt`).

---

Duo Clone is developed by [XLAB](https://xlabcompany.com/). Duo Clone is not affiliated with any app it can clone.
