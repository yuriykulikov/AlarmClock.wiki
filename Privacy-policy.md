# Privacy Policy for Simple Alarm Clock

**Effective Date:** November 23, 2026

This Privacy Policy applies to the **Simple Alarm Clock** (`com.better.alarm`) and **Simple Alarm Clock Premium** (`com.premium.alarm`) mobile applications for Android, developed and maintained by **Yuriy Kulikov** ("we", "us", or "our").

## 1. Overview & No Data Collection
Simple Alarm Clock is an open-source, offline-first alarm clock application designed to operate without collecting personal data.

* **No Data Collected:** We do not collect, transmit, store on external servers, sell, or share any personal or usage data from users of the application.
* **No Accounts:** The app does not require registration, login, or any personal information (such as your name, email address, or phone number) to function.
* **No Advertising or Analytics:** The app contains no advertisements, no ad networks, and no third-party analytics or behavioral tracking SDKs.
* **Local Storage Only:** All alarm schedules, labels, snooze durations, volume fade-in settings, theme customizations, and preferences are stored exclusively in local storage on your device. This data never leaves your device unless you explicitly use Android's built-in system backup (such as Google Android Auto Backup).

## 2. Android Permissions Used
The application requests only the system permissions necessary to deliver core alarm clock functionality:

* **Exact Alarms (`SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM`):** Used to schedule and trigger alarms at the exact times you set.
* **Notifications & Full-Screen Alerts (`POST_NOTIFICATIONS` / `USE_FULL_SCREEN_INTENT`):** Used to display upcoming alarm notifications and show the ringing alarm screen over the lock screen.
* **Foreground Service, Wake Lock & Keyguard (`FOREGROUND_SERVICE` / `WAKE_LOCK` / `DISABLE_KEYGUARD`):** Keeps the device awake and plays alarm audio reliably without interruption from system power-saving modes.
* **Run at Startup (`RECEIVE_BOOT_COMPLETED`):** Automatically restores your active alarms after your device restarts.
* **Read Audio / External Storage (`READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`):** Used only when you manually select a custom ringtone or audio file from your device. The app accesses only the selected audio file and does not scan, index, or upload your media files.
* **Vibration (`VIBRATE`):** Used to vibrate the device when an alarm rings.

## 3. App Distribution & Third-Party Platform Services
Simple Alarm Clock is distributed through Google Play and F-Droid, and its source code is publicly available under the Apache 2.0 License at [https://github.com/yuriykulikov/AlarmClock](https://github.com/yuriykulikov/AlarmClock).

* **Google Play & Paid Version (`com.premium.alarm`):** If you download the app or purchase **Simple Alarm Clock Premium** via Google Play, Google LLC processes the download and payment transaction under the [Google Privacy Policy](https://policies.google.com/privacy). We do not receive or store your payment card or billing details.
* **User-Initiated Support Emails:** If you choose to contact us by email to report a bug or request a feature, we receive your email address and the contents of your message. We use this information solely to respond to and resolve your request.

## 4. Data Retention and Deletion
Because all application settings and alarm records reside solely on your device:

* You can delete individual alarms or change preferences directly within the app at any time.
* You can permanently erase all app data by clearing the app's storage in **Android Settings > Apps > Simple Alarm Clock > Storage** or by uninstalling the application.
* Support emails sent to us are retained only as long as necessary to address your inquiry and are deleted afterward upon request.

## 5. Children's Privacy & Google Play Families Policy
Simple Alarm Clock is suitable for all ages ("Everyone") and complies with the Google Play Families Policy. The application does not knowingly collect personal information from children or any other users.

## 6. Your Rights Under GDPR
Under the European Union General Data Protection Regulation (GDPR), users in the European Economic Area (EEA) and the United Kingdom have the right to request access to, rectification of, or erasure of their personal data, as well as the right to restrict or object to processing. Because Simple Alarm Clock does not collect or store user data on external servers, we hold no personal data about app users unless you have emailed us directly. You may contact us at any time regarding any support correspondence or privacy questions.

## 7. Changes to This Privacy Policy
We may update this Privacy Policy periodically to reflect updates to the application or changes in platform requirements. The updated version will be published at [https://github.com/yuriykulikov/AlarmClock/wiki/Privacy-policy](https://github.com/yuriykulikov/AlarmClock/wiki/Privacy-policy) with a revised effective date.

## 8. Contact Information (Data Controller)
For any questions regarding this Privacy Policy or the application's privacy practices, please contact the developer:

* **Developer:** Yuriy Kulikov
* **Issue:** Raise an issue in [https://github.com/yuriykulikov/AlarmClock/issues](https://github.com/yuriykulikov/AlarmClock/issues)
* **Email:** Using the application feedback menu
* **Source Code:** [https://github.com/yuriykulikov/AlarmClock](https://github.com/yuriykulikov/AlarmClock)