# ptpv2d (SHKim-HYU fork)

Minimal-patch fork of the classic [ptpv2d](https://code.google.com/p/ptpv2d)
(Google Code Archive, `ptpv2d-dev-20101107`) for use as a **passive-only
PTPv1 slave** on a Linux PC that shares an L2 domain with another PTP
slave (specifically tested against KUKA KRC4 RoboTeam, KSS 8.6.11).

Upstream was last updated ~2010 and its hosting (Google Code) is defunct;
this fork exists to keep a buildable snapshot with the minimum diff
required for modern toolchains and for safe coexistence with a KRC4.

## What this fork changes (and why)

Three of the four patches are **build-only** (the original source does
not compile on gcc >= 9). The fourth is the **functional patch** that
makes this build actually usable next to a KRC4.

| Commit | Kind | File | Purpose |
|---|---|---|---|
| `build: add <limits.h> include in arith.c` | compile | `application/src/arith.c` | `INT_MAX` undeclared on modern glibc |
| `build: align handleFollowUp/DelayResp/PDelayRespFollowUp signatures` | compile | `application/src/protocol.c` | forward declarations and call sites missed a `TimeInternal*` parameter |
| `feat(slave): disable Delay_Req transmission for passive-only operation` | runtime | `application/src/protocol.c` | short-circuits `issueDelayReq()` — see below |

B1 (opening up `#ifdef CONFIG_MPC831X` in `dep/net.c` so `-u ADDR`
actually skips multicast on all builds) was investigated but is **not**
applied here: with the functional patch above, Delay_Req is never sent
at all, so the destination is moot.

## Why `issueDelayReq()` is disabled

When a second PTP slave shares the same L2 domain as the KRC4 R2 slave
and transmits Delay_Req (whether to the multicast group 224.0.1.129 or
unicast to the master), R2 loses tight sync with its grandmaster (R1)
and its Delta starts to diverge. The packet traverses R2's internal
switching fabric and is processed by R2's PTP engine even though it is
not addressed to it, and that processing introduces microsecond-scale
jitter into R2's Sync-receive timestamps.

Four separate configurations were verified to reproduce this:

1. Debian `ptpd` (2.3.x, PTPv2-only) — doesn't apply; for reference.
2. Classic `ptpd` 1.1.0 with `-g`.
3. This ptpv2d built unmodified, with `-g -s 255 -v 65535 -i INIT`.
4. This ptpv2d with `-u 172.17.1.1` plus a patch to skip multicast — R2
   still diverged even though Delay_Req went unicast.

Python-based isolation (UDP + IGMP L3 join + `SO_TIMESTAMPING` but **no**
Delay_Req) reproduced R1 reception cleanly with R2 staying IN_SYNC,
confirming that Delay_Req transmission is the culprit. The accompanying
costs of disabling it are:

- one-way delay cannot be measured → a constant network-path bias
  (tens to hundreds of microseconds) on the absolute offset;
- frequency (drift) correction is still fully effective, which is the
  usual goal for a Linux PC slave.

## Build

```sh
sudo apt install -y build-essential libpcap-dev
cd application/src
make
```

Produces `application/src/ptpv2d`.

## Runtime (recommended flags for the KRC4 slave case)

```sh
sudo /opt/ptpv2d/sbin/ptpv2d \
    -b enp6s0.10 \
    -g -x \
    -s 255 -v 65535 -i INIT \
    -m 1 \
    -c -D \
    -f /var/log/ptpv2d/stats.csv \
    -n _DFLT
```

- `-g` slave only; `-x` forbid large clock step
- `-s 255 -v 65535 -i INIT` advertise as the worst possible clock so BMC
  on neighbors never picks us as a candidate
- `-m 1` bound the foreign-master list (minor robustness)
- `-n _DFLT` subdomain matching KRC4 `TimeSyncBase.xml`
- NTP / `systemd-timesyncd` must be disabled (otherwise they fight
  ptpv2d for control of the system clock):
  ```sh
  sudo timedatectl set-ntp false
  sudo systemctl disable --now systemd-timesyncd
  ```

## License and attribution

- Original ptpd by Kendall Correll, 2005-2007 (BSD 2-clause — see
  `application/ptpd_v1rc1_COPYRIGHT.txt`).
- ptpv2d additions by Alan K. Bartky / SNAP Networks (GPLv2).
- Patches in this fork (SHKim-HYU, 2026) are contributed under the same
  GPLv2 terms applicable to the modified files.
