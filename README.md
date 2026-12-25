# Drinking Game for Android TV

Shows your drinking-game rules on the TV, in time with whatever you are watching. You pick the rules on your phone.

**[Download the newest version](https://raw.githubusercontent.com/GizmoPickle/drinking-game-tv/main/drinking-game-10.apk)**

## Install

You need an Android TV or Google TV (Android 9 or later) and a computer on the same Wi-Fi with
[adb](https://developer.android.com/tools/releases/platform-tools).

1. On the TV, open Settings > System > About and press OK on the "build" line 7 times.
2. In Settings > System > Developer options, turn on USB debugging or Wireless debugging, and connect with `adb`.
3. On the computer, in the folder with the download:

```
adb install -r drinking-game-10.apk
adb shell appops set au.drinkinggame.tv SYSTEM_ALERT_WINDOW allow
adb shell appops set au.drinkinggame.tv REQUEST_INSTALL_PACKAGES allow
adb shell cmd notification allow_listener au.drinkinggame.tv/au.drinkinggame.tv.SessionAccessService
```

These let it show popups over other apps, update itself, and see what is playing. Turn debugging off afterwards.

4. Open Drinking Game on the TV and scan the code with your phone.

You need a free OpenSubtitles key; an Anthropic key is optional. Both are entered on your phone and stay on your TV.

## Updates

The phone page tells you when there is a new version. Tap **Update the TV app**.

Please drink responsibly.
