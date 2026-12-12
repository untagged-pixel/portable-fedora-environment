# Portable Fedora Environment

## Overview

This project implements a portable, hardware-independent computing environment backed by version control and multi-location backups.

The goal is to maintain a consistent, secure workspace that is not tied to any single device and can be rebuilt or migrated at any time.

---

## Architecture

### Compute Layer

* External SSD running Fedora Linux
* LUKS disk encryption
* Boots across multiple systems (validated on MeLE mini PC and ThinkPad E14)

### Host Systems

* MeLE Mini PC (Windows host)
* Lenovo ThinkPad E14 (secondary host)

The operating environment is fully externalized. Host systems remain unchanged.

---

## Key Features

* Portable operating system (bootable across devices)
* Full disk encryption (LUKS)
* Zero dependency on host OS
* Clean separation between personal environment and host machines
* Reproducible system state

---

## Implementation

* Created bootable USB using Fedora Media Writer
* Installed Fedora directly to external SSD (full disk)
* Enabled LUKS encryption for data protection
* Validated cross-device boot compatibility

---

## Challenges and Resolutions

### USB Write Protection / Partition Issues

Resolved using disk cleanup and partition reset tools.

### Fedora Media Check Failure

Identified as non-blocking and bypassed.

### Disk Mount Conflicts

Live environment auto-mounted target disk; resolved via manual unmount and wipe.

### Device Identification Errors

Resolved by validating disk via size and label (Samsung T7) instead of device name.

### BIOS Boot Loop (Windows Host)

Caused by Fast Boot; resolved by disabling Fast Boot in firmware.

---

## Version Control and Documentation

This environment is documented and tracked using Git.

Repository structure is used as a lab notebook for:

* infrastructure design
* configuration notes
* system decisions
* iterative changes over time

Workflow:

git add .
git commit -m "description of change"
git push

---

## Backup Strategy

A three-copy model is implemented:

1. Local working repository
2. GitHub remote repository
3. Synology NAS mirror backup

### Mirror Backup

Full repository backups are created using:

git clone --mirror https://github.com/untagged-pixel/portable-fedora-environment.git

### NAS Replication

Backups are mirrored to NAS using robocopy:

cd $HOME\github-backups\portable-fedora-environment.git; git remote update; robocopy $HOME\github-backups "\bens_nas\my files\github-backups" portable-fedora-environment.git /MIR

This ensures full history and redundancy across systems.

---

## Skills Demonstrated

* Linux deployment and configuration
* Disk management and partitioning
* Bootloader and firmware troubleshooting
* System-level debugging under constraint
* Data protection and encryption decisions
* Version control (Git) for infrastructure documentation
* Backup strategy design and automation
* Network storage integration (Synology NAS)

---

## Design Principles

* Environment independence over device dependence
* Reproducibility over convenience
* Documentation over memory
* Simplicity over over-engineering
* Controlled systems over ad-hoc setups

---

## Outcome

A fully portable, encrypted Linux environment with:

* cross-device compatibility
* persistent configuration
* version-controlled documentation
* automated multi-location backups

This project demonstrates practical system design, troubleshooting capability, and infrastructure thinking.
