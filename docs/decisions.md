# Design decisions

Each significant choice in Cloud Box has a short decision record covering
the context, the decision, the alternatives considered and the
consequences. These are summaries of the 19 records.

## 1. Tech stack

The box is written in Go: a single static binary that cross-compiles to
arm64 with no C toolchain, using a pure-Go SQLite. The web app uses React and
Vite, the phone app uses Expo, and all three use libsodium. The web and
phone apps share TypeScript, so the crypto and the API client are written
once. A shared Rust core was rejected as too steep for mobile builds,
Flutter because it can't share code with the web app, and Python on the
server because it is heavier and harder to ship as one file.

## 2. Crypto primitives

This record fixes the exact libsodium functions and formats: Argon2id for
passwords, XChaCha20-Poly1305 `secretstream` for files and AEAD for
metadata, X25519 sealed boxes for sharing, Ed25519 for sign-in and SHA-256
for integrity. Plain `secretbox` was rejected because it has no associated
data, which would let a malicious box swap ciphertexts unnoticed.

## 3. Associated data naming

Every ciphertext is bound to `cloudbox/v1/<kind>/<id>/<field>`. The client
generates ids, because the app encrypts an item before uploading it and an
id assigned afterwards couldn't be bound into the ciphertext.

## 4. API conventions

Binary values travel as base64, and hashes and ids as lowercase hex. Errors
have one shape: a code, a plain-language message and a suggested action.
Items and purges sync by cursor, and sign-in is a signed challenge.

## 5. Web app, setup presence and recovery

Setup works only within 10 minutes of a press of the box's power button.
The browser keeps only a non-extractable device key and asks for the
password on every load. The recovery key supports both "forgot password"
and a full reset that revokes every device.

## 6. Photos timeline

The first timeline layout had one row per day. The record also covers how
item states (uploading, verified, safe) stay current on screen.

## 7. Timeline as a wrapping grid with a date scrubber

After real use, a virtualised grid that scales to large libraries replaced
the row layout from decision 6, with a scrubber for jumping by date. Tiles
never get smaller than 48 px.

## 8. Files screen

Files show as a table on wide screens and as list rows on narrow ones, with
no sideways scrolling. Photos and PDFs open inside the app, decrypted in the
browser.

## 9. Pairing code length

The pairing code stays 43 characters, which can't be guessed even without
rate limiting. The phone scans it as a QR code, so nobody has to type it.

## 10. Owner sessions

A device's session on its own can only read. Every change also needs a
signature from an owner key derived from the master key, so a stolen device
token can't delete or change anything.

## 11. The phone app

The iPhone is the product. Keys are kept in the Keychain, on that device
only and out of backups, so background backup can run. The box's
certificate is pinned in native code. Backup runs on Wi-Fi.

## 12. Live Photos

A Live Photo's video is stored as its own encrypted blob, bound to the same
item, so the motion survives backup and restore.

## 13. Saving photos

A photo can be saved back to the iPhone, or copied to a USB drive plugged
into the box. That drive never counts toward the "safe" status.

## 14. No simple mode

A separate simplified mode with fewer tabs and larger text was built, tried
on a real iPhone and removed. It hid the box's settings and made little
difference in use. The app has one mode, and the per-screen accessibility
test that came with simple mode now covers every screen.

## 15. Upload chosen photos

Users can pick specific photos with the system picker, without granting
access to the whole library. Originals are uploaded as they are stored in
Photos (HEIC, Live Photos).

## 16. Places and Live Photo playback

Locations are part of the encrypted metadata. The phone turns them into
place names with Apple's geocoder, so the box never sees them. Live Photos
play from a temporary file that is deleted when playback ends.

## 17. Pi hardware layer and installation

This record covers how the real light, power button and drives are
detected on the Pi, and the install script that sets up systemd, the
watchdog and the drives and upgrades a running box safely.

## 18. Rate limiting

Rate limits are token buckets counted by who is asking: per device when
signed in, and per client address on public endpoints. Pairing and recovery
also have whole-box ceilings. Sign-in has none, so nobody can use it up and
lock the owner out. An early per-device-id limit on sign-in was removed,
because anyone who knew a device id could have used it to block that device.

## 19. Remote access

Phones away from home reach their box through a relay (frp) that passes TLS
through by name. The box dials out, each box has its own key, the PROXY
protocol carries the real client address, and an allow list limits outside
access to the endpoints a phone needs. Port forwarding at each home,
Tailscale, and services that terminate TLS, such as Cloudflare Tunnel, were
considered and rejected.
