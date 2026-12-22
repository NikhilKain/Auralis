# Auralis — Privacy Policy

**Last updated: 22 December 2026**

This Privacy Policy explains how the Auralis app ("Auralis", "we", "us") handles
information. Auralis is developed by Vythera.

By using Auralis you agree to this policy.

---

## Summary (plain English)

- Auralis shows synced lyrics in a floating overlay over your other apps.
- To know what song is playing, Auralis reads the **media playback notification**
  posted by your music app (song title and artist only).
- The song **title and artist** are sent to online lyrics providers to fetch
  matching lyrics. Nothing else from your notifications is read, stored, or sent.
- Auralis uses **Google Firebase Analytics** to collect anonymous, aggregated
  usage statistics so we can improve the app. These events contain **no lyrics,
  no song names, and no personal information**.
- Auralis reports an **anonymous device count** (a scrambled device ID, phone model,
  Android and app version, country) to the developer's own server. It never includes
  songs, artists, lyrics or notifications.
- **Crash logs** (optional, on by default) are saved only **on your phone**; nothing is
  sent unless you choose to share one.
- **Feedback** you choose to send from the app is stored on the developer's server so
  we can read it and reply.
- **Translation** (optional, Pro) happens **on your phone**; lyrics are not sent away
  to be translated.
- Auralis does **not** require an account, does **not** collect your name, email,
  contacts, location, photos, or files (unless you put them in feedback yourself), and
  does **not** sell your data.

---

## 1. Information Auralis accesses

### a) Media notification access (Notification Access permission)
Auralis uses Android's Notification Listener API **solely** to detect the
currently playing track. It reads the **ongoing media notification** to obtain:

- the **song title**,
- the **artist name**,
- playback position/duration and album artwork (shown only inside the overlay).

Auralis filters to **ongoing (media) notifications**. It does **not** read,
store, log, or transmit the content of your personal notifications (messages,
emails, etc.).

### b) Internet access
Auralis sends the **song title and artist** to third-party lyrics providers
(such as LrcLib, NetEase and KuGou) to fetch the matching lyrics. If you search for lyrics yourself ("Wrong lyrics?"), the words you type
are sent to the same providers. Most requests are encrypted
(HTTPS); two KuGou lookup addresses only work over plain HTTP, so for those the song
title and artist travel unencrypted.
Fetched lyrics are cached **locally on your device** to reduce network use.

### c) Draw over other apps (System Alert Window)
Used only to display the floating lyrics overlay on top of other apps. No data
is collected through this permission.

### d) Analytics (Firebase)
Auralis uses Google Firebase Analytics. It collects anonymous, aggregated data
such as: which features are opened, overlay shown/dismissed counts, and general
app-usage and stability data, along with a randomly generated app-instance
identifier and standard device/technical information (device model, OS version,
country/region). These events are **content-free** — they never include lyrics,
song titles, artists, or any personal identifier.

### e) Anonymous device count
So the developer can see how many phones use Auralis, the app sends a small
check-in when Auralis is in use (the app on screen or the overlay showing): when it
starts, every five minutes while in use, and when it stops. It contains a **SHA-256
hash** of the Android ID and package name (the ID itself never leaves the phone), a
random installation ID and session ID with the session's length, the phone's maker and
model, Android version and Auralis version. The server keeps the **country** of the
connection, not the IP address, city or region. It never includes songs, artists,
lyrics or notification content, and it is never used to switch the app off.

### f) Crash logs (on your device)
If Auralis crashes, it can save a crash log to your phone (Downloads/Auralis, or
the app's own folder on Android 9 and older). The log contains the app and Android
version, phone model, the technical error, and a list of recent app events (screens,
overlay state, which player app was active, whether lyrics were found). It contains
**no song titles, artists or lyrics**. Logs are **never sent automatically**: you can
share one yourself, and you can turn crash logs off in Settings → Help & support.

### g) Feedback and bug reports
"Send feedback" is a form inside Auralis. When you press Send, the server stores what
you entered (title, message, your email if you gave one, and any files you attached,
such as screenshots or a crash log) together with the Auralis version, your phone model,
the Android version and the country of the connection. Nothing is sent before you press Send.

### h) Music files (optional)
If you allow access to music files, Auralis reads lyrics stored inside the song
files on your device (and matching .lrc files). These are used only on your phone.

### i) Lyrics translation (optional, Auralis Pro)
Translation uses Google ML Kit, which runs **on your phone**: the lyrics are not sent to
a server to be translated. The first time a language is needed, its language file (about
30 MB) is downloaded from Google. ML Kit may send Google technical information about how
it is working (such as device model, app version, performance and errors), but not the
text. See https://developers.google.com/ml-kit/android-data-disclosure

### j) Update check
About once a day Auralis asks Google Play, on your phone, whether a newer version is out
and tells you if there is one. Nothing is sent to us.

---

## 2. Information we do NOT collect

Except for what you choose to type or attach in feedback (1(g)), Auralis does not
collect or process: your name, email address, phone number, contacts, precise or coarse location, photos, videos, personal files, health
data, financial data, or the contents of any non-media notification.

---

## 3. How information is used

- **Song title/artist** → to look up and display matching lyrics.
- **Anonymous analytics** → to understand feature usage and improve the app.

We do **not** use your data for advertising, and we do **not** sell or rent
data to anyone.

## 4. Data sharing

- **Lyrics providers** (e.g. LrcLib): receive only the song title and artist to
  return lyrics.
- **The developer's server**, hosted by **Supabase** (in India), receives the anonymous
  device count described in 1(e), what you choose to send in feedback described in 1(g),
  and the trial and purchase checks described below. Until 22 December 2026 this was
  hosted by Cloudflare. Older versions of Auralis still send to the Cloudflare address,
  which passes it on to Supabase.
- **Google ML Kit**: technical information about translation, described in 1(i).
- **Google Firebase (Analytics)**: processes anonymous usage data as our
  analytics processor. See Google's Privacy Policy: https://policies.google.com/privacy

We do not share data with any other third parties.

## 5. Data retention & storage

- Lyrics are cached **locally on your device** and are removed when you clear the
  cache (Settings → Lyrics → Clear lyrics cache) or uninstall the app.
- Anonymous analytics data is retained by Google Firebase per Google's standard
  retention settings.
- Auralis stores your **settings** (theme, colours, sizes, sync offset, etc.)
  locally on your device only.

## 6. Data security

Network requests use encryption in transit (HTTPS), except the two KuGou lyric
lookups described in 1(b). No account or password is required or stored.

## 7. Children's privacy

Auralis is not directed at children under 13 and does not knowingly collect
personal information from children.

## 8. Your choices

- **Revoke Notification Access** anytime: Android Settings → Notifications →
  Notification access → turn off Auralis. (The app cannot detect songs without it.)
- **Revoke "Display over other apps"** anytime in Android Settings.
- **Clear cached lyrics** in the app's Settings.
- **Turn off crash logs** in Settings → Help & support, and delete saved logs from
  Downloads/Auralis.
- **Opt out of analytics**: uninstalling the app stops all analytics collection.

## 9. Changes to this policy

We may update this policy. Material changes will be reflected by the "Last
updated" date above.

## 10. Contact

Questions about privacy? Contact us at: **narzo9990@gmail.com**

Developer: Vythera


## Auralis Pro, purchases and the free trial

Auralis Pro and tips are bought through Google Play, which handles the payment; Auralis and Vythera never
see payment details. The 7-day trial is checked once with the developer's server using the same SHA-256
hash of the Android ID and package name as the device count, so it can be used only once per phone. The
server stores that hash and the trial start date only.

To confirm a Pro purchase is genuine, the app sends the developer's server the purchase token Google Play
gives for that purchase, the product bought, the same device hash, and a Google Play Integrity result
(Google's signed answer to whether this is the unmodified Auralis app from Google Play on a genuine Android
device). The server passes the token and the Integrity result to Google to check them, then sends the app a
signed Pro pass for that device. It stores only a hash of the purchase token, the device hash and the date
first seen, to limit how many phones one purchase can unlock. Google Play's signed receipt and the Pro pass
are kept on your phone. A refunded purchase stops unlocking Pro.

## Glass widget, lock screen lyrics and backups

A photo picked for the glass widget becomes the home screen wallpaper, and a copy stays in the app's private
storage. Lock screen lyrics are shown on the phone only. Backups (settings and saved lyrics) are files you save yourself. None of
these are sent anywhere. With Auralis Pro, lyrics are kept on the device until you clear them.
