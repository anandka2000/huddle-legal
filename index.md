# Huddle Privacy Policy

_Last updated: April 23, 2026_

Huddle is a private, offline-mesh family messenger built on
Apple's MultipeerConnectivity framework. This privacy policy
explains what data Huddle does — and does not — collect. In short:
**nothing leaves your device except the messages you send to your
own crew, and those are end-to-end encrypted.**

## What Huddle collects

**Nothing.** Huddle has no server. There is nowhere for your data
to go even if we wanted to collect it. Specifically:

- **No accounts.** You don't sign up, log in, or provide an email
  address, phone number, or any other identifier.
- **No analytics.** We don't measure how often you open the app,
  what you tap, how long your sessions last, or anything else.
- **No telemetry.** No crash reports are sent to us (Apple may
  collect anonymous crash data as part of the OS — that's between
  you and Apple's own privacy policy).
- **No advertising.** We don't sell or share any data because we
  don't have any data to sell or share.
- **No third-party SDKs.** Huddle uses only Apple's own frameworks
  (MultipeerConnectivity, CryptoKit, UserNotifications, SwiftData,
  CoreBluetooth).

## What stays on your device

The following is stored locally on your iPhone and never
transmitted to Huddle or any third party:

- **Your crew** — the crew's name, the list of members' handles,
  and the crew's shared symmetric encryption key.
- **Your device identity** — a pair of cryptographic keys
  (Ed25519 for signing, X25519 for key exchange) generated on your
  device. These keys are stored in iOS's Keychain.
- **Your chat history** — messages you send and receive, stored in
  a local SwiftData database on your device.

Deleting the Huddle app from your iPhone deletes all of the above.

## What's transmitted over the air

When you use Huddle, messages flow directly between the iPhones in
your crew over Bluetooth and Wi-Fi Direct. The Huddle wire format
is:

- Each message is encrypted with ChaCha20-Poly1305 using your
  crew's shared 32-byte symmetric key.
- Each message is signed with the sender's Ed25519 private key so
  recipients can verify authenticity.
- The encrypted payload, signature, crew ID, sender ID, and
  message ID are wrapped in an envelope and transmitted directly
  to nearby Huddle peers.

**Huddle does not contact any server.** Your messages never
traverse Apple's servers, our servers (we don't have any), your
carrier's network, or the public internet.

## Third-party peers ("mesh relay")

A future version of Huddle will support mesh relay, where strangers'
phones running Huddle may forward your encrypted envelopes to reach
out-of-range family members. When this ships:

- Relay phones only see the encrypted ciphertext — they cannot
  decrypt your messages without your crew's symmetric key.
- Relay phones can see the crew ID (first 4 bytes of the 16-byte
  crew identifier, enough to prevent crossed streams between two
  nearby families but not enough to identify the specific crew).
- Relay is opt-in via a toggle in Settings. If you don't turn it
  on, your phone will never carry a stranger's traffic.

## Device permissions we request

- **Local Network access.** Required by Apple for
  MultipeerConnectivity to discover nearby peers over Wi-Fi.
- **Bluetooth access.** Required for peer-to-peer discovery and
  message transmission when Wi-Fi is unavailable (e.g. no shared
  network, or when you've turned Wi-Fi off to save battery).
- **Camera access.** Only when you scan a crew invitation QR. The
  camera stream is inspected locally for QR codes and never
  leaves the device.
- **Notifications.** Only local notifications — Huddle does not
  use push notifications (which would require our server).

## Children's privacy

Huddle is designed for family use and is safe for all ages. Because
we don't collect any data, Huddle is inherently compliant with
COPPA and similar regulations.

## Changes to this policy

If we ever add a feature that collects data (for example, optional
cloud backup in a future version), we'll update this page and the
app will clearly ask for your consent before any data leaves your
device. We won't add telemetry silently.

## Contact

Questions about this policy, or about Huddle's privacy posture in
general:

- Email: anand.nashua2@gmail.com
- Subject line: "Huddle privacy"
