# Hover Phone: headset app for app reviewers

The Hover Phone phone app (Google Play, `com.orderecm.hoverphone.phone`) mirrors an Android phone to the Hover Phone headset app. The headset app is not yet in the Meta Horizon Store. This page lets a reviewer test every feature **without a headset**: the headset app also runs on an ordinary Android phone, tablet or emulator.

**Download:** [hoverphone-headset-0.9.0.apk](https://github.com/saadh2021/hoverphone-reviewer/releases/download/v0.9.0/hoverphone-headset-0.9.0.apk)

**Video (2:50):** [how Hover Phone uses screen sharing and the accessibility service](https://saadh2021.github.io/hoverphone-reviewer/hoverphone-permissions.mp4). It was filmed on two emulators on a busy PC, so the delay it shows is longer than normal.

There is no account, sign-in or payment.

## What you need
- **Device A:** an Android 11 or later phone with Hover Phone from Google Play.
- **Device B, in place of the headset:** a second Android device with Android 12L (API 32) or later. A tablet held sideways is best.
- Both on the same Wi-Fi network, not a guest network, with any VPN off.

## Set up
1. On device B, download the APK above and install it. Allow installs from your browser if Android asks.
2. Open Hover Phone on device B and select **I have the phone app**. Leave it open.
3. Open Hover Phone on device A. Tap device B's name in the list, then **Connect**.
4. Follow the prompts on device A and allow screen sharing. If Android offers a choice, share the entire screen.
5. On device B, select **Accept**. Device A's screen appears there.

If device B is not listed, check that Hover Phone is open on it and that both devices are on the same Wi-Fi.

## Test each feature
Each feature is turned on from the mirroring screen in the app on device A.

- **Control (accessibility service).** Under **Control from your headset**, tap **Turn on**. Read the disclosure, then tap **Agree and open settings**. Tap **Hover Phone control** (under **Installed apps** if it is not in the list), turn on the top switch and tap **Allow**. Then, on device B:
  - tap, press and hold, and drag on the mirrored picture;
  - use **Back**, **Home** and **Recent apps** beside the picture;
  - tap a text field in the picture and use the **Keyboard** button to type.
- **Phone sound (microphone permission, used only for the sound apps play).** Under **Phone sound in the headset**, tap **Turn on** and allow the permission. Play a video on device A: the sound plays on device B. Some apps block sound sharing.
- **Notifications (notification access).** Under **Notifications in your headset**, tap **Turn on**, then **Agree and open settings**. Turn on the top switch and tap **Allow**. Send device A a message: it pops up on device B for a few seconds.
- **Foreground service.** While mirroring, device A shows the notification "Showing your screen in the headset", with **Stop**.
- **Stop.** Tap **Stop mirroring** in the app, **Stop** on the notification, or **Disconnect** on device B.

Contact: support@orderecm.com. [Privacy policy](https://saadh2021.github.io/hoverphone-privacy/)
