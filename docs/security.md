# Security and encryption

The box is treated as untrusted. It is given only ciphertext, and the apps
are written so that a buggy or malicious box can't learn content or swap one
item's data for another's.

## Key hierarchy

```mermaid
flowchart TD
  PW["Password"] -- "Argon2id<br/>256 MiB, 3 passes" --> KEK["Key-encryption key"]
  RK["Recovery key<br/>24 words, 32 random bytes"] --> RW["Recovery wrapping key"]
  KEK -- "unwraps" --> MK["Master key<br/>random, 32 bytes"]
  RW -- "unwraps" --> MK
  MK -- "wraps" --> CK["Collection keys<br/>(albums, folders)"]
  MK -- "derives" --> OK["Owner signing key<br/>(Ed25519)"]
  MK -- "wraps" --> ID["Identity key pair<br/>(X25519, for sharing)"]
  CK -- "wraps" --> FK["File key<br/>one per item"]
  FK --> ENC["Original, preview, thumbnail,<br/>Live Photo video, metadata"]
```

- The box stores the master key only wrapped: by the password-derived
  key and by the recovery key.
- Each paired device has its own Ed25519 device key for signing in. A
  device session alone can only read ciphertext. Every change (uploads,
  edits, moves, Trash, devices, the password) also needs a signature from
  the owner key, which is derived from the master key.
- On the iPhone, the device key and the master key live in the Keychain,
  readable on that phone only and never in backups, so backups can run in
  the background. A revoked phone wipes both.
- In the browser, the device key is a non-extractable WebCrypto key. The
  master key lives only in memory, and every page load asks for the password.

## Algorithms

| Use | Primitive (libsodium) |
|-----|------------------------|
| Password to key | Argon2id (`crypto_pwhash`), 16-byte salt, limits stored with the wrapped key. Clients refuse limits outside a safe range, so a box can't weaken them |
| Files | XChaCha20-Poly1305 `secretstream`, 4 MiB chunks, final-chunk tag required |
| Metadata and key wrapping | XChaCha20-Poly1305 AEAD, random 24-byte nonces |
| Sharing keys | X25519 sealed boxes |
| Device and owner sign-in | Ed25519 signatures over a single-use challenge |
| Upload integrity | SHA-256 of the ciphertext, checked by the box |

The box itself (Go) only verifies Ed25519 signatures and computes SHA-256.
It never encrypts or decrypts anything.

## Associated data

One file key encrypts every version of an item (original, preview,
thumbnail), so the apps bind each ciphertext to where it belongs.
Associated data has the form `cloudbox/v1/<kind>/<id>/<field>`, for example
`cloudbox/v1/item/<id>/thumb`, and is required on every file chunk, every
metadata field and every wrapped key. If a box serves a thumbnail in place of
an original, or one item's metadata under another item, decryption fails
instead of showing the wrong data.

Ids are 16 random bytes chosen by the client. The app encrypts an item
before uploading it, so the id has to exist first to be bound into the
ciphertext; the box only checks that it is unique.

## What the box can see

| The box can see | The box can't see |
|-----------------|-------------------|
| How many items there are and their encrypted sizes | Photo and file contents |
| Which device uploaded, and when | File names, dates taken, locations |
| Which collection an item is in (by random id) | Album and folder names |
| Members' public keys | Any private key or password |

## Transport and pinning

- The box serves HTTPS with its own self-signed certificate. The pairing QR code
  carries the box's addresses, the SHA-256 fingerprint of its certificate
  and a single-use pairing code.
- The phone pins that fingerprint in native code. A different
  certificate is a network failure, never a fall-back to normal trust, and
  is refused before the pairing code is sent.
- The web app is served by the box with a strict Content Security
  Policy. Browsers can't pin, so they show a certificate warning once.

## Setup and recovery

- Setup needs a press of the box's power button within 10 minutes, so
  nobody else on the network can claim a new box first.
- The 24-word recovery key must be saved, and two random words confirmed,
  before setup finishes.
- If the password is forgotten, the recovery words entered on a paired
  browser unwrap the master key, and the user sets a new password.
- If every device is lost, a recovery signing key derived from the words
  signs a single-use challenge. The box then revokes every device and adds
  the new one.

## Threat model

| Threat | Defence |
|--------|---------|
| Box stolen | Blobs and metadata are encrypted with keys the box never holds |
| Someone on the home network | Pinned TLS, device-key sign-in, setup needs the physical button, rate limits |
| Someone on the internet (remote access) | The box isn't exposed: it dials out to a relay, which passes TLS through. Only the phone's endpoints are reachable, and rate limits apply per real client address. See [remote access](remote-access.md) |
| Malicious or buggy box | Associated data on every ciphertext; clients bound the Argon2id limits; nothing decrypted is sent back |
| Lost phone | Revoke it from another device; it wipes its keys when it next reaches the box. The recovery key can reset every device |

## Rules the code follows

- The box never receives plaintext contents, file names, dates, locations
  or keys, and no server code needs them. Thumbnails, search and duplicate
  detection happen on the client.
- Nothing secret is logged: no keys, passwords, recovery words, tokens or
  decrypted metadata. A contract test reads every file the box writes, and
  its logs, to check this.
- Deletes go to Trash. Permanent deletion happens only from Trash or at the
  30-day purge.
