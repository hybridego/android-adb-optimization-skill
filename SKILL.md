---
name: android-adb-optimization
description: Use when tuning Android over ADB. Read-only first.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [android, adb, performance, battery, diagnostics]
    related_skills: [mobile-device-automation, android-emulator, agent-device]
    homepage: https://github.com/hybridego/android-adb-optimization
---

# Android ADB Optimization

Tune a phone the user owns, over ADB, without root. Phase 1 only reads. Do not change a setting, whitelist, process, or compiler filter until the user names the items to apply.

UI driving belongs to `mobile-device-automation`. Emulator-only work belongs to `android-emulator`. This skill is the diagnostic and the approved tune-up.

## When to Use

Use when the user asks to diagnose, speed up, or tune an Android phone they own, over ADB, without root. Do not use it to tap through an app (`mobile-device-automation`) or to drive an emulator (`android-emulator`).

## Hard rules

- No root. If a file is missing or permission-denied, say so. Do not invent the metric.
- Never `pm clear`. It wipes app data and logins. There is no cache-only adb clear on current Samsung builds (`pm clear --help` is not a cache switch).
- Never disable Doze, force-idle, or thermal limits. Never lower CPU floors or turn throttling off.
- Never touch dialer, SMS, IMS, Knox, Play services, banking, payment, or the system Doze whitelist (`cmd deviceidle sys-whitelist`).
- Re-read every value immediately before changing it. The rollback line uses that read, not a remembered default.
- One change set per approval. Apply only the named items.
- Do not write IMEI, serial, fused location, SSID, BSSID, phone numbers, or message bodies into the report, the wiki, or a saved dump. Redact `mLastGenericLocation` if you keep a deviceidle capture.

## Phase 1 — read only

Confirm `adb devices` shows `device`. Record manufacturer, model, device, hardware, Android release, SDK, One UI (`ro.build.version.oneui`), security patch, and uptime. Then the five checks below. Command shapes are in `references/commands.md`.

### 1. Memory and ZRAM

Read `/proc/meminfo`, `/sys/block/zram0/mm_stat`, `/sys/block/zram0/comp_algorithm`, and `dumpsys meminfo` (PSS and the RAM summary, not RSS alone).

- `MemAvailable` and dumpsys `status normal` matter more than `MemFree`.
- ZRAM health is compressed-size versus original-size in `mm_stat`, plus SwapTotal/SwapFree. `/proc/swaps` is often denied; that is not a missing zram.
- `oom_kill` in `/proc/vmstat` is the kill count. Direct reclaim far below kswapd means the phone is not thrashing right now.
- PSI (`/proc/pressure/*`) is absent on some Samsung kernels. Say it is unmeasurable. Do not guess pressure.
- A large cached app is not a leak. Flag a process that stays in `D` (disk sleep) across a quiet recheck, not one that is merely big.

### 2. CPU and thermals

Load average is not CPU use. On Exynos/Samsung, TrustZone and interactive kernel threads sit in `D` for the whole boot and inflate load into the high teens while the CPUs are idle.

- Sample `/proc/stat` twice, about two seconds apart, and compute busy percent from the delta. Cross-check `top` idle and `dumpsys cpuinfo` TOTAL.
- Ignore a cpuinfo window taken while `dumpsys package`, `dumpsys usagestats`, or `cmd package compile` is running. That load is the diagnostic.
- `dumpsys thermalservice`: status `0` is `THERMAL_STATUS_NONE`. Report AP, battery, and skin. Sysfs thermal zones are often unreadable; do not invent trip points.
- A big-core minimum that the cores are sitting on, with the maximum unchanged, is a policy floor, not throttling.

### 3. Background and battery

Read `dumpsys deviceidle` and separate **user** whitelist from **system** whitelist. Charging plus a recently locked screen leaves Doze in `ACTIVE`. That is normal. Do not disable Doze to "test" it.

For each **user** whitelist package, read usage stats (`lastTimeUsed`, `appLaunchCount`, `lastTimeComponentUsed`, standby `used=`). Classify:

- Keep: messengers and other apps used in the last few days, phone-adjacent tools the user still opens, and anything also required for calls or messages.
- Confirm: user-whitelist only, no launches in the stats window (treat "about 60 days or more" as the stale bar), and not a boot-started gesture, audio, or accessibility feature. A settings screen unopened for months does not prove the background feature is unused.
- Removing a user entry does nothing if the same package is on the system whitelist. Say that. Do not `sys-whitelist` it.

### 4. Display and smoothness

`dumpsys display` supported modes are the panel. A framework vote of 0–120 on a phone whose only mode is 60 Hz is not a 120 Hz lock. Do not write `peak_refresh_rate` to chase it.

Read the three animation settings. `null` means unset, which is the platform default (1.0). Rollback for an unset key is `settings delete`, not `settings put 1.0`.

ART, from `dumpsys package <pkg>`: `speed-profile` is already optimized. `verify` / `vdex` on a daily-use app (launcher, main messenger) is the compile candidate. Do not compile apps the usage stats show as untouched. A controlled jank run needs the screen on; do not wake the phone during Phase 1. An HWC missed-frame ratio is a clue, not a benchmark.

### 5. Storage and network

Judge `/data` (or the emulated volume), not the read-only system image. A system or `dm-*` mount at 100% full is normal.

App cache bytes from `dumpsys diskstats` can be large, especially Play Store. With tens of gigabytes free, cache is not the speed problem. Clearing it is Manual Only, in Settings, cache only.

Photos and DCIM are Manual Only. Never delete them from adb. Report folder totals, not a list of dated personal albums.

DNS: many Samsung builds have no `nslookup` and no `dumpsys dnsresolver`. ICMP to `1.1.1.1` versus `8.8.8.8` is path RTT, not DNS latency. A hostname ping is only an upper bound. Do not set Private DNS from that. Wi-Fi RX PHY rate while the screen is off can collapse to a power-save rate (6 Mbps is a known floor). Retest with the screen on before calling the link broken. Do not print the SSID.

## Recommendations

Every suggestion is one of:

- Low Risk — reversible settings with a one-line rollback. Still wait for a yes.
- Confirm First — process stop, user-whitelist edit, or `cmd package compile`.
- Manual Only — Settings UI cache clear, photo cleanup, OS updates, anything adb cannot do without wiping data.

Do not recommend `pm trim-caches` or a global cache wipe when free space is healthy.

Animation scales at 0.5 are Low Risk and only change perceived motion on a 60 Hz panel. They are not the fix for disk sleep or a `verify` compiler filter.

## Phase 2 — apply only what was named

Re-read settings, user whitelist, dexopt lines, and whether the target process is still in `D`. Then:

- Animation: `settings put` the three scales. If animator was `null`, remember `settings delete` as the rollback.
- User whitelist: `cmd deviceidle whitelist -<package>` and the `+` form to undo. Never the system list.
- Stuck background process: `am force-stop <package>` only when the screen is off or the user is not in that app. Reopening the app is the rollback. This does not delete data.
- ART: `cmd package compile -m speed-profile -f <package>`. Confirm the new line is `speed-profile` and `reason=cmdline`. Rollback is `-m verify -f`. If it stays `verify`, the profile was missing; stop. Do not loop.

Compile warms the SoC. Wait, then measure again. Say so if AP rose by about a degree and thermal status is still 0.

## Before and after

Same conditions both times: screen on or off, charging or not, and no `dumpsys package` or compile inside the CPU window. Compare CPU-busy percent, MemAvailable, swap used, thermal status, and the dexopt line. Do not compare load average. It tracks kernel `D` threads.

Phase 1 numbers from an earlier, heavier session are not the "before" if you have since walked storage or compiled. Take a fresh pair around the change.

## What to leave alone

Security-patch age, especially on an end-of-life phone, is a report item. adb cannot patch it. Do not suggest root or a custom ROM unless the user asks.

Full command card: `references/commands.md`.
