# Cloud Box

**A self-hosted, end-to-end encrypted photo and file store on a Raspberry Pi 5:
Go server, React web app, iPhone app, zero-knowledge by design.**

<table>
  <tr>
    <td width="50%"><img src="images/box-closed.jpg" alt="The Cloud Box: a small white 3D-printed case with a vent grille on top and ports along the side"></td>
    <td width="50%"><img src="images/box-open.jpg" alt="The case opened: a Raspberry Pi 5 with the Active Cooler fan and heatsink, Ethernet and USB ports at the front"></td>
  </tr>
  <tr>
    <td align="center"><sub>The finished box in its 3D-printed case</sub></td>
    <td align="center"><sub>Inside: Raspberry Pi 5 with the Active Cooler; the NVMe SSD sits underneath on PCIe</sub></td>
  </tr>
</table>

## What it is

Cloud Box is a small box that sits at home and replaces a paid photo cloud.
The phone backs up its photo library to it automatically, and a browser on
the home network can browse photos and store files. Everything is encrypted
on the device before it leaves, so the box stores only ciphertext: it never
sees a photo, a file name, a date or a location. It is a one-off hardware cost
with no monthly fee, and it stays usable without technical help.

## How it works

```mermaid
flowchart LR
  subgraph Devices["Your devices: they hold the keys"]
    Phone["iPhone app<br/>Expo / React Native"]
    Web["Web app<br/>React, in a browser"]
    Enc["Encrypt on the device<br/>libsodium: XChaCha20-Poly1305"]
    Phone --> Enc
    Web --> Enc
  end

  subgraph Home["Cloud Box at home: Raspberry Pi 5"]
    API["boxd<br/>Go HTTPS API"]
    DB[("SQLite<br/>encrypted metadata")]
    SSD[("NVMe SSD<br/>encrypted blobs")]
    Backup[("Backup drive<br/>second copy")]
    Light["Status light<br/>safe / busy / attention"]
    API --> DB
    API --> SSD
    SSD -- "hourly copy,<br/>hash-verified" --> Backup
    API --> Light
  end

  Relay["Relay (frp)<br/>passes TLS through,<br/>can't read it"]

  Enc -- "home Wi-Fi:<br/>pinned HTTPS" --> API
  Enc -. "away from home:<br/>pinned HTTPS" .-> Relay
  Relay -. "outbound tunnel<br/>opened by the box" .-> API
```

The box keeps **ciphertext only**. An item counts as **safe** only when its
encrypted data is stored, its hash is verified, and it is on the backup copy.
The status light and the apps show that state truthfully. More detail:
[architecture](docs/architecture.md).

## Key features

- **End-to-end encryption.** Keys are unlocked by the user's password
  (Argon2id) and never reach the box. A 24-word recovery key can restore access.
- **Automatic phone backup** of the photo library, Live Photos included,
  when the phone is on home Wi-Fi.
- **Away from home.** Browse the library from anywhere and upload chosen
  photos, through a relay that can't read the traffic.
- **A truthful "safe" status.** Nothing is reported safe until it is stored,
  hash-verified and copied to the backup drive.
- **Safe deletes.** Deletes go to Trash, which empties after 30 days; "free
  up space" on the phone removes only photos the box holds safely.
- **A status light and power button** on the box, so its state is readable
  without opening an app.
- **Accessibility:** WCAG 2.2 AA targets, 48 pt touch targets and labels on
  every control, checked with axe in the end-to-end tests.

## Hardware

| Part | Choice |
|------|--------|
| Board | Raspberry Pi 5 Model B, 1 GB RAM |
| Cooling | Raspberry Pi Active Cooler (heatsink and temperature-controlled fan) |
| Storage | Patriot P300 512 GB M.2 NVMe SSD on the Pi's PCIe connector |
| Boot | 32 GB microSD for the operating system |
| Backup copy | A second USB drive for the hash-verified copy (supported by the software; not fitted yet) |
| Case | Custom 3D-printed enclosure with top and side vents |
| Controls | Power button and status LED, driven through a hardware abstraction layer |
| OS | Debian GNU/Linux 13 (trixie), Raspberry Pi OS kernel 6.18, systemd |

## Software

| Layer | Stack |
|-------|-------|
| Box server | Go 1.27, a single static binary (`boxd`); SQLite through `modernc.org/sqlite` (no C toolchain) |
| Web app | React 19, TypeScript, Vite; served by the box |
| Phone app | Expo SDK 58, React Native 0.88, TypeScript; a small native module for certificate pinning |
| Shared code | TypeScript packages for crypto and a typed API client generated from an OpenAPI spec |
| Encryption | libsodium: XChaCha20-Poly1305 (secretstream for files, AEAD for metadata), Argon2id, Ed25519, X25519, SHA-256 |
| Remote access | frp relay with a per-box key plugin written in Go; PROXY protocol v2 |
| Deployment | arm64 cross-compile, an install script, systemd units, the hardware watchdog |

## Engineering highlights

- **Zero knowledge, enforced by tests.** A contract test runs the TypeScript
  client against a real box and checks that no plaintext reaches it.
  ([security](docs/security.md))
- **Associated data on every ciphertext.** Each encrypted field and file
  chunk is bound to its item and role, so a malicious box can't swap one
  ciphertext for another. ([security](docs/security.md#associated-data))
- **A hardware abstraction layer with a simulator.** The light, button and
  drives sit behind interfaces with a simulated version, so the whole system
  runs and is tested on a laptop before it touches a Pi.
  ([architecture](docs/architecture.md#hardware-abstraction))
- **API-first.** Every endpoint is defined in OpenAPI first; the TypeScript
  client is generated from it, and CI fails if it drifts.
- **Shared crypto test vectors.** One set of vectors is checked in both Go
  and TypeScript.
- **Remote access without exposing the box.** The box opens an outbound
  tunnel to a relay. The relay routes by name and never decrypts, a per-box
  key decides which boxes may connect, and only the endpoints the phone needs
  are reachable from outside. ([remote access](docs/remote-access.md))
- **Rate limits counted by who is asking:** per device when signed in, and
  per network address on public endpoints, with the real address preserved
  through the relay. ([remote access](docs/remote-access.md#rate-limits))
- **19 written design decisions** covering crypto choices, API conventions,
  the phone app and deployment. ([decisions](docs/decisions.md))

## Status

| # | Milestone | Status |
|---|-----------|--------|
| M0 | Foundations: monorepo, CI, OpenAPI, crypto test vectors | Done |
| M1 | Box core: storage, resumable uploads, auth, sync, trash, simulated hardware | Done |
| M2 | Web app: setup and recovery, photos, albums, files, uploads | Done |
| M3 | iPhone app: QR pairing, automatic backup, timeline, free up space | Done |
| M4 | Box operations: integrity scrubbing, health warnings, backup-paused alerts | Planned |
| M5 | Move to the Pi: arm64 build, install script, systemd, thermal checks | In progress |
| M6 | Field trial on real hardware | Next |
| M7 | Family sharing: shared albums, invites, a helper role | Planned |
| M8 | Remote access: relay, per-box keys, phone away mode | In progress: working on hardware, final checks under way |
| M9 | Expansion modules with hardware verification | Planned |
| M10 | On-device cleanup assistant (duplicates, screenshots, blurry photos) | Planned |
| M11 | Signed updates with automatic rollback | Planned |

## Documentation

- [Architecture](docs/architecture.md): the parts, the data flow, and what runs where
- [Security and encryption](docs/security.md): keys, what the box can and can't see, the threat model
- [Remote access](docs/remote-access.md): the relay, per-box keys, and the phone's away mode
- [Testing](docs/testing.md): test layers, release gates and CI
- [Design decisions](docs/decisions.md): a summary of each decision record

## Licence

Copyright (c) 2026 Jordan Bouckley. All rights reserved. See [LICENSE](LICENSE).
