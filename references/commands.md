# Command card

Read-only unless the section says Apply. Quote package names. Do not chain an apply command into a read.

## Identity

```bash
adb devices -l
adb shell getprop ro.product.manufacturer
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.hardware
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.build.version.oneui
adb shell getprop ro.build.version.security_patch
adb shell uptime
```

Do not record the serial from `adb devices` in the report.

## Memory

```bash
adb shell cat /proc/meminfo
adb shell cat /sys/block/zram0/mm_stat
adb shell cat /sys/block/zram0/comp_algorithm
adb shell cat /sys/block/zram0/disksize
adb shell dumpsys meminfo
```

`mm_stat` fields start with original size, compressed size, mem used. Permission denied on `/proc/swaps` or `/proc/pressure/*` is a finding, not a cue to use root.

## CPU and thermal

```bash
adb shell 'head -n 1 /proc/stat; sleep 2; head -n 1 /proc/stat'
adb shell dumpsys cpuinfo
adb shell dumpsys thermalservice
adb shell 'ps -A -o STAT,NAME' 
```

Busy percent is non-idle delta over total delta of the two `/proc/stat` cpu lines (user, nice, system, idle, iowait, irq, softirq). Count processes whose STAT starts with `D` before blaming load average.

Frequency, read-only:

```bash
adb shell 'for c in /sys/devices/system/cpu/cpu[0-9]*; do echo -n "$(basename $c) "; echo -n "cur="; cat $c/cpufreq/scaling_cur_freq; echo -n " max="; cat $c/cpufreq/scaling_max_freq; echo -n " min="; cat $c/cpufreq/scaling_min_freq; echo; done'
```

## Doze whitelist and usage

```bash
adb shell dumpsys deviceidle
adb shell dumpsys usagestats
```

User apps are the `Whitelist user apps:` block. System apps are the block above it. `mScreenOn`, `mCharging`, and `mState` explain why Doze is not idle.

From usage stats, keep the newest `lastTimeUsed` per package and ignore `1970-01-01`. Also read `appLaunchCount` and `lastTimeComponentUsed`. Standby `used=+Nd` is time since last use.

## Display, animation, ART

```bash
adb shell settings get global window_animation_scale
adb shell settings get global transition_animation_scale
adb shell settings get global animator_duration_scale
adb shell dumpsys display
adb shell dumpsys package <package>
```

Dexopt line to trust: `arm64: [status=...] [reason=...]`.

## Storage and network

```bash
adb shell df -h /data /storage/emulated/0
adb shell dumpsys diskstats
adb shell dumpsys wifi
```

Parse diskstats cache arrays in parallel with package names. Do not walk DCIM into the report file by file. From wifi, keep standard, RSSI, frequency, and link speeds. Drop SSID and BSSID.

ICMP, not DNS:

```bash
adb shell ping -c 4 -W 2 1.1.1.1
adb shell ping -c 4 -W 2 8.8.8.8
```

## Apply — only after a named yes

Animation, when the user asked for it. Re-read first.

```bash
adb shell settings put global window_animation_scale 0.5
adb shell settings put global transition_animation_scale 0.5
adb shell settings put global animator_duration_scale 0.5
```

Rollback when the three reads were `1.0`, `1.0`, and `null`:

```bash
adb shell settings put global window_animation_scale 1.0
adb shell settings put global transition_animation_scale 1.0
adb shell settings delete global animator_duration_scale
```

User Doze entry. Confirm the package is not on the system whitelist if you expect the removal to matter.

```bash
adb shell cmd deviceidle whitelist -<package>
adb shell cmd deviceidle whitelist +<package>
```

Process stop. Not `pm clear`.

```bash
adb shell am force-stop <package>
```

ART. Re-read the dexopt line after `Success`.

```bash
adb shell cmd package compile -m speed-profile -f <package>
adb shell cmd package compile -m verify -f <package>
```

## Do not run

- `pm clear`, including on Play Store
- `cmd deviceidle disable`, `force-idle`, `step`
- `cmd deviceidle sys-whitelist`
- `settings put` for Private DNS, refresh rate, or `stay_on_while_plugged_in` as a tune-up
- anything under `/sys` that writes a thermal or cpufreq limit
