# ShiftVault Privacy Policy

**Effective date:** 14 December 2026 (version 1.5.0)
**App:** ShiftVault (`com.oakbyte.shiftvault`)
**Developer:** Oakbyte
**Contact:** oakbytesupport@gmail.com

## The short version

ShiftVault has no account and no ShiftVault server. Oakbyte does not receive your shifts, pay rates, notes, photos or backups, and the app contains no advertising or marketing analytics. Your data stays on your phone unless you export, share or back it up yourself.

Two Google components inside the app do talk to Google, and we describe them plainly below: **Google ML Kit** (text recognition for the optional roster photo import) can send anonymous technical diagnostics to Google, and **Google Play Billing** handles purchases.

## What is stored, and where

Everything you enter (shifts and shift templates, rotations, job and pay-rate settings, allowances, notes, leave balances, alarm settings and preferences) is stored on your device in the app's private storage. Oakbyte has no access to it and cannot see, retrieve or restore it for you.

Android's own cloud backup and device-to-device transfer are switched off for this app, so Android does not copy ShiftVault's data to your Google account. You move data only through the in-app backup and export tools.

## What Oakbyte does not collect

- No personal information (name, email, phone number, address)
- No account credentials: the app has no sign-up or login
- No location data
- No contacts or messages
- No advertising ID and no advertising or marketing analytics SDKs
- No crash reports or usage statistics sent to Oakbyte

## Google ML Kit (roster photo import)

The optional roster photo import reads text from an image you choose or photograph. The text recognition model is bundled inside the app and runs on your phone. ShiftVault does not upload the image and Oakbyte never receives it.

Google's ML Kit SDK, however, documents that it collects certain technical data for diagnostics and usage analytics: device information (such as manufacturer, model and OS version), app information (package name and version), per-installation identifiers that are not intended to uniquely identify a user or physical device, performance metrics (such as latency), API configuration (such as image format and resolution), feature input and output sizes, event types and error codes. According to Google, this data is encrypted in transit and is not transferred to third parties. It does not include the content of your images or roster. Google describes this at https://developers.google.com/ml-kit/android-data-disclosure . Oakbyte does not receive this data. If you do not use the roster photo import, this feature is not used.

## Purchases (Google Play Billing)

ShiftVault Pro (a one-time purchase) and optional tips are processed by Google Play. Payment details are handled by Google and Oakbyte never receives your card number or payment credentials. Google may tell Oakbyte only what is needed to confirm that a purchase exists (such as the product and order status). The 14-day Pro trial runs inside the app and does not need a card. This is why the app includes the internet permission. Google's privacy policy: https://policies.google.com/privacy

## Permissions the app uses

None of these send data to Oakbyte.

- **Notifications**: to show shift alarm notifications.
- **Exact alarms and full-screen intent**: so a shift alarm can ring at the right time and appear over the lock screen.
- **Vibration, wake lock, foreground service and run at startup**: so alarms can vibrate and ring, and are rescheduled after the phone restarts.
- **Calendar (read and write)**: used only if you turn on the optional calendar sync, which is off by default. When on, ShiftVault writes your shifts as events to a calendar you choose, and can remove them again. Nothing is read from or sent to Oakbyte.
- **Internet and network state**: used by Google Play Billing and the ML Kit components described above. ShiftVault itself sends no shift, pay or personal data to Oakbyte.
- **Camera and photos**: ShiftVault does not hold the camera or photo permission. For roster photo import it uses Android's system camera or picker, and receives only the image you choose.

You can refuse or revoke permissions in Android Settings. The calendar and earnings features keep working, but alarms may not ring.

## Backups and exports you control

- **On-device snapshots**: ShiftVault keeps rolling backup snapshots inside the app's storage on your phone. They leave the device only if you export them.
- **Folder backup**: if you turn on automatic backup you choose the folder with Android's system file picker. That folder could be on the phone, an SD card or inside another app you already use (for example a cloud-storage app). ShiftVault only writes the backup file there. If that folder syncs to a cloud service, that service's own privacy policy applies to the copy it holds.
- **Manual export and sharing**: backup files, CSV, calendar (.ics) and PDF exports are created only when you tap export or share, and go only where you send them. A password-encrypted backup option exists; keep the password safe because Oakbyte cannot recover it. Normal exports are not encrypted.

## Children

ShiftVault is a work-schedule and earnings-estimate tool for adults. It is not directed at children.

## Security

Your data is protected by your device's own security (screen lock and Android's app sandbox). Backup files you export are as secure as the place you store them. Earnings figures in the app are estimates from the rates and rules you enter, and are not payroll, tax or legal advice.

## Deleting your data

Oakbyte holds no copy of your data, so there is no account to delete and nothing to erase on a server. To delete everything ShiftVault stores, clear the app's storage in Android Settings or uninstall the app. Also delete any backup or export files you saved elsewhere, and any events you chose to write to your calendar (the app can remove the ones it added).

## Changes to this policy

If a future version changes how data is handled, this policy will be updated before that version is released, with a new effective date. The current version is always available at the privacy policy URL on the app's Google Play listing.

## Contact

Questions about this policy or your data: **oakbytesupport@gmail.com**
