# AppMask

Apps see only what you allow. Per-app privacy for rooted Android.

[Website](https://appmask.noctivagous.me) · [Install](https://appmask.noctivagous.me/start/install/) · [Features](https://appmask.noctivagous.me/features/) · [FAQ](https://appmask.noctivagous.me/guides/faq/) · [Source](https://github.com/Yadav-Aayansh/AppMask)

<p>
  <img src="https://raw.githubusercontent.com/Yadav-Aayansh/Assets/main/AppMask/AppMask1.png" width="240" alt="Home: AppMask is active, with a week of stats">
  <img src="https://raw.githubusercontent.com/Yadav-Aayansh/Assets/main/AppMask/AppMask3.png" width="240" alt="Telegram sees 3 selected contacts and an approximate location">
  <img src="https://raw.githubusercontent.com/Yadav-Aayansh/Assets/main/AppMask/AppMask4.png" width="240" alt="Contacts options: all, selected, fake, ask every time or none">
</p>

## What it does

- **Data:** show an app only the contacts you select, calls with them, selected calendars, SMS senders or photo albums. Or give it fake contacts, make it ask every time, or show nothing.
- **Location:** real, approximate (about 5 km), a fake place, or none. Google Play services location is covered too.
- **Identity:** fake Android ID, device model and name, Widevine and Google Services IDs, advertising ID, SIM and Wi-Fi details.
- **Sensors, camera and mic:** hide sensor groups, block the camera and microphone.
- **Root controls:** a per-app firewall kept from boot, clipboard and background blocks, freezing apps when not in use, permissions for 15 minutes or an hour, and turning off tracker components.
- **Activity:** see what each app reached for and what it got.

## Fails closed

For data rules the app's real permission stays revoked. If the hooks ever stop working, the app gets Android's refusal, never your data. AppMask has no internet permission.

## Requirements

Android 10 or newer, root (APatch, KernelSU or Magisk), Zygisk, and LSPosed or Vector. Scope: the apps you set rules for. AppMask can add them itself through the Vector CLI.

Setup, step by step: [install guide](https://appmask.noctivagous.me/start/install/). If something doesn't work: [troubleshooting](https://appmask.noctivagous.me/guides/troubleshooting/).

## Source

[github.com/Yadav-Aayansh/AppMask](https://github.com/Yadav-Aayansh/AppMask), GPL-3.0-or-later.
