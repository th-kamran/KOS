# KOS

KOS is a reproducible Fedora Workstation environment designed for:

- Business
- AI
- Coding
- Study

## Base system

- Fedora Linux 44 Workstation + GNOME
- HP ProDesk 600 G3 Mini
- Intel Core i5-7500T, 4 cores / 4 threads
- 16 GB DDR4-2400 RAM, currently single-channel
- 256 GB SATA SSD
- UEFI + Secure Boot enabled
- LUKS encryption + btrfs
- Empty M.2 2280 NVMe slot available for a future upgrade

## Repository layout

- `ansible/` — future automated system roles
- `config/` — KOS contexts, commands, GNOME settings, Quadlets
- `packages/` — documented package lists
- `bench/` — performance benchmark scripts and results
- `docs/` — decisions, runbooks, and reliability notes

## Current status

- v0.1: Fedora installed; essential hardware verified
- v0.2: baseline recorded; first measured boot improvement accepted
- Next: v0.3 coding environment
