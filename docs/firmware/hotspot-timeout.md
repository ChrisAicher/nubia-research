# Hotspot timeout and client disconnection — Z2571N

Tested on Nubia Z2571N, Android 16, December 2026.

## Effective timeout configuration

With automatic hotspot shutdown set to Never in the device UI, the following values were observed:

| Source | Field | Value |
|---|---|---|
| `settings list global` | `soft_ap_timeout_enabled` | `1` |
| `dumpsys wifi` — active SoftApManager | `AutoShutdownEnabled` | `false` |
| Same | `mTimeoutEnabled` | `false` |
| Same | `mIdleShutdownTimeoutMillis` | `0` |

The active SoftApManager values were independently present in the 17 and 20 December snapshots. Therefore, the global setting alone is not a reliable indicator of the effective hotspot idle-shutdown policy on this firmware. For diagnostics, prefer the active SoftApManager configuration and runtime state. This is an observed discrepancy, not a reconstruction of the vendor's complete settings precedence logic.

## Client disconnects without hotspot shutdown

The 17 December Wi-Fi snapshot reported an active tethered SoftApManager in `StartedState`, with its interface up and no connected clients. Its event history showed association changes on 16 December without a transition out of StartedState. The 20 December snapshot similarly showed an active tethered SoftApManager, interface up, and repeated association changes.

The handset was reported to keep its hotspot enabled even when a client could no longer connect. These observations distinguish client association failures from hotspot shutdown; they do not prove that the radio was continuously reachable, identify the initiating side of a disconnection, or establish a firmware fault. A separate uptime check during the earlier incident did not indicate an intervening handset reboot.

## Reproduction

Read-only diagnostic commands:

```sh
adb shell settings get global soft_ap_timeout_enabled
adb shell dumpsys wifi
adb shell dumpsys tethering
adb shell uptime
adb shell getprop sys.boot.reason
adb shell settings get global boot_count
```

Check the active SoftApManager rather than stopped entries in the manager history. Association-change events alone do not explain why a station disconnected. Driver/hostapd reason codes or synchronised client-side logs would be needed to narrow the cause.

## Status

Investigation paused; the underlying disconnection cause remains unresolved. There is no established causal connection to the [overnight reboot and preload investigation](reboot-and-preloads.md). Only selected diagnostic fields are published; raw logs and network identifiers remain private.
