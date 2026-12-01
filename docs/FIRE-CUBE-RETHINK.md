# Fire TV Cube: Rethink filtering and Netflix WireGuard

Device-specific session notes, 2026-12-01. This is a manually configured setup,
not an automated installation feature of this fork. The launcher code and its
working HOME takeover are unchanged by this documentation update.

## Tested device and purpose

- Third-generation Fire TV Cube, AFTGAZL (gazelle), Fire OS 7 / Android 9, API 28.
- Build observed during this session: PS7718.5826N; 32-bit Android userspace.
- Samsung S90C inputs remain controlled locally by the launcher's IR tiles.
- Keep local Amazon update filtering active while optionally routing only
  Netflix through WireGuard to a FRITZ!Box in another home network.

Android permits one active VPN service per user. Starting the standalone
WireGuard app displaces personalDNSfilter's local VPN. Rethink combines the
local firewall/DNS filtering and the optional WireGuard tunnel in one service.
This conflict explains a gap in filtering; it does not prove that a particular
Amazon update caused the earlier HOME takeover problem.

## Installed configuration

| Component | Session configuration |
|---|---|
| Rethink | Official v0.5.5u, package `com.celzero.bravedns` |
| Local service | DNS + firewall mode; Android always-on VPN configured; boot autostart enabled |
| Android VPN lockdown | Not enabled; reboot/failure recovery still needs testing |
| DNS | System DNS, so the resolver follows the current network |
| Local domain rules | 420 blocked domains and one allowlisted domain, each with exact and wildcard rules: 842 entries |
| OTA firewall | Both `com.amazon.device.software.ota` and `com.amazon.device.software.ota.override` blocked on Wi-Fi and mobile data |
| Appstore | Automatic app updates switched off separately |
| Remote WireGuard | Manually enabled/disabled; only `com.netflix.ninja` assigned |
| Appearance | Dark, selected under Configure > Settings > Appearance |
| Other VPN apps | Standalone WireGuard and personalDNSfilter retained; personalDNSfilter autostart disabled |

The OTA packages share a UID on this device. Firewall rules apply to that UID;
check package ownership again before reproducing this on another device.
Fire OS refused attempts to disable these protected OTA packages. Filtering and
firewall rules are additional barriers, not proof that every future update path
is blocked.

The domain rules were migrated from the existing personalDNSfilter setup, with
`origin-updates.amazon.com` added. A stale router-address override was omitted.
Rethink's downloadable on-device blocklist feature still displays Disabled:
these migrated rules are custom domain rules, shown separately under Firewall.

**Keep Rethink itself running.** Its Home-screen Stop button stops local filtering
as well as VPN handling. To switch Netflix routing, use the individual WireGuard
profile switch in Advanced mode. Do not start the standalone WireGuard app while
relying on Rethink for filtering.

The remote profile was left enabled at the end of the session. Switching it off
and back on with the physical Fire TV remote is not yet usable. Also verify the
profile's lockdown setting before assuming Netflix will use the normal connection
when the profile is off; that off-state behavior remains to be confirmed.

## Version compatibility

The working APK is the official
[v0.5.5u release](https://github.com/celzero/rethink-app/releases/tag/v0.5.5u),
asset `rethink-53.apk`.

SHA-256:
`a2da069b37054c9395328139e800a291f2ee7dccae5dd3a914659aaf049b4a2c`

The tested v0.5.6 and v0.5.8 builds crashed on this Cube with SIGSYS in native
code, involving syscall 422 (`futex_time64`). This is consistent with the
[reported Go/Android compatibility issue](https://github.com/golang/go/issues/83366).
The v0.5.5u build ran successfully. This is a device compatibility observation,
not a recommendation to permanently stay on an older release. Retest a suitable
newer build before upgrading. No modified Rethink APK is included in this fork.

## Confirmed checks and open work

Confirmed during the session:

- The owner tested Jellyfin and Netflix successfully, and subsequently confirmed
  Netflix worked with the Rethink WireGuard profile enabled.
- The profile showed a connection and transferred traffic; only Netflix was mapped.
- `softwareupdates.amazon.com` resolved to a local block response while an ordinary
  test domain resolved to a public address. This tests that domain, not every OTA path.
- Dark mode made the DNS choices readable in a device screenshot.

Still open:

- **Remote navigation:** D-pad focus gets stuck on the mode selector container and
  profile card. Advanced and the profile switch cannot reliably be reached with
  the Fire TV remote. ADB taps worked; a permanent TV UI fix is deferred.
- **DNS fallback:** the owner saw "Error: using fallback DNS". It was no longer
  displayed in the later check and name resolution worked. The cause is unresolved;
  do not label it fixed merely because the message disappeared.
- **Recovery:** test reboot, network changes, service failure, and repeated manual
  tunnel on/off transitions, including Netflix behavior when the tunnel is off.
- **Update coverage:** continue checking blocked connections; do not claim a
  complete or permanent prevention of Amazon updates from these limited tests.

## Relationship to the existing scripts

The upstream scripts still install and verify personalDNSfilter. They do not
provision Rethink, import its rules, or validate this combined VPN setup.
`verify.sh` can therefore report a missing personalDNSfilter VPN even when
Rethink is running. Do not report the upstream full verification as passed for
this arrangement.

The launcher's existing filter wake-up logic also targets personalDNSfilter.
Its autostart setting was disabled in this manual setup. Running `dnsfilter.sh`,
`all.sh`, or a restore procedure can change that arrangement; review and back up
the Rethink configuration before using those procedures. The existing restore
script is not a full rollback of this manual Rethink migration.

## Private backups

Keep Rethink backups, WireGuard configuration exports, signing keys and device
logs outside the repository. Rethink exports may contain private tunnel keys.
Do not publish profile endpoints, network addresses, account identifiers or
screenshots containing them. Keep a private configuration backup before changing
Rethink versions or building a future TV-specific variant.
