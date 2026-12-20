# RHEL SysOps Intensive Lab

Hands-on Linux administration lab using Rocky Linux 9 and AlmaLinux 9
containers on an Ubuntu EC2 host.

## Lab coverage

1. LVM physical volumes, volume groups, logical volumes, XFS and swap.
2. Rocky Linux and AlmaLinux systemd-enabled containers.
3. DNF, RPM verification, GPG checks and a local package repository.
4. Linux users, groups, password aging, sudo and ACLs.
5. systemd, Apache HTTP Server, journald and SELinux administration.
6. firewalld, custom services and NetworkManager.
7. SSH key authentication, rsync backups, systemd timers, cron retention
   and restore verification.
8. Online LVM expansion, XFS growth and swap expansion.

## Architecture

- Host: Ubuntu EC2
- Application container: Rocky Linux 9
- Backup container: AlmaLinux 9
- Container network: rhelnet
- Backup filesystem: XFS on LVM
- Backup transport: SSH and rsync

## Security notes

This is a controlled lab environment. SSH password authentication and
root login were disabled. The dedicated backup account uses SSH keys.
The lab used `UsePAM no` for this key-only SSH account to resolve the
container PAM account failure; this bypasses PAM account and session
processing and should not be copied blindly into production.

## Verification

See [docs/evidence-summary.md](docs/evidence-summary.md) for the
verified task outcomes.

## Disclaimer

Educational lab environment. Review all configuration and security
settings before adapting them to production systems.
