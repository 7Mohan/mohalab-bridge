# MohaLab Bridge Privacy Policy

Last updated: 30 November 2026

MohaLab Bridge ("Bridge") is made by Mohamed Bashir Ali (developer name on Google Play: Moha Dev). This policy explains what Bridge sends from your phone, why, and what stays on it.

## What Bridge does

Bridge starts a service on your phone, using Android's wireless debugging or root, that gives apps you approve permission to run system commands. You decide which apps get access, and you can take it back at any time.

## What stays on your phone

Bridge never sends these anywhere:

- The list of apps on your phone, and which of them you allowed or denied.
- The activity log: which app ran which command, and when.
- Your settings, hiding lists, firewall rules and accessibility choices.
- The wireless debugging pairing code. The accessibility helper reads it from the Settings screen and passes it straight to Bridge on the same phone.
- The output of any command an app runs through Bridge.

## What Bridge sends, and why

**1. App settings check.** Up to a few times a day, Bridge asks our server (mohalab-bridge-admin.mohalab-bridge-admin.workers.dev, run on Cloudflare) whether there are news, update notes or setting changes for your version. With that request it sends:

- A random ID created when you first open Bridge. It is not linked to your name, Google account, phone number or advertising ID, and clearing Bridge's data makes a new one.
- Bridge's version number, and whether this is a new install.
- Your phone's maker and model, its chip maker and model, and its Android version.
- The language Bridge is set to.

Our server also records your country, which Cloudflare works out from your IP address. The IP address itself is not saved.

We use this to count how many phones use each version and country, to see which phone models have trouble starting Bridge, and to send the right messages to the right version.

**2. Notifications.** Bridge uses Firebase Cloud Messaging (Google) to receive announcements and update notes. Firebase gives Bridge a notification token, and Bridge subscribes to two groups: "all users" and "users of this version". Google's handling of this data is covered by Google's privacy policy: https://policies.google.com/privacy

**3. More apps and the contributors list.** When you open the More apps list or the credits, Bridge downloads public files directly from GitHub. GitHub sees your IP address and the public file requested. Bridge sends it nothing else.

**4. Links you open.** Telegram, TikTok, our website, GitHub and the Play Store open in your browser or in their own apps only when you tap them.

## What Bridge does not do

- No ads, and no advertising or analytics SDKs.
- No selling or sharing of data with anyone for marketing.
- No collection of your name, email, phone number, contacts, photos, messages, location or files.
- Bridge does not read other apps' screens. Its two optional accessibility helpers act only on the Android Settings pairing dialog and the "Allow wireless debugging on this network?" prompt, and only after you turn them on.

## How long data is kept

The record for a phone (section 1) is deleted 12 months after that phone last checked in. Daily activity counts are deleted after 90 days. Totals that cannot point to a single phone, such as "number of phones on version 1.0.2", may be kept longer.

## Your choices

- To stop the settings check and notifications, block Bridge's network access or uninstall it. Bridge keeps working without the internet.
- To get a new random ID, clear Bridge's data in Android Settings.
- To have your phone's record deleted sooner, email us your phone model and roughly when you installed Bridge, and we will remove the matching record.

## Children

Bridge is a tool for adults who manage their own phones. It is not made for children under 13 and does not knowingly collect their data.

## Changes

If this policy changes, the new version will be posted here with a new date. Big changes will also be announced inside Bridge.

## Contact

Email: 3mohabashir@gmail.com
Telegram: https://t.me/Mohagaminglab
