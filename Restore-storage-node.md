This describes how to restore from a "blank" storage node, supposing the machine has been completely lost.

- order a machine
  - currently we use a EM-L110X-SATA (CPU Intel Xeon E5 1410 v2, RAM 96 GB, Disks 4 x 12 TB HDD) at Scaleway
- install latest Debian
  - RAID 1 for /boot (512M)
  - RAID 5 for / (the rest)
- wait for RAID array synchronization to complete (it consumes lots of IOs)
  - `mdadm --detail /dev/md1`
- 