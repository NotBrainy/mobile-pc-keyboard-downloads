# Privacy and security — beta
Mobile PC Keyboard connects your phone to your own PC over an encrypted local connection. Pairing uses a short rotating code and optional saved device token. Saved devices can be revoked. A paired device can send input to your PC; pair only devices you trust, stop the receiver when done, don't run it as administrator, and never expose it to the Internet.

Text clipboard transfers occur when you request them; phone clipboard reads ask permission. The public Windows receiver does not continuously monitor the PC clipboard. File browser and terminal access are blocked in this Windows beta. Future support will require separate, revocable device permissions and explicitly allowed folders or terminal sessions.

No third-party analytics, advertisement SDK, payment collection or telemetry is included in the public beta. GitHub may record access/downloads according to its own policies. There is no active purchase or sign-up.

The first Windows connection uses your PC's generated local CA certificate. Installing a user CA can allow other apps that opt into Android user certificates to trust it; install only your own PC's certificate from a trusted transfer, verify its fingerprint, and remove it if no longer needed. Never install unknown CA certificates or share private keys. See INSTALL-WINDOWS.md.
