# aether-sub

Public Aether subscriptions using Cloudflare WARP MASQUE HTTP/3 endpoints.

## Subscription links

Import one of these URLs in Aether:

| Subscription | Raw URL | Profiles |
|---|---|---:|
| Combined | https://raw.githubusercontent.com/0rekid/aether-sub/main/subscription.txt | 8 |
| WARP only | https://raw.githubusercontent.com/0rekid/aether-sub/main/warp.txt | 4 |
| Aether → Psiphon | https://raw.githubusercontent.com/0rekid/aether-sub/main/psiphon.txt | 4 |

The combined subscription contains all eight profiles. The WARP-only list contains the four direct MASQUE profiles. The Aether → Psiphon list contains the four profiles that add Psiphon chaining.

**Note:** The `psiphon.txt` profiles are not standalone Psiphon tunnels. They retain the Aether/WARP MASQUE first hop and add Psiphon as the chained exit. The supplied links do not include a standalone Psiphon configuration.

## Security

These links contain public endpoint addresses and connection settings, not personal WARP identity credentials. Do not add exported identity files, private keys, WireGuard configs, or WARP+ license keys to this repository.

## Contents

- [subscription.txt](subscription.txt) — combined list.
- [warp.txt](warp.txt) — WARP-only list.
- [psiphon.txt](psiphon.txt) — Aether → Psiphon chained list.
