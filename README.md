# Google TV, Android TV & Fire TV — Safe Debloat Reference List (No Root)

A curated, non-destructive ADB debloat reference for **Google TV**, **Android TV** (TCL, Sony, Hisense, Chromecast, onn), and **Amazon Fire TV / Firestick**. Every command uses user-level disable/uninstall (`pm uninstall -k --user 0`) so nothing requires root and any package can be restored cleanly.

> **Interactive Safe ADB Command Generator:** [debloattv.com/command-generator/](https://debloattv.com/command-generator/)  
> **Full Device Guides:**  
> - [Google TV Debloat Guide (2026)](https://debloattv.com/)  
> - [Android TV Debloat Guide](https://debloattv.com/android-tv-debloat/)  
> - [Fire TV & Firestick Debloat Guide](https://debloattv.com/fire-tv-debloat/)  
> - [TV Debloat Tools Compared](https://debloattv.com/tv-debloat-tools/)

---

## Safety Tiers

- **Tier 1 (Safe / Reversible):** Promotional apps, partner shortcuts, ambient demos, unused OEM preloads.
- **Tier 2 (Caution):** Launcher / voice assistant packages — only disable **after** installing and testing an alternate launcher (e.g., Projectivy Launcher).
- **Do Not Touch:** Core system UI, Google Play Services, HDMI/CEC input services, WebView, and network stack.

## Quick ADB Workflow

```bash
# 1. Connect over local network
adb connect <TV_IP>:5555

# 2. Disable a safe bloatware package for user 0 (reversible, no root)
adb shell pm disable-user --user 0 com.google.android.videos

# 3. Restore any package anytime
adb shell cmd package install-existing com.google.android.videos
```

See `safe-packages.json` for structured package metadata, or build a custom one-click script at [debloattv.com/command-generator/](https://debloattv.com/command-generator/).

## License

MIT License. Maintained by [TV Debloat Guide](https://debloattv.com/).
