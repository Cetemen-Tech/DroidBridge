<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="DroidBridge app icon">
</p>

<h1 align="center">DroidBridge</h1>

<p align="center">
  <b>USB tethering for the Mac.</b><br>
  Your Android phone's internet on your Mac, through a USB cable.
</p>

<p align="center">
  <a href="https://droidbridge.net">Website</a> ·
  <a href="https://droidbridge.net/download/">Download</a> ·
  <a href="https://droidbridge.net/pricing/">Pricing</a> ·
  <a href="https://droidbridge.net/faq/">FAQ</a> ·
  <a href="https://droidbridge.net/troubleshooting/">Troubleshooting</a>
</p>

> [!NOTE]
> **There is no source code here.** DroidBridge is a closed-source, paid macOS app made by
> [Cetemen Tech](https://github.com/Cetemen-Tech). This repository is the public place for bug reports, feature
> requests and release notes. To get the app, use the [download page](https://droidbridge.net/download/).

![Your phone's internet on your Mac: plug in the Android phone, turn on USB tethering, and the Mac is online](assets/droidbridge.jpg)

## What it does

- **Your Mac goes online through the phone.** Plug in the cable and turn on USB tethering on the phone.
- **Adds RNDIS to macOS.** Many Android phones share their internet over USB with RNDIS, which macOS does not support
  on its own. Phones that use the newer NCM standard already work with macOS without extra software.
- **No kernel extension.** No change to your Mac's security settings: you allow DroidBridge's helper once in System
  Settings.
- **Nothing to install on the phone.** No companion app, no USB debugging, no Developer options, no Mobile Hotspot.
- **See your data usage.** Live speed, an estimate of what your Mac used, and a monthly limit you can set.
- **App Control.** Choose apps that can't use the phone's internet, such as backups or large downloads.
- **Your network, your choice.** Use the phone first or only when there is no other network, switch back to Wi-Fi
  without unplugging, turn on Low Data Mode, choose a DNS server or turn on Network Optimization.
- **Private.** No account, no analytics, no tracking. Your internet traffic is never recorded or sent to us.
- **Native.** Notarized by Apple, runs natively on Apple silicon and Intel Macs. The interface is available in 40
  languages.

| Connect the phone | Choose which apps use it |
|---|---|
| ![The DroidBridge window showing how to connect a phone](assets/connect.jpg) | ![The DroidBridge window with a switch for each app](assets/app-control.jpg) |

## Pricing

- **Free for 10 days.** The trial starts only when you choose it.
- **One-time purchase of $9.99.** No subscription, and all DroidBridge 1.x updates are included. One license works on
  up to 3 Macs, with a 14-day refund.

Details on the [pricing page](https://droidbridge.net/pricing/).

## Requirements

- **Mac:** macOS 14 or later, Apple silicon or Intel.
- **Phone:** an Android phone with the USB tethering setting. Some mobile plans don't allow tethering.
- **Cable:** a USB cable that carries data, not one that only charges.

## Questions

**Is DroidBridge open source?**<br>
No. It is a closed-source, paid app. This repository holds no code; it is here for support and release notes.

**Do I need an app on my phone, or USB debugging?**<br>
No. DroidBridge only needs the USB tethering switch your phone already has.

**Does it use my hotspot allowance?**<br>
On many plans, yes. Carriers count USB tethering as hotspot data, the same as a Wi-Fi hotspot.

**Does it work over Wi-Fi or Bluetooth?**<br>
No. DroidBridge connects over a USB cable.

**Does it work with an iPhone?**<br>
No, and it doesn't need to: macOS already supports Personal Hotspot from an iPhone over USB.

More in the [FAQ](https://droidbridge.net/faq/).

## Guides

- [How to tether an Android phone to a Mac](https://droidbridge.net/tether-android-to-mac/)
- [Android USB tethering not working on Mac?](https://droidbridge.net/android-usb-tethering-mac-not-working/)
- [A HoRNDIS alternative for Apple silicon Macs](https://droidbridge.net/horndis-alternative/)
- [USB tethering vs Mobile Hotspot on a Mac](https://droidbridge.net/usb-tethering-vs-hotspot/)
- [User Guide](https://droidbridge.net/guide/)

## Support

- **Found a bug or want a feature?** [Open an issue](../../issues/new/choose). Please include your DroidBridge version
  (shown in About DroidBridge), macOS version, phone model, Android version and what the DroidBridge menu shows.
- **Licenses, purchases and refunds:** email [support@droidbridge.net](mailto:support@droidbridge.net).
  Never post license keys, order numbers, log files or personal files in a public issue.

---

© 2026 Cetemen Tech. All rights reserved.
Android is a trademark of Google LLC. Mac and macOS are trademarks of Apple Inc.
