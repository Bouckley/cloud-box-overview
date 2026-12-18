# Testing

Each layer is proven on a laptop first, then on emulated arm64, then on the
Raspberry Pi. Box logic and crypto are written test-first.

## Test layers

| Layer | Tools | What it covers |
|-------|-------|----------------|
| Box unit tests | `go test -race`, run with and without the hardware simulator | Storage, sign-in, blobs, library and sync, status, trash, replication, jobs, rate limits, the relay plugin, the PROXY protocol listener |
| Property-based | `rapid` (Go) | Sync never loses or duplicates items, whatever the order of changes |
| Crypto vectors | One shared JSON file | The same inputs give the same outputs in Go and TypeScript |
| TypeScript unit tests | Vitest | Crypto wrappers, the API client, upload and retry logic, web UI logic |
| Contract and zero knowledge | The generated TypeScript client against a freshly built `boxd` | The server matches the OpenAPI spec; an encrypted round trip works; no file the box writes contains plaintext, file names, the password or keys; logs contain no tokens or wrapped keys |
| Integration | Go, over real HTTPS with the simulated hardware | Upload, verify, replicate and status; pairing and revoking; Trash and purge; a full disk; the setup button; rate limits through the relay listener |
| Web end to end | Playwright + axe | Setup and pairing, deleting and restoring, forgotten password, recovery reset, photos, albums, files, the box screen, backup paused; WCAG 2.2 AA, 200% text at 320 px and the Content Security Policy on every screen |
| Phone unit and screen | Jest | Backup runner, the address and away logic, pairing, viewer, uploads, saving; every screen rendered and checked for a role, a label and a 48 pt target on each control |
| Phone end to end | Maestro, on an iOS simulator in the cloud | Crypto vectors on the device, pairing, certificate pinning, and the backup, delete and free-up-space journeys |
| arm64 | Docker + QEMU | The whole box suite on linux/arm64 |
| Install scripts | A shell test suite | The relay and agent configs, units and install ordering |
| On hardware | The Raspberry Pi | Install and upgrade, the status light, a multi-day soak with a health log, remote access over mobile data |

## Journeys that must pass

1. Set up the box, save the recovery key, pair a phone.
2. Back up a large photo library; every photo reaches "replicated" and the
   app says safe.
3. Delete a photo from this phone only; it is still on the box.
4. Delete everywhere; it goes to Trash; restore it.
5. "Free up space" removes only replicated items.
6. Unplug the backup drive; the status turns into a warning.
7. Fill the main drive; uploads stop with a plain message, and nothing is
   lost.
8. Forgotten password: recover with the recovery key.
9. Revoke a lost phone; it can no longer sync.
10. Every screen passes the accessibility checks and works at the largest
    text size.

## Gates

| Stage | Where | Gate to move on |
|-------|-------|-----------------|
| 1 | Laptop | All unit, integration and web end-to-end tests green |
| 2 | Laptop, Docker (amd64) | The same suite green in a container |
| 3 | Laptop, Docker (arm64, emulated) | The box suite green on linux/arm64 |
| 4 | Pi on a desk | Journeys pass from a real phone; a 72-hour soak with no crash and steady memory |
| 5 | Pi in its case | No CPU throttling during a full backup |
| 6 | Field trial | Two weeks with no missed backups |

## Continuous integration

Every push and pull request runs four jobs:

- **Go:** gofmt, `go vet`, and `go test -race` with and without the
  simulator.
- **TypeScript:** lint, type check, Vitest, and a check that the generated
  API client matches the OpenAPI spec.
- **Contract and zero knowledge:** the TypeScript client against a real
  `boxd`.
- **Web end to end:** Playwright and axe in Chromium.

The arm64 suite, the phone journeys and the hardware checks run before a
release.
