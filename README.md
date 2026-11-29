*This project has been created as part of the 42 curriculum by muhakgul.*

# Born2beRoot

A hardened, minimal Debian 13 server built inside a VirtualBox virtual machine: encrypted LVM partitions, a strict password and sudo policy, a firewall, SSH on a custom port, and a monitoring script run by cron.

The virtual machine itself is not in this repository (the disk is several GB and contains password hashes). This repository documents how it was built and keeps the configuration and the script.

## Repository layout

| Path | Content |
| --- | --- |
| `scripts/monitoring.sh` | System monitoring script, printed on all terminals every 10 minutes |
| `configs/` | The relevant lines of every configuration file that was changed |
| `docs/notes-tr.md` | My study notes for the defense (Turkish) |

## Result at a glance

| Requirement | Implementation |
| --- | --- |
| Operating system | Debian 13 (trixie), no graphical interface |
| Disk | Encrypted partition (LUKS) managed with LVM |
| Hostname | `muhakgul42` |
| Users | `root` and `muhakgul` (member of `sudo` and `user42`) |
| Password policy | Expiry 30 days, min 2 days, warning 7 days, strong content rules |
| sudo | 3 attempts, custom message, full logging, TTY only, secure path |
| SSH | Port 4242 only, root login disabled |
| Firewall | UFW active at boot, only port 4242 open |
| Monitoring | `monitoring.sh` on all terminals every 10 minutes (cron) |

## Instructions

### Start the virtual machine

| Step | Prompt | What to enter |
| --- | --- | --- |
| 1 | Start the VM in VirtualBox | |
| 2 | `Please unlock disk sda5_crypt:` | Disk encryption passphrase |
| 3 | `muhakgul42 login:` | `muhakgul` and its password |

### Connect with SSH

The VM uses NAT, so the host cannot reach the VM address (`10.0.2.15`) directly. A VirtualBox port forwarding rule maps a host port to the VM's SSH port:

| Host | | Guest (VM) |
| --- | --- | --- |
| `127.0.0.1:10022` | → | `10.0.2.15:4242` |

```
ssh -p 10022 muhakgul@127.0.0.1
```

A host port above 10000 is used because 4242 may already be taken on the host. Inside the VM, SSH listens only on 4242.

### Signature

For the evaluation, `signature.txt` holds the SHA1 of the `.vdi` disk (`sha1sum <vm>.vdi` with the VM powered off). Booting the VM writes to the disk and changes the hash, so a copy of the `.vdi` was kept right after taking the signature and restored after each evaluation.

## Project description

### OS choice: Debian

I am new to system administration and the subject recommends Debian for beginners. It is easier to install and maintain, and `apt` and AppArmor are simple to understand.

| | Advantages | Disadvantages |
| --- | --- | --- |
| **Debian** | Easy installation and management · Very large community and documentation · Very stable | Older package versions · Shorter support cycle (about 5 years) |
| **Rocky Linux** | Enterprise standard, compatible with RHEL · Long support (about 10 years) · SELinux gives very fine control | Harder to install and configure · SELinux is complex for beginners |

### Comparisons

**Debian vs Rocky Linux**

| | Debian | Rocky Linux |
| --- | --- | --- |
| Origin | Community project since 1993; Ubuntu is based on it | Free rebuild of Red Hat Enterprise Linux, created in 2021 after CentOS ended |
| Packages | `.deb` with `dpkg`, `apt`, `aptitude` | `.rpm` with `rpm`, `dnf` |
| Security module | AppArmor | SELinux |
| Firewall | UFW (installed manually) | firewalld |
| Support cycle | About 5 years | About 10 years |

**apt vs aptitude** (both work on top of `dpkg` and resolve dependencies)

| | apt | aptitude |
| --- | --- | --- |
| Interface | Command line only | Command line and interactive text menu |
| Dependency conflicts | Usually one solution or stops | Proposes several solutions to choose from |
| Installed by default | Yes | No |

**AppArmor vs SELinux**

Both are Mandatory Access Control (MAC) modules. Normal Linux permissions depend on the user running a program, so a compromised program running as root can do anything. MAC adds rules per program that even root cannot bypass.

| | AppArmor | SELinux |
| --- | --- | --- |
| Default on | Debian, Ubuntu | Rocky, RHEL, Fedora |
| Rules based on | File paths, one profile per program | Labels on every file, process and port |
| Modes | enforce, complain | enforcing, permissive, disabled |
| Status command | `sudo aa-status` | `sestatus` |

**UFW vs firewalld**

| | UFW | firewalld |
| --- | --- | --- |
| Model | Simple allow/deny rules per port | Zones: a trust level per network connection |
| Runtime vs permanent | Rules are permanent | Runtime and permanent settings kept separately |
| Example | `ufw allow 4242` | `firewall-cmd --add-port=4242/tcp --permanent` |

**VirtualBox vs UTM**

| | VirtualBox | UTM |
| --- | --- | --- |
| Developer | Oracle, open source | Open source, interface on top of QEMU |
| Host systems | Windows, Linux, macOS | macOS |
| Best for | Intel/AMD (x86) computers | Apple Silicon Macs |
| Disk file | `.vdi` | `.qcow2` |

Both are type 2 hypervisors: they run as applications on the host and share its CPU, RAM, disk and network with an isolated guest.

### Partitioning

```
NAME                    SIZE TYPE  MOUNTPOINTS
sda                      15G disk
├─sda1                  549M part  /boot
├─sda2                    1K part
└─sda5                 14.5G part
  └─sda5_crypt         14.4G crypt
    ├─LVMGroup-root       4G lvm   /
    ├─LVMGroup-home     1.2G lvm   /home
    ├─LVMGroup-swap     3.1G lvm   [SWAP]
    ├─LVMGroup-var      1.2G lvm   /var
    ├─LVMGroup-srv      1.2G lvm   /srv
    ├─LVMGroup-tmp      1.2G lvm   /tmp
    └─LVMGroup-var--log 1.9G lvm   /var/log
```

| Layer | Role |
| --- | --- |
| `sda1` | `/boot`, not encrypted: GRUB must read the kernel before anything can decrypt the disk |
| `sda2` | Extended partition, only a container for `sda5` |
| `sda5` → `sda5_crypt` | Encrypted with LUKS; one passphrase unlocks everything inside |
| `LVMGroup` | LVM volume group: a pool made from the decrypted space |
| Logical volumes | Cut from the pool; can be resized later, and new disks can be added to the pool |

Separate volumes isolate problems: if `/var/log` fills up, `/` keeps its free space and the system keeps running.

### Security policies

**Password policy** (`configs/login.defs.excerpt`, `configs/common-password.excerpt`)

- Age rules in `/etc/login.defs` (30 / 2 / 7), applied to existing users with `chage`.
- Content rules with `pam_pwquality`: at least 10 characters, one uppercase, one lowercase, one digit, no more than 3 identical characters in a row, no username, 7 characters different from the old password, enforced for root.
- All passwords, including root's, were changed after the configuration.

| Advantages | Disadvantages |
| --- | --- |
| Guessing and brute force attacks are harder | Frequent changes lead to predictable patterns |
| A leaked password works for 30 days at most | People may write passwords down |

**sudo** (`configs/sudoers.excerpt`)

| Rule | Purpose |
| --- | --- |
| `passwd_tries=3` | 3 attempts on a wrong password |
| `badpass_message` | Custom message on a wrong password |
| `logfile="/var/log/sudo/sudo.log"` | One line per command: who, when, from which terminal, what |
| `log_input,log_output` | Keystrokes and output of each command are also recorded |
| `requiretty` | sudo only works from a real terminal |
| `secure_path` | Commands are searched only in these folders, so a fake program in a user's `PATH` cannot run as root |

**SSH** (`configs/sshd_config.excerpt`): port 4242 avoids most automated scans on port 22; root login is disabled because `root` is a known account name, and every action stays tied to a person.

**Firewall**: `Default: deny (incoming), allow (outgoing)`, with a single rule for 4242.

### Services

| Service | Package | Purpose |
| --- | --- | --- |
| SSH server | `openssh-server` | Remote access on port 4242 |
| Firewall | `ufw` | Only port 4242 open |
| sudo | `sudo` | Controlled root access with logging |
| AppArmor | `apparmor` | Mandatory access control |
| Password quality | `libpam-pwquality` | Password content rules |
| cron | `cron` | Runs `monitoring.sh` every 10 minutes |

### monitoring.sh

Each line collects one piece of information with a command pipeline and stores it in a variable; the last line uses `wall` to print everything on all terminals. root's crontab runs it (`configs/crontab.root`). `*/10` means every minute that is a multiple of 10, not "10 minutes after boot".

| Line | Command |
| --- | --- |
| Architecture | `uname -a` |
| Physical / virtual CPUs | `/proc/cpuinfo` with `grep`, `sort`, `uniq`, `wc -l` |
| Memory usage | `free` with `awk` |
| Disk usage | `df -Bm` / `df -Bg` with `awk` |
| CPU load | `top -bn1` with `awk` |
| Last boot | `who -b` |
| LVM use | `lsblk` |
| TCP connections | `/proc/net/sockstat` |
| Logged in users | `users \| wc -w` (one word per session) |
| Network | `hostname -I`, `ip link show` |
| sudo commands | `journalctl _COMM=sudo` |

Stopping the script without editing it: `sudo systemctl stop cron` (now) and `sudo systemctl disable cron` (at boot).

## Problems I ran into

| Problem | Cause | Fix |
| --- | --- | --- |
| `wall` messages did not reach SSH terminals | On Debian 13, `wall` reads sessions from systemd-logind, and SSH sessions are registered there without a TTY (Debian bug #1087644) | Recreate `/run/utmp` at boot and give `wall` the `tty` group (`configs/utmp-tmpfiles.conf`). Side effect: a manual `wall` prints twice on SSH terminals, because they appear in both sources. |
| `sudoers` / `chage` lines copied from a PDF failed | The PDF used curly quotes (`”`) and an en dash (`–-`) | Type straight quotes and two normal hyphens |
| Could not leave the VirtualBox window | The default host key on Linux is right Ctrl, which a Mac keyboard does not have | Changed the host key in File → Preferences → Input |
| `ssh` refused the connection after reinstalling | The new VM had a new host key | `ssh-keygen -R "[127.0.0.1]:10022"` |
| A guide suggested editing the `pam_unix` line | Removing `use_authtok` can let a password skip the quality check | Left the line as shipped |

## Resources

| Topic | Resource |
| --- | --- |
| Debian administration | [Debian Administrator's Handbook](https://debian-handbook.info/) |
| Manual pages | [manpages.debian.org](https://manpages.debian.org/): `sudoers`, `pam_pwquality`, `login.defs`, `chage`, `ufw`, `sshd_config`, `crontab`, `wall` |
| AppArmor | [Debian Wiki: AppArmor](https://wiki.debian.org/AppArmor) |
| LVM | [Debian Wiki: LVM](https://wiki.debian.org/LVM) |
| VirtualBox | [VirtualBox User Manual](https://www.virtualbox.org/manual/) |
| Installation | A Turkish step-by-step installation guide shared among 42 Istanbul students |

### Use of AI

| Task | How AI (Claude) was used |
| --- | --- |
| Learning | Explanations of virtualization, LVM, LUKS, PAM, sudo options, UFW, SSH and cron |
| Troubleshooting | Diagnosing the `wall` / SSH issue on Debian 13 and the VirtualBox host key |
| Defense | Mock evaluation following the official evaluation sheet |
| README | Help structuring this file |

The installation and all configuration were done by hand on the virtual machine.
