# Linux Filesystem Hierarchy (FHS)

The Linux filesystem is organized as a **single inverted tree**, starting at the root directory `/`.

Here’s a quick overview of the main directories:

| Directory | Purpose |
|-----------|---------|
| `/`       | Root of the filesystem |
| `/bin`    | Essential user commands (e.g. `ls`, `cp`) |
| `/boot`   | Boot files (e.g. kernel, GRUB) |
| `/dev`    | Device files (e.g. `/dev/sda`) |
| `/etc`    | System configuration files |
| `/home`   | User directories (`/home/user`) |
| `/lib`    | Essential system libraries |
| `/media`  | Mount points for external drives |
| `/opt`    | Optional or third-party software |
| `/proc`   | Virtual files for system info (kernel, processes) |
| `/root`   | Home directory for root user |
| `/run`    | Runtime data for processes |
| `/sbin`   | System binaries (used by root) |
| `/tmp`    | Temporary files (cleared on reboot) |
| `/usr`    | User utilities and applications |
| `/var`    | Variable data (logs, cache, mail, etc.) |

> All files and directories in Linux stem from `/`, no matter which disk or partition they are on.

![Linux Filesystem Hierarchy](https://cdn.hashnode.com/res/hashnode/image/upload/v1719322457140/02fdbf2c-f4fa-438b-af2f-c23f59f9ddf4.png)