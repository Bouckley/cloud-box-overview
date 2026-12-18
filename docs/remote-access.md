# Remote access

Away from home, the iPhone app can still browse the whole library and upload
chosen photos. The box's server is never exposed to the internet: it opens
a tunnel out to a relay, and the relay passes encrypted connections through without
being able to read them.

## How a connection travels

```mermaid
sequenceDiagram
  autonumber
  participant P as iPhone (mobile data)
  participant R as Relay (frps)
  participant K as Key check (Go plugin)
  participant A as Agent on the box (frpc)
  participant B as boxd relay listener
  A->>R: Outbound tunnel, relay certificate verified
  R->>K: Login: box name + per-box key
  K-->>R: Allowed
  P->>R: TLS to box1.example.org:443 (SNI names the box)
  R->>A: Same TLS bytes, plus a PROXY v2 header with the phone's address
  A->>B: Loopback only (127.0.0.1)
  B->>B: Read the PROXY header, then the TLS handshake
  P-->>B: Phone pins the box's own certificate, end to end
  B->>B: Allow list: phone endpoints only
```

- **The relay never terminates TLS.** It routes by the server name in the
  TLS handshake (SNI) and forwards the bytes. The phone checks the box's own
  certificate fingerprint, exactly as at home, so a relay that tried to
  read or impersonate the box would fail the pin.
- **The box dials out.** Nothing is opened on a box's router for its own
  sake. Only the relay host needs two ports forwarded: one for phones and
  one for box tunnels.
- **Per-box keys.** Each box has its own 32-byte key, checked in constant
  time by a small Go plugin when the box logs in. When it registers a
  tunnel, a box may claim only its own name. If the plugin is down, logins
  fail closed. Revoking a box is one line in a keys file, plus a relay
  restart to drop a tunnel that is already open.
- **The box verifies the relay too.** The agent trusts only the relay's own
  certificate, so a fake relay can't collect a box's key.

## What is reachable from outside

boxd runs a second listener for relay traffic, on loopback only, with a
separate router built from an explicit allow list. Every route has to be
placed on a list; a test fails if a new route isn't.

| Reachable through the relay | Home network only |
|-----------------------------|-------------------|
| Sign-in and sign-out | First setup |
| Sync, items and encrypted blobs | Pairing a new device |
| Resumable uploads | Password change and account recovery |
| Albums: create, rename, delete | Removing or renaming devices |
| Trash: move, restore, delete for good | The external drive and copying to it |
| Status, box info, account and device list (read only) | The web app and development endpoints |

## The phone away from home

- **Home addresses first.** The phone tries the box's home addresses with a
  2-second check, then the relay name. It checks again whenever the network
  changes, when the app comes to the front, and every 60 seconds while on
  the relay, so it switches back as soon as it is home.
- **"Away" means the relay actually answered.** A box that is restarting at
  home shows as not answering, not as away.
- **Automatic backup runs only at home.** If the phone leaves mid-upload,
  the upload stops before its next part. Chosen photos can still be
  uploaded from anywhere, on mobile data too.
- **Home-only controls are shown disabled,** with "Available on your home
  network."
- **Existing phones learn the relay address by themselves** the next time
  they reach the box at home, provided the box's certificate matches.

## iOS App Transport Security

At home the app connects by IP address or `.local` name, which iOS exempts
from App Transport Security (ATS). Away, it connects by a public DNS name,
and ATS refuses a self-signed certificate on a public name before the app's
own pinning check runs. This was found in the first test on real hardware
over mobile data. The fix is a per-domain ATS exception for the dynamic-DNS
domain that relay names live under (`duckdns.org` and its subdomains). For
those names the app's pinning check decides, and it accepts nothing but the
box's exact certificate. ATS stays fully on for every other domain.

## Rate limits

Limits are token buckets kept in memory and timed by the box's clock,
counted by who is asking:

- **Signed-in requests:** per device, checked after the session, so a bad
  token can't spend a real device's allowance.
- **Public endpoints** (sign-in, info, setup, pairing, recovery): per client
  address, with IPv6 grouped by /64. Pairing and recovery also have a
  whole-box ceiling. Sign-in deliberately has none, so an attacker can't use
  it up and lock the owner out.
- **The real client address survives the relay:** the relay adds a PROXY
  protocol v2 header, and the box's relay listener requires it within
  5 seconds. Without it, every remote phone would share one address and one
  limit.
- **A refusal is a `429`** with `Retry-After`. Uploads wait as long as asked,
  and sign-in retries once after a short wait.

## Hosting

The relay is [frp](https://github.com/fatedier/frp) (Apache-2.0), pinned to
a release and checked by SHA-256 at install. A free dynamic-DNS name points a
wildcard at the relay host, giving each box its own name, such as
`box1.<your-name>.duckdns.org`. Moving the relay to a rented server later
only changes an address and a certificate.
