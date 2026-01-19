| Name | Role | IP  | Provider | Datacenter | Model | Disk | RAM | Bandwidth | OS  | Fs  | Cost |
| ---  | ---  | --- | ---      | ---        | ---   | ---  | --- | ---       | --- | --- | ---  |
| `imager-worker` | standalone | `worker.imager.kiwix.org` | Scaleway | `PAR 2` | `EM-B112X-SSD` | 2 x 1 TB SSD | 192G | 1Gbps | Trixie | `/` raid 1 (1.9T) | ??? |
| `storage` ⚠️ | node (`storage`) | `storage.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L110X-SATA` | 4 x 12 TB HDD | 96G | 1Gbps | Bookworm | `/` raid5 (32.7T) | ??? |
| `SRV-M` | node (`master`) | `srv-m.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L101X-SATA` | 2 x 6 TB HDD | 96G | 1Gbps | Trixie | `/data` raid0 (10.7T) | ??? |
| `SRV-S` | node (`dlservices`) | `srv-s.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-A116X-SSD` | 2 x 1TB SSD | 32G | 500Mbps | Trixie | `/data` raid1 (828G) | ??? |
| `SRV-B` | node (`browser`) | `srv-b.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L105X-SATA` | 4 x 6TB SSD | 96G | 1Gbps | Trixie | `/data` raid10 (10.7T) | ??? |
| `sisyphus` | standalone | `worker.zimit.kiwix.org` | Dedibox | `DC5` | `Start-2-M-SSD` | 1 x 250GB SSD | 16G | 250Mbps | Bookworm | `/` (237G) | 16€/m |
| `services` | node (`services`) | `services.k8s.kiwix.org` | Dedibox | `DC5` | `Pro-5-S` | 3 x 250GB SSD | 32G | 300Mbps | Bullseye | `/` raid5 (463G) | 40€/m |
| `stats` | node (`stats`) | `stats.k8s.kiwix.org` | Dedibox | `DC5` | `Pro-5-S-LE` | 2 x 250GB SSD | 32G | 300Mbps | Bullseye | `/` raid1 (237G) | 40€/m |
| `demo` | standalone | `demonic.hotspot.kiwix.org` | Dedibox | `DC3` | `Start-1-L` | 2 x 1TB SSD | 16G | 300Mbps | Bullseye | `/data` raid0 (1.7T) | ??€/m |
| `ondemand` | standalone | `ondemand-worker.openzim.org` | GANDI | `FR-SD6` | `V-R12` | 245 GB | 12G | 300Mbps | Bullseye | `/data` (220G) | sponsored (42€/m) |


## Scaleway

### Elastic Metal (dedicated servers)

#### imager-worker

- [imager-service](https://github.com/offspot/imager-service) worker

### storage

> [!WARNING]
> Former/current storage server about to be migrated to SRV-M, SRV-S and SRV-B then decommissioned.

- xx

### SRV-M

- xx

### SRV-S

- xx

### SRV-B

- xx


## Dedibox

### sisyphus

- [zimit](https://zimit.kiwix.org) worker

### services

- xx

### stats

- xx

### demo

- [demo.hotspot.kiwix.org](https://demo.hotspot.kiwix.org/)

### ondemand

- [zimfarm](https://farm.openzim.org) worker