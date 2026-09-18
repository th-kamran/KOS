# KOS v0.2 Performance Baseline

## Installed base
- Fedora Linux 44 Workstation with GNOME
- Internal 256 GB SATA SSD
- LUKS encryption and btrfs
- UEFI and Secure Boot enabled

## Accepted change
PERF-001: disabled NetworkManager-wait-online.service.

Reason: the desktop should not wait for a fully established network connection before appearing.

Rollback command:
sudo systemctl enable NetworkManager-wait-online.service

## Boot results
Userspace before PERF-001: 20.423 seconds
Userspace after boot 1: 9.089 seconds
Userspace after boot 2: 8.929 seconds
Userspace after boot 3: 9.141 seconds
Average after PERF-001: 9.053 seconds

Result: about 11.370 seconds saved, or 55.7 percent faster userspace boot.

## Idle baseline
RAM available: about 14.1 GiB
RAM used: about 1.7 GiB
zram swap: 8 GiB, unused
Load average: 0.06
CPU idle: about 94.6 percent
I/O wait: 0.0 percent

## Reliability
Wi-Fi works after PERF-001.
Ethernet works after PERF-001.
