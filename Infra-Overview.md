Last checked for accuracy: 2026-01-19

| Name | Role | IP  | Provider | Datacenter | Model | Disk | RAM | Bandwidth | OS  | Fs  | Cost |
| ---  | ---  | --- | ---      | ---        | ---   | ---  | --- | ---       | --- | --- | ---  |
| `bastion` | node (`system`) | `bastion.kiwix.org` | Scaleway | `PAR 2` | `DEV-1-M` | 40GB Block | 4G | 300Mbps |Bookworm | `/` (37G) | 19€/m |
| `control-plane` | SCW-managed | `api.scw.k8s.kiwix.org` | Scaleway | - | `Kosmos` | - | - | - | - | - | 180€/m |
| `imager-worker` | standalone | `worker.imager.kiwix.org` | Scaleway | `PAR 2` | `EM-B112X-SSD` | 2 x 1 TB SSD | 192G | 1Gbps | Trixie | `/` raid 1 (1.9T) | 95€/m |
| `storage` ⚠️ | node (`storage`) | `storage.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L110X-SATA` | 4 x 12 TB HDD | 96G | 1Gbps | Bookworm | `/` raid5 (32.7T) | 132€/m |
| `SRV-M` | node (`master`) | `srv-m.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L101X-SATA` | 2 x 6 TB HDD | 96G | 1Gbps | Trixie | `/data` raid0 (10.7T) | 44€/m |
| `SRV-S` | node (`dlservices`) | `srv-s.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-A116X-SSD` | 2 x 1TB SSD | 32G | 500Mbps | Trixie | `/data` raid1 (828G) | 28€/m |
| `SRV-B` | node (`browser`) | `srv-b.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L105X-SATA` | 4 x 6TB SSD | 96G | 1Gbps | Trixie | `/data` raid10 (10.7T) | 77€/m |
| `sisyphus` | standalone | `worker.zimit.kiwix.org` | Dedibox | `DC5` | `Start-2-M-SSD` | 1 x 250GB SSD | 16G | 250Mbps | Bookworm | `/` (237G) | 27€/m |
| `services` | node (`services`) | `services.k8s.kiwix.org` | Dedibox | `DC5` | `Pro-5-S` | 3 x 250GB SSD | 32G | 300Mbps | Bullseye | `/` raid5 (463G) | 70€/m |
| `stats` | node (`stats`) | `stats.k8s.kiwix.org` | Dedibox | `DC5` | `Pro-5-S-LE` | 2 x 250GB SSD | 32G | 300Mbps | Bullseye | `/` raid1 (237G) | 61€/m |
| `demo` | standalone | `demonic.hotspot.kiwix.org` | Dedibox | `DC3` | `Start-1-L` | 2 x 1TB SSD | 16G | 300Mbps | Bullseye | `/data` raid0 (1.7T) | 20€/m |
| `ondemand` | standalone | `ondemand-worker.openzim.org` | GANDI | `FR-SD6` | `V-R12` | 245 GB | 12G | 300Mbps | Bullseye | `/data` (220G) | sponsored (42€/m) |
| `mwcurator-b` | standalone | `instance-mwcurator-b.mwoffliner.wmcloud.org` | WM | `nova` | `g4.cores8.ram32.disk20` | 300 GB | 32G | - | Trixie | `/data` (300G) | - |
| `mwoffliner1b` | standalone | `mwoffliner1.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores8.ram16.disk20` | 300 GB | 16G | - | Trixie | `/data` (300G) | - |
| `mwoffliner2b` | standalone | `mwoffliner2.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores8.ram16.disk20` | 250 GB | 16G | - | Trixie | `/data` (250G) | - |
| `mwoffliner3b` | standalone | `mwoffliner3.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores8.ram16.disk20` | 250 GB | 16G | - | Trixie | `/data` (250G) | - |
| `mwoffliner4b` | standalone | `mwoffliner4.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores16.ram32.disk20` | 300 GB | 16G | - | Trixie | `/data` (300G) | - |


## bastion

- xx

## imager-worker

- [imager-service](https://github.com/offspot/imager-service) worker

### storage

> [!WARNING]
> Former/current storage server about to be migrated to SRV-M, SRV-S and SRV-B then decommissioned.

- xx

### SRV-M

nothing yet

### SRV-S

nothing yet

### SRV-B

nothing yet

## services

nothing yet

### stats

- xx

## demo

- [demo.hotspot.kiwix.org](https://demo.hotspot.kiwix.org/)

## sisyphus

- [zimfarm](https://farm.openzim.org) worker
- [zimit](https://zimit.kiwix.org) worker

### ondemand

- [zimfarm](https://farm.openzim.org) worker

## mwcurator-b

- [wp1](https://wp1.openzim.org)

## mwoffliner1b

- [zimfarm](https://farm.openzim.org) worker
- [zimit](https://zimit.kiwix.org) worker

## mwoffliner2b

- [zimfarm](https://farm.openzim.org) worker
- [zimit](https://zimit.kiwix.org) worker

## mwoffliner3b

- [zimfarm](https://farm.openzim.org) worker

## mwoffliner4b

- [zimfarm](https://farm.openzim.org) worker

## kathrin

Nothing yet

## athena18

- [zimfarm](https://farm.openzim.org) worker at [FIT/BRNO](https://www.fit.vut.cz/)