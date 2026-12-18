# ip-blocklists

Automatically generated IP blocklists in a plain text format (one IP or CIDR per line),
intended for UniFi Network Lists with an external URL source.

Files in `lists/` are named `unifi-<profile>-<family>.txt`:

| Profile | Content |
|---|---|
| `core` | Aggregated list of widely used low-false-positive sources |
| `c2` | Command-and-control server lists (abuse.ch Feodo Tracker) |
| `c2-intel` | Verified C2 server IPs from C2IntelFeeds, **licensed CC BY-NC-SA 4.0** (see below) |

Private, reserved and multicast ranges are removed. IPv4 and IPv6 are separate files.

**These lists are generated automatically and provided without warranty. Use at your own risk.**
Blocking entries from these lists can cut off legitimate traffic.

## Sources and attribution

- Contains data from The Spamhaus Project, DROP list (https://www.spamhaus.org/drop/).
- Contains data from FireHOL IP Lists, firehol_level1 (https://iplists.firehol.org/), which
  aggregates further sources (e.g. DShield, Feodo Tracker, Spamhaus DROP).
- Contains data from abuse.ch Feodo Tracker (https://feodotracker.abuse.ch/).

All data remains subject to the terms of the respective providers.

## License of the `c2-intel` files

The files `lists/unifi-c2-intel-v4.txt` / `-v6.txt` are adapted from
[C2IntelFeeds](https://github.com/drb-ra/C2IntelFeeds) by drb-ra (verified C2 IPs, 30-day window;
IPs extracted, filtered and reformatted) and are therefore licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): attribution required,
**non-commercial use only**, derivatives under the same license.

This license applies **only** to these files. All other files in `lists/` contain no C2IntelFeeds
data; each file states its sources, attributions and (where applicable) license in its header.
