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

Cloud Box is a Raspberry Pi 5 that sits at home and stores photos and files
in place of a paid cloud plan. The iPhone app backs up the photo library to
it, and a browser on the home network can browse photos and store files.
Phones and browsers encrypt everything before sending it, so the box holds
only ciphertext and never sees a photo, a file name, a date or a location.
Apart from the hardware there is nothing to pay, and it is meant to run
without anyone needing to look after it.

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

An item counts as safe only once its encrypted data is stored, its hash is
verified and a copy is on the backup drive. The status light and the apps
report that state as it is. The [architecture](docs/architecture.md)
page has the detail.

## Features

- End-to-end encryption. The user's password (through Argon2id) unlocks the
  keys, and the keys never reach the box. A 24-word recovery key can restore
  access if the password is lost.
- Automatic backup of the iPhone photo library on home Wi-Fi, Live Photos
  included.
- Away from home, the app can browse the whole library and upload chosen
  photos through a relay that can't read the traffic.
- Deletes go to Trash, which empties after 30 days. "Free up space" on the
  phone only removes photos the box already holds safely.
- A status light and a power button on the box, so you can tell its state
  without opening an app.
- Accessibility to WCAG 2.2 AA, with 48 pt touch targets and a label on
  every control. The end-to-end tests check every screen with axe.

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

## Engineering notes

A contract test runs the TypeScript client against a real box, then reads
every file the box wrote and its logs to check that no plaintext, password
or key ended up there ([security](docs/security.md)).

Every encrypted field and file chunk carries associated data that binds it
to its item and role, so a malicious box can't pass off one ciphertext as
another ([associated data](docs/security.md#associated-data)).

The light, the power button, the drives and the clock sit behind Go
interfaces, each with a simulated version. The whole system runs and is
tested on a laptop before any of it reaches a Pi
([hardware abstraction](docs/architecture.md#hardware-abstraction)).

Endpoints are defined in OpenAPI first. The TypeScript client is generated
from the spec, and CI fails if the two drift apart. One shared set of crypto
test vectors is checked in both Go and TypeScript.

For remote access the box opens a tunnel out to a relay. The relay routes
connections by name without decrypting them, a per-box key decides which
boxes may connect, and only the endpoints the phone needs are reachable
from outside ([remote access](docs/remote-access.md)). Rate limits count
per device for signed-in requests and per network address on public
endpoints, and the relay passes each phone's real address through to the
box ([rate limits](docs/remote-access.md#rate-limits)).

Nineteen written decision records cover the crypto, the API conventions,
the phone app and deployment ([decisions](docs/decisions.md)).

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
| M8 | Remote access: relay, per-box keys, phone away mode | In progress |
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
