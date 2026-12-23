# Mobile PC Keyboard
Turn your Android phone into a wireless mouse and keyboard for your PC.

**Free public beta · Windows 10/11 x64 and Android.** No subscription, paid checkout or ads inside this preview. Future Pro features and one-time licensing are planned, not currently sold.

## Downloads
[Official Mobile PC Keyboard website](https://mobile-pc-keyboard-launch-preview.closedcroft512.chatgpt.site) ·
[Beta release and checksums](https://github.com/NotBrainy/mobile-pc-keyboard-downloads/releases/tag/v1.0.0-beta.1)  
[Install and pair with Windows](INSTALL-WINDOWS.md) · [Privacy and beta scope](PRIVACY.md)

Download both the Android APK and the Windows ZIP. Extract the entire Windows ZIP and run the EXE as a normal user. Keep both devices on the same trusted private Wi-Fi network; the first pairing requires trusting your own PC's unique local CA (see installation guide). Do not expose the receiver to the Internet.

Android release signing certificate SHA-256: d25f1b76b34eec2dbaf632777984598e7bcee3f4386ba51c9d723dba5c161b04

## Beta scope
Mouse/keyboard, shortcuts and text clipboard are the current Windows beta target. The Windows GitHub runner built the actual executable and passed source and packaged HTTPS/WebSocket smoke tests for TLS, failed/successful pairing, token reconnect and synthetic mouse dispatch. Physical Windows+Android LAN and input validation is still needed. Windows Bluetooth, terminal, advanced file browsing and companion features are not included in this verified scope; file and terminal requests are blocked on the Windows receiver. The Windows EXE is not Authenticode-signed; the Android APK is signed and release SHA-256 checksums are supplied.

This repository distributes the app, documentation, verification reports, and notices. The product source is maintained privately. Third-party components retain their respective licenses.
