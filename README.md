# ip-blocklists

Automatically generated IP blocklists in a plain text format (one IP or CIDR per line),
intended for UniFi Network Lists with an external URL source.

Files in `lists/` are named `unifi-<profile>-<family>.txt`:

| Profile | Content |
|---|---|
| `core` | Aggregated list of widely used low-false-positive sources |
| `c2` | Command-and-control server lists |

Private, reserved and multicast ranges are removed. IPv4 and IPv6 are separate files.

**These lists are generated automatically and provided without warranty. Use at your own risk.**
Blocking entries from these lists can cut off legitimate traffic.

## Sources and attribution

- Contains data from The Spamhaus Project, DROP list (https://www.spamhaus.org/drop/).
- Contains data from FireHOL IP Lists, firehol_level1 (https://iplists.firehol.org/), which
  aggregates further sources (e.g. DShield, Feodo Tracker, Spamhaus DROP).
- Contains data from abuse.ch Feodo Tracker (https://feodotracker.abuse.ch/).

All data remains subject to the terms of the respective providers.
