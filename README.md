# IISER Pune student app

An Android app for IISER Pune students. It keeps your timetable, deadlines, exams, attendance, marks, I-Card and campus contacts in one place, and works offline once it is set up.

Made by **Arpit Bhagwat Malode** (20241058), BS-MS student.
Questions and suggestions: [**iiserpuneapp@gmail.com**](mailto:iiserpuneapp@gmail.com)

This repository is where the app and its timetable updates are published. **Download the app only from here.**

## What the app does

- Your class timetable for the semester, with your lab day, room changes and rescheduled classes
- Next class, today's classes and a to-do list on the home screen
- Deadlines for assignments, quizzes, reports and meetings, plus registration and add/drop dates from the academic calendar
- Mid-sem and end-sem exam schedules for your courses
- Attendance from the portal's Excel report, with "Did you attend?" reminders after class if you want them
- Marks with weightages and best-of-N quizzes
- Free LHC rooms right now, worked out from the timetable
- Your I-Card, profile, CV and documents
- Emergency contacts, the notice board and the ERP portal
- Reminders before classes, deadlines and exams
- Home-screen widgets: to-do, deadlines, next class, calendar and free rooms

## Requirements

- Android 7.0 or newer
- About 1 MB of space
- Internet only for updates and the portals; everything else works offline

## How to install

1. On your phone, open this page and download the newest file named `IISER-App-v….apk` (the highest version number).
2. Open the downloaded file from the notification or from your Files app.
3. Android will say your browser or Files app is not allowed to install apps. Tap **Settings**, turn on **Allow from this source**, then go back.
4. Tap **Install**.
5. Play Protect may show "Play Protect hasn't seen this app before". This appears for every app installed outside the Play Store. Tap **Scan app** (or **More details**, then **Install anyway**). The scan sends the app to Google to check for malware and the message goes away.
6. Open the app.

If you already have the app, **you don't need to uninstall anything.** New versions install over the old one and keep all your data.

## First-time setup

1. **My Courses**: pick the courses you are registered for. Your timetable, exams and attendance follow from this.
2. **Lab day**: if a course has batch-wise labs, choose your day.
3. **My Profile** (optional): your name, a username for the home screen, and a profile picture. You can pick one of 25 avatars or a photo from your gallery.
4. **I-Card** (optional): add photos of the front and back of your ID card.
5. **Settings → Reminders** (optional): turn reminders on. The phone will ask for permission to show notifications.

The app asks for each permission only when you switch on the feature that needs it.

## Updates

The app checks this page for updates at most once an hour, and only when you open it. When something new is available, a card appears on the home screen and a red dot appears on More.

- New timetable, calendar or exam schedules download inside the app. You don't install anything.
- A new app version downloads inside the app, then Android asks you to confirm the install.

To check by hand: More → Updates → Check now.

## Your data and privacy

**Everything you enter stays on your phone.** The app has no account, no server and no login of its own, and it does not collect analytics, track you or show ads.

- Portal passwords, if you save them, are encrypted with an AES-256 key that lives in Android's secure hardware storage on your phone. Nobody else can read them, including the developer and other students. They are never sent anywhere except to the portal you are logging into. The app has no password recovery, so if you forget a password, reset it on the portal itself.
- Your profile, CV, documents, I-Card and photos are private. They leave your phone only when you tap Share or Export yourself.
- Backups (Settings → Data) are a file saved where you choose. Saved passwords are never included.
- Android cloud backup is switched off for this app, so nothing is copied to Google Drive automatically.
- The ERP, attendance portal and notice board open inside the app exactly as they would in a browser. The app never weakens security checks. If a portal has a certificate problem, the app tells you instead of going around it.
- Uninstalling deletes everything the app stored. Make a backup first if you want to keep your data.

The only things the app downloads from the internet are updates from this page and the portals or links you open.

## Permissions and why they're needed

| Permission | Why |
|---|---|
| Internet | Updates from this page; the portals you open |
| Show notifications | Reminders and "Did you attend?" (only if you turn them on) |
| Alarms and reminders | Reminders at the exact minute, and Do Not Disturb at class start and end |
| Do Not Disturb access | Silence the phone during classes (off by default) |
| Run at startup | Set reminders and widgets again after the phone restarts |
| Install apps | Install new versions of this app that you downloaded from inside it |

The app does not ask for your camera, location, contacts, SMS, call logs or microphone. Photos for the I-Card and profile come through Android's own photo picker, so the app sees only the picture you choose.

## How the app is kept safe

- Every version is signed with the same private key, which only the developer holds. Android refuses to install a changed copy over the real app, because a changed copy can't carry the same signature.
- Each update file on this page carries a digital signature (ECDSA P-256). The app checks it before using anything, so a file that was edited or made by someone else is rejected.
- The update file includes a SHA-256 fingerprint of the new APK. The app compares the downloaded APK with it and refuses to install a mismatch.
- The signing keys are not in this repository. Even someone who got into it could not publish an update the app would accept.

### One thing to watch for

Anyone can copy an APK and pass it around, and a modified copy can be installed on a phone that never had the real app. If someone sends you "the IISER app" on WhatsApp or anywhere else, **delete it and download it from this page instead.** **Never type your portal passwords into a copy from anywhere else.**

To check that your copy is genuine, its signing certificate SHA-256 fingerprint is:

```
9b42eccb9dee0670b2690b14e33a0a588d66815c27b16208df693cf31fabd51b
```

App inspector tools such as App Manager (free, on F-Droid) show this under the app's signatures.

## Moving to a new phone

1. On the old phone: Settings → Data → Backup, and save the file somewhere you can reach from the new phone (Drive, email to yourself, a pen drive).
2. Install the app on the new phone from this page.
3. Settings → Data → Restore, and pick the file.

Saved portal passwords are not in the backup. Enter them again on the new phone.

## Coming changes to installing apps on Android

Google is adding a rule that apps installed outside the Play Store must come from a verified developer. It starts in Brazil, Indonesia, Singapore and Thailand from 30 September 2026 and reaches other countries, including India, in 2027 or later. Nothing changes for you before that.

Phones that already have the app keep working. If the app isn't registered by then, a new install will need a one-time setting on the phone that allows apps from unverified developers. This page will have step-by-step instructions when the rule reaches India.

## Common questions

**Play Protect says "App blocked to protect your device". What do I do?**
Don't try to get around it. Send a screenshot to [**iiserpuneapp@gmail.com**](mailto:iiserpuneapp@gmail.com).

**The timetable says class times are not released yet.**
The institute hasn't published the timetable for the new semester. The app updates by itself once the timetable is posted here.

**I don't see my course.**
Check My Courses. If the course is missing from the list, email [**iiserpuneapp@gmail.com**](mailto:iiserpuneapp@gmail.com) with its code.

**A free room shown in the app is locked.**
Free rooms are worked out from the official timetable. Extra classes, events and locked doors don't appear in it.

**Do I need the internet?**
Only for updates and the portals. Your timetable, deadlines, marks and everything else work offline.

## Feedback

Found a bug or have an idea? Email [**iiserpuneapp@gmail.com**](mailto:iiserpuneapp@gmail.com), or use Settings → Suggestion & Feedback in the app.

---

App by **Arpit Bhagwat Malode** · [**iiserpuneapp@gmail.com**](mailto:iiserpuneapp@gmail.com)
