# Architecture

Cloud Box is a storage server that only ever handles encrypted data. The apps
do all the encrypting, decrypting, thumbnailing and searching. The box stores
ciphertext, checks it, copies it and reports on it.

## Components

```mermaid
flowchart LR
  subgraph Clients["Devices: hold the keys"]
    APP["iPhone app<br/>Expo / React Native"]
    WEB["Web app<br/>React + Vite"]
    CORE["Shared TypeScript<br/>crypto + generated API client"]
    APP --- CORE
    WEB --- CORE
  end

  subgraph Box["Cloud Box: Raspberry Pi 5"]
    API["boxd<br/>Go HTTPS API"]
    AUTH["Auth<br/>device keys, owner sessions"]
    LIB["Library and sync<br/>items, collections, cursor"]
    BLOBS["Blob store<br/>resumable uploads, hash check"]
    REP["Replica job<br/>hourly copy to backup"]
    TRASH["Trash<br/>30-day purge"]
    STATUS["Status<br/>safe, warnings, light"]
    HAL["HAL<br/>light, button, drives, clock"]
    DB[("SQLite")]
    MAIN[("NVMe SSD")]
    BACKUP[("Backup drive")]
    API --> AUTH
    API --> LIB
    API --> BLOBS
    API --> TRASH
    API --> STATUS
    AUTH --> DB
    LIB --> DB
    BLOBS --> MAIN
    REP --> BACKUP
    STATUS --> HAL
  end

  RELAY["Relay<br/>frp, routes by name"]

  CORE -- "pinned HTTPS, home network" --> API
  CORE -. "pinned HTTPS, away from home" .-> RELAY
  RELAY -. "tunnel opened by the box" .-> API
```

| Component | Language | Job |
|-----------|----------|-----|
| `boxd` | Go | HTTPS API, sign-in, storage, sync, replication, trash, health and the status light |
| HAL | Go | Status light, power button, drives and clock, with a simulated version |
| Crypto package | TypeScript | Key derivation, file and metadata encryption, key wrapping, sharing keys |
| API client | TypeScript | Typed client generated from the OpenAPI spec |
| Web app | React + Vite | Setup and recovery, photos, albums, files, box settings; served by `boxd` |
| iPhone app | Expo | QR pairing, automatic photo backup, browsing, uploads, free up space, Live Photo playback |
| Relay | frp with a Go key-check plugin | Lets a phone away from home reach its box without exposing the box. See [remote access](remote-access.md) |

## One photo, from phone to "safe"

```mermaid
sequenceDiagram
  autonumber
  participant P as iPhone app
  participant B as boxd
  participant M as NVMe SSD
  participant R as Backup drive
  P->>P: Make thumbnail and preview, read date and place
  P->>P: Fresh file key, encrypt original, preview, thumbnail, metadata
  P->>B: Start upload (size and SHA-256 of each ciphertext)
  loop Resumable parts
    P->>B: Upload a part
    B->>M: Append to the blob
  end
  B->>B: Check the SHA-256 of the whole blob
  P->>B: Commit the item (encrypted metadata, wrapped file key)
  B-->>P: Stored and verified
  B->>R: Replica job copies new blobs (hourly)
  B-->>P: Status reports replicated, so the photo is "safe"
```

The app shows a photo as **safe** only after the hash check and the copy to
the backup drive. "Free up space" on the phone removes only items in that
state, and never touches the box's copy.

## Browsing and search

1. The app asks for changes since its last sync cursor.
2. The box returns encrypted item records.
3. The app decrypts the metadata into a local index (dates, places, names)
   and builds the timeline, albums and search from it.
4. Thumbnails download and decrypt on demand. Nothing decrypted is written
   to disk on the phone.

## What runs where

| Concern | Where | Why |
|---------|-------|-----|
| Thumbnails and previews | Client | The box can't read images |
| Live Photo playback | Phone, from a temporary file deleted when playback ends | The box can't read video |
| Place names | Phone, through Apple's geocoder | Locations are encrypted metadata |
| Search, timeline, albums | Client, from the local index | Metadata is encrypted |
| Hash checks, replication, purge, health | Box | Needs ciphertext only |

## Storage

- **SQLite** holds users, devices, collections and items. Every field that
  says anything about content is stored as ciphertext.
- **Blobs** (original, preview, thumbnail, and a Live Photo's video) are
  files on the NVMe SSD, named by id and checked by SHA-256.
- **The backup drive** gets an hourly copy of new blobs. An item counts as
  replicated only when its copy is in place.
- **Trash** keeps deleted items for 30 days. Permanent deletion happens only
  from Trash or at the 30-day purge.

## Hardware abstraction

All hardware access (the status light, the power button, the drives and the
clock) goes through Go interfaces in one package. Each interface has two
versions:

- **Pi:** the LED through sysfs, the power button through its Linux input
  device, and drives found by mount point.
- **Sim:** a simulator for laptops and CI. Tests can unplug the backup drive,
  fill a disk, press the button or move the clock.

The whole system runs, and is tested end to end, on a laptop before it
touches a Pi. The same code cross-compiles to arm64 for the device.

## The status light

| Light | Meaning |
|-------|---------|
| Green, steady | Everything is safe |
| Green, blinking | Busy: backing up or copying to the backup drive |
| Red and green together | Needs attention, for example the backup drive is missing |
| Red, blinking | Something is wrong with the box |

## Deployment on the Pi

- **`boxd` is one static arm64 binary,** run by systemd as an unprivileged
  user, with `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome` and
  `PrivateTmp`.
- **The hardware watchdog** restarts the Pi if it stops responding.
- **An install script** sets up the drives, the power button and the light,
  then installs or upgrades the box. It validates every setting before it
  stops the running service, so a bad configuration never takes a working
  box down.
