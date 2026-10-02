# Security and privacy

[← Help center](https://github.com/wakeupbrk/TapDeck/wiki/Home) · [Support](https://github.com/wakeupbrk/TapDeck/wiki/Support)

## Pair only devices you trust

A new browser needs an expiring invitation and explicit Mac approval. Approved messages use authenticated encryption and replay rejection. The Mac owns executable definitions; the phone requests configured action IDs. Revoke browsers in Mac settings when they are no longer trusted.

Never share a QR invitation, pairing URL or secret. Clearing browser storage does not replace revocation on the Mac. Your devices and the hosting/deployment account remain trusted parts of the system.

## Trial data

Activation asks for consent to send an app-specific hash derived from your Mac’s hardware UUID. The raw UUID is not sent. The service retains the hash and original activation/expiry timestamps indefinitely to prevent trial resets. Internet access is required for ongoing verification. After expiry, controls lock and your deck remains exportable.

The browser saves pairing locally. The relay does not persist deck messages or intentionally log their contents. Cloudflare processes connection metadata to deliver and protect the service; no analytics SDK is included.

[Read the full privacy notice](https://github.com/wakeupbrk/TapDeck/blob/main/PRIVACY.md) · [Read the trial terms](https://github.com/wakeupbrk/TapDeck/blob/main/LICENSE-TRIAL.txt)

## Report security concerns privately

Use [GitHub private vulnerability reporting](https://github.com/wakeupbrk/TapDeck/security/advisories/new). Do not post credentials, QR codes, personal decks, device identifiers or working exploit details in public issues. For ordinary setup help, use [Support](https://github.com/wakeupbrk/TapDeck/wiki/Support).

## Preview limitations

The 0.3.3 Mac preview is ad hoc signed and unnotarized. A 0.3.2 Mac app still connects. Builds earlier than 0.3.2 cannot reconnect after the security handshake update. Developer ID signing, notarization, clean-Mac installation, physical Safari/Home Screen acceptance and independent security review remain before wider production distribution. Passing automated checks does not establish that the app is vulnerability-free.

[Security policy](https://github.com/wakeupbrk/TapDeck/blob/main/SECURITY.md) · [Release status](https://github.com/wakeupbrk/TapDeck/wiki/Releases#current-release-status)
