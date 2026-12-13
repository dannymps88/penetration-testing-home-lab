# Troubleshooting and change log

| ID | Issue | Investigation and action | Result |
|---|---|---|---|
| CHG-001 | Optional VirtualBox installer dependencies | Identified that Python bindings were not needed | Installation continued |
| CHG-002 | VM import and menu differences | Located import/open workflow and advanced settings | Kali booted |
| CHG-003 | APT download stalled | Located active repository configuration; selected official HTTPS endpoint; preserved signing key and backup | Upgrade completed (reported) |
| CHG-004 | Initial packet loss | Compared virtual adapter modes; identified NAT/Internal Network mismatch | Corrected intended network configuration |
| CHG-005 | Guest appeared frozen | Restarted Kali | Cause not established |
| CHG-006 | Missing IPv4 address after restart | Inspected interface and NetworkManager profile; configured static addressing | IPv4 connectivity established |

## Diagnostic approach
I checked virtual adapter settings, interface state, addressing and package configuration separately rather than treating connectivity failures as a single problem.

The package mirror was a suspected cause of stalled downloads, not a proven server-side fault. The adapter mismatch was identified directly. NetworkManager interference with a temporary address was a plausible explanation rather than independently established causation.

## Remaining controls
Verify lab-only connectivity, both guests' reboot persistence and recovery snapshots. Replace default credentials on the assessment VM. Keep the intentionally vulnerable training VM isolated.