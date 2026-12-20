# Lab Evidence Summary

## Task 1 — LVM and filesystem
- Created `vg_lab` using `/dev/loop11p1`.
- Created `lv_backup` with XFS and mounted it at `/srv/rhel-lab/backup`.
- Created and activated a 128 MiB swap logical volume.
- Recorded filesystem and swap UUIDs.

## Task 2 — Container provisioning
- Built Rocky Linux 9 and AlmaLinux 9 systemd-enabled images.
- Started `app01` and `bkp01` on `rhelnet`.
- Verified container networking and backup mount.

## Task 3 — Package administration
- Installed and verified Apache packages.
- Tested RPM integrity and repaired intentional permission drift.
- Created a local DNF repository and installed `tree` from it.

## Task 4 — Identity and access
- Created users and administrative groups.
- Configured password aging, account locking, sudo rules and ACLs.
- Verified sudoers syntax.

## Task 5 — Services and logging
- Configured persistent journald storage.
- Corrected Apache configuration and verified HTTP response.
- Configured systemd restart behavior.
- Prepared SELinux administration evidence.

## Task 6 — Firewall and networking
- Configured firewalld service and SSH source restriction.
- Started NetworkManager and configured the dummy management interface.

## Task 7 — SSH and backups
- Verified key-based backup SSH connectivity.
- Created rsync pull backups and compressed archives.
- Enabled a 15-minute systemd timer.
- Configured archive retention and weekday usage-report cron jobs.
- Verified archive contents and passed the restore comparison.

## Task 8 — Online storage expansion
- Added `/dev/loop12p1` to `vg_lab`.
- Extended `lv_backup` by 600 MiB and grew XFS online.
- Confirmed the XFS shrink attempt was rejected.
- Extended swap by 64 MiB.
- Preserved the original swap UUID.

## Final observed storage
- Volume group: `vg_lab`
- Physical volumes: 2
- Backup logical volume: approximately 1.17 GiB
- Swap logical volume: 192 MiB
- Remaining VG free space: approximately 648 MiB
