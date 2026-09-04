Last checked for accuracy: 2026-01-19

| Name | Role | IP  | Provider | Datacenter | Model | Disk | RAM | Bandwidth | OS  | Fs  | Cost |
| ---  | ---  | --- | ---      | ---        | ---   | ---  | --- | ---       | --- | --- | ---  |
| [`bastion`](#bastion) | node (`system`) | `bastion.kiwix.org` | Scaleway | `PAR 2` | `DEV-1-M` | 40GB Block | 4G | 300Mbps | Bookworm | `/` (37G) | 19€/m |
| [`proxy6`](#proxy6) | standalone | `proxy6.kiwix.org` | Scaleway | `WAW 2` | `STARDUST-1-S` | 10GB Block | 1G | 100Mbps | Trixie | `/` (10G) | 4€/m |
| `control-plane` | SCW-managed | `api.scw.k8s.kiwix.org` | Scaleway | - | `Kosmos` | - | - | - | - | - | 105€/m |
| [`imager-worker`](#imager-worker) | standalone | `worker.imager.kiwix.org` | Scaleway | `PAR 2` | `EM-B112X-SSD` | 2 x 1 TB SSD | 192G | 1Gbps | Trixie | `/` raid 1 (1.9T) | 95€/m |
| [`SRV-M`](#SRV-M) | node (`master`) | `srv-m.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L105X-SATA` | 4 x 6 TB HDD | 96G | 1Gbps | Trixie | `/data` raid0 (21.7T) | 44€/m |
| [`SRV-S`](#SRV-S) | node (`dlservices`) | `srv-s.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-A116X-SSD` | 2 x 1TB SSD | 32G | 500Mbps | Trixie | `/data` raid1 (828G) | 28€/m |
| [`SRV-B`](#SRV-B) | node (`browser`) | `srv-b.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-L105X-SATA` | 4 x 6TB HDD | 96G | 1Gbps | Trixie | `/data` raid5 (16.3T) | 77€/m |
| [`sisyphus`](#sisyphus) | standalone | `worker.zimit.kiwix.org` | Dedibox | `DC5` | `Start-2-M-SSD` | 1 x 250GB SSD | 16G | 250Mbps | Bookworm | `/` (237G) | 27€/m |
| [`services`](#services) | node (`services`) | `services.k8s.kiwix.org` | Dedibox | `DC5` | `Pro-5-S` | 3 x 250GB SSD | 32G | 300Mbps | Bullseye | `/` raid5 (463G) | 70€/m |
| [`services`](#services) | node (`services`) | `services.k8s.kiwix.org` | Dedibox | `DC5` | `Pro-4-L` | 3 x 500GB SSD | 32G | 500Mbps | Trixie | `/` raid5 (100G) `/` raid5 (900G) | 70€/m |
| [`stats`](#stats) | node (`stats`) | `stats.k8s.kiwix.org` | Dedibox | `DC5` | `Pro-5-S-LE` | 2 x 250GB SSD | 32G | 300Mbps | Bullseye | `/` raid1 (237G) | 61€/m |
| [`stats`](#stats) | node (`stats`) | `stats.k8s.kiwix.org` | Scaleway | `PAR 2` | `EM-A116X-SSD` | 2 x 1.02T SSD | 32G | 1Gbps | Trixie | `/` raid1 (100G) `/data` raid1 (900G) | 28€/m |
| [`demo`](#demo) | standalone | `demonic.hotspot.kiwix.org` | Dedibox | `DC3` | `Start-1-L` | 2 x 1TB SSD | 16G | 300Mbps | Bullseye | `/data` raid0 (1.7T) | 20€/m |
| [`hotspot-dl`](#hotspot-dl) | node (`hotspot-dl`) | `scw.dl.hotspot.kiwix.org` | `PAR2` | `EM-L101X-SATA` | `2 x 6 TB HDD` | `96G` | 1Bbps | Trixie | `/data` raid0 (11T) | 44€/m |
| [`ondemand`](#ondemand) | standalone | `ondemand-worker.openzim.org` | GANDI | `FR-SD6` | `V-R12` | 245 GB | 12G | 300Mbps | Bullseye | `/data` (220G) | sponsored (42€/m) |
| [`mwcurator-b`](#mwcurator-b) | standalone | `instance-mwcurator-b.mwoffliner.wmcloud.org` | WM | `nova` | `g4.cores8.ram32.disk20` | 300 GB | 32G | - | Trixie | `/data` (300G) | - |
| [`mwoffliner1b`](#mwoffliner1b) | standalone | `mwoffliner1.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores8.ram16.disk20` | 300 GB | 16G | - | Trixie | `/data` (300G) | - |
| [`mwoffliner2b`](#mwoffliner2b) | standalone | `mwoffliner2.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores8.ram16.disk20` | 250 GB | 16G | - | Trixie | `/data` (250G) | - |
| [`mwoffliner3b`](#mwoffliner3b) | standalone | `mwoffliner3.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores8.ram16.disk20` | 250 GB | 16G | - | Trixie | `/data` (250G) | - |
| [`mwoffliner4b`](#mwoffliner4b) | standalone | `mwoffliner4.mwoffliner.eqiad1.wikimedia.cloud` | WM | `nova` | `g4.cores16.ram32.disk20` | 300 GB | 16G | - | Trixie | `/data` (300G) | - |
| [`rhys`](#rhys) | standalone |  | Kelson cave | ? | ? | 1T | 8G | - | Trixie | - | - |


```sh
kubectl get pods --all-namespaces --field-selector metadata.namespace!=kube-system,metadata.namespace!=cert-manager,metadata.namespace!=grafana,metadata.namespace!=ingress-nginx,spec.nodeName=<NODE-ID-HERE>
k get cronjob --all-namespaces -o=custom-columns='NS:.metadata.namespace,NAME:.metadata.name,NODE:spec.jobTemplate.spec.template.spec.nodeSelector.k8s\.kiwix\.org/role' |grep <ROLE-HERE>
```

## bastion

- SSH ProxyJump host for SSH access to all the other servers
- `cluster-backup` cronjob
- Zimfarm Status Page
- Zimit Status Page

```
cluster-backup   cluster-backup-29481180-m9fs8                                scw-kiwix-prod-foreign-fd47028c64314d1d98b4cbd
debug            debug-network-tools-daemonset-5ktgm                          scw-kiwix-prod-foreign-fd47028c64314d1d98b4cbd
zimfarm          status-deployment-68bf96c9fd-rdsjk                           scw-kiwix-prod-foreign-fd47028c64314d1d98b4cbd
zimit            status-deployment-567f555599-9l2dk                           scw-kiwix-prod-foreign-fd47028c64314d1d98b4cbd
```

## proxy6

- [proxy6.kiwix.org](https://github.com/kiwix/operations/wiki/IPv6-Proxy) IPv6 SOCKS5 Proxy


## imager-worker

- [Imager Service](https://imager.kiwix.org) worker

## storage

> [!WARNING]
> Former/current storage server about to be migrated to SRV-M, SRV-S and SRV-B then decommissioned.

- [Offspot drive](https://drive.offspot.it) and its backup
- [download.kiwix.org](https://download.kiwix.org)
  - Mirrorbrain DB (postgres) and its backup
  - Mirrorbrain
  - Files backups
  - mirror probe cronjob
  - files hash cronjob
  - geoeip update cronjob
- [mirror.download.kiwix.org](https://mirror.download.kiwix.org)
- [clients.library.kiwix.org](https://clients.library.kiwix.org)
  - library generator
  - kiwix serve
  - static files server
  - varnish frontend
- [browse.library.kiwix.org](https://browse.library.kiwix.org)
  - library generator
  - kiwix serve(s)
  - varnish frontend with anubis
  - update kiwix-serve template job
  - log uploader
- [dev.library.kiwix.org](https://dev.library.kiwix.org)
  - library generator
  - kiwix serve
- [download.openzim.org](https://download.openzim.org)
  - log uploader
- Dropbox service (files upload via scp)
- FTP service
- [opds.library.kiwix.org](https://opds.library.kiwix.org)
  - kiwix serve(s)
  - varnish frontend with anubis
  - log uploader
- [library.kiwix.org](https://library.kiwix.org) redirect
- permalinks generator
  - ZIM
  - releases (kiwix, openzim)
  - nightly (kiwix, openzim)
  - WP1
- nightly cleaning job
- releases feed generator
- rsync service
- [tmp.kiwix.org](https://tmp.kiwix.org) and its backup
  - cleanup job
- Zimfarm receiver
- Zimfarm watcher (for stackoverflow)

```
debug       debug-network-tools-daemonset-kgx4t                        1/1     Running     0          343d
offspot     drive-backup-29481120-k42jx                                0/1     Completed   0          11h
offspot     drive-backup-manual-k6p-r4vwm                              0/1     Completed   0          406d
offspot     drive-deployment-67b449c64d-cnm5s                          1/1     Running     0          343d
zim         backup-mirrorbrain-db-29481300-pl9qz                       0/1     Completed   0          8h
zim         clients-demo-generator-29481780-qgkvl                      0/1     Completed   0          45m
zim         clients-library-kiwixserve-deployment-7c8f6746b6-ksx4h     1/1     Running     0          48d
zim         clients-library-staticserver-deployment-658bf5454f-w4gcx   1/1     Running     0          264d
zim         clients-library-webcache-deployment-697cb7cc85-vhg65       1/1     Running     0          264d
zim         demo-library-backend-deployment-8679f8c8bb-hjnj2           1/1     Running     0          48d
zim         demo-library-backend-deployment-8679f8c8bb-jlsc9           1/1     Running     0          48d
zim         demo-library-frontend-deployment-78f67cb89d-7wczr          2/2     Running     0          131d
zim         dev-library-deployment-7b5b444b5-jbwbb                     1/1     Running     0          3h35m
zim         dev-library-generator-29481820-5zc6f                       0/1     Completed   0          5m28s
zim         download-openzim-deployment-5b4b68db75-xr46w               2/2     Running     0          374d
zim         downloads-logrotate-29481180-fh8w7                         0/1     Completed   0          10h
zim         dropbox-deployment-6d494db559-df2zn                        1/1     Running     0          16d
zim         ftpd-deployment-bd67976f-5blhc                             1/1     Running     0          343d
zim         kiwix-archive-downloads-backup-29481120-w9ncz              0/1     Completed   0          11h
zim         kiwix-other-downloads-backup-29481120-zwcsw                0/1     Completed   0          11h
zim         kiwix-release-downloads-backup-29481120-kkfbr              0/1     Completed   0          11h
zim         library-catalog-backend-deployment-85fd5565ff-7k85q        1/1     Running     0          48d
zim         library-catalog-backend-deployment-85fd5565ff-llpqs        1/1     Running     0          48d
zim         library-data-backend-deployment-6c48bb798f-7dfn6           1/1     Running     0          229d
zim         library-data-backend-deployment-6c48bb798f-v866l           1/1     Running     0          229d
zim         library-frontend-deployment-76cd4b48d-9wzqm                1/1     Running     0          147d
zim         library-frontend-root-deployment-584c866dd7-h2vr7          1/1     Running     0          251d
zim         library-generator-29481810-hlrsq                           0/1     Completed   0          15m
zim         manual-log-uploader-bt257                                  1/1     Running     0          31d
zim         maps-generator-29481780-mhwnc                              0/1     Completed   0          45m
zim         mb-makehashes-29481128-4zqjl                               0/1     Completed   0          11h
zim         mb-probe-mirrors-29481825-2fzwb                            0/1     Completed   0          28s
zim         mb-update-db-29481760-8555r                                0/1     Completed   0          65m
zim         mb-update-db-29481820-974qm                                1/1     Running     0          5m28s
zim         mb-update-geoip-29481124-99lw7                             0/1     Completed   0          11h
zim         mb-update-hashes-29481790-jnv6h                            0/1     Completed   0          35m
zim         mirror-download-deployment-76bf49db8c-stp56                1/1     Running     0          145d
zim         mirrorbrain-db-sts-0                                       1/1     Running     0          351d
zim         mirrorbrain-web-deployment-7b5c44b6d8-pv4jx                1/1     Running     0          131d
zim         openzim-downloads-backup-29481120-57fbv                    0/1     Completed   0          11h
zim         receiver-deployment-5457b748c5-nf4hd                       1/1     Running     0          46d
zim         releases-feed-gen-29481795-bs6m4                           0/1     Completed   0          30m
zim         rsyncd-deployment-b7dfb46c5-zpdkc                          1/1     Running     0          5d2h
zim         tmp-cleanup-files-29481240-zkj4z                           0/1     Completed   0          9h
zim         tmp-kiwix-deployment-6fddc4c9f6-2v85l                      1/1     Running     0          343d
zim         update-kiwixserve-template-56qvt                           0/1     Completed   0          48d
zim         upload-demo-library-logs-29481300-rt5x5                    0/1     Completed   0          8h
zim         upload-kiwix-logs-29481270-2dbd2                           0/1     Completed   0          9h
zim         upload-library-logs-29479860-jdqvc                         0/1     Completed   0          32h
zim         upload-library-logs-29481300-5zrw6                         1/1     Running     0          8h
zim         upload-openzim-logs-29481240-vtw4t                         0/1     Completed   0          9h
zimfarm     watcher-deployment-5c8754df99-pz8bx                        1/1     Running     0          15d
offspot          drive-backup                     storage
zim              backup-mirrorbrain-db            storage
zim              clients-demo-generator           storage
zim              dev-library-generator            storage
zim              downloads-logrotate              storage
zim              kiwix-archive-downloads-backup   storage
zim              kiwix-other-downloads-backup     storage
zim              kiwix-release-downloads-backup   storage
zim              library-generator                storage
zim              maps-generator                   storage
zim              mb-makehashes                    storage
zim              mb-probe-mirrors                 storage
zim              mb-update-db                     storage
zim              mb-update-geoip                  storage
zim              mb-update-hashes                 storage
zim              openzim-downloads-backup         storage
zim              releases-feed-gen                storage
zim              remove-nightlies                 storage
zim              tmp-cleanup-files                storage
zim              upload-demo-library-logs         storage
zim              upload-kiwix-logs                storage
zim              upload-library-logs              storage
zim              upload-openzim-logs              storage
```

## SRV-M

nothing yet

## SRV-S

nothing yet

## SRV-B

nothing yet

## services

- Bittorrent Tracker (`tracker.openzim.org:6969`)
- [Imager Service](https://imager.kiwix.org)
  - API DB (mongo) and its backup
  - API
  - UI DB (mariadb) and its backup
  - UI
  - UI files backup
- [CMS](https://cms.openzim.org)
  - API DB (postgres) and its backup
  - API
  - UI
- [Apple App Donation API Endpoint](https://api.donation.kiwix.org/)
- [drives.kiwix.org](https://drives.kiwix.org/) drive accessor
- [ORY Admin UI](https://login.kiwix.org)
- [Mirrors QA](https://mirrors-qa.kiwix.org)
  - API DB and its backup
  - API
  - Scheduler worker
  - UI (Metabase)
  - UI DB (postgres) and its backup
- [Nautilus Service](https://nautilus.openzim.org)
  - API DB and its backup
  - API
  - API Worker
  - UI
  - UI DB (redis)
- [Mozilla JS Extension](https://moz-extension.kiwix.org)
- [Kiwix JS PWA](https://pwa.kiwix.org)
- [openZIM Test Website](https://website.test.openzim.org/)
- www.kiwix.org (Cyon) files and DB backup
- [Kiwix Wiki](https://wiki.kiwix.org/) and its backup
- [openZIM Wiki](https://wiki.openzim.org/) and its backup
- [dev-drive](https://dev.kiwix.org) and its backup
- [Zimfarm](https://farm.openzim.org)
  - API DB (postgres) and its backup
  - API
  - Background tasks worker
  - report-youtube-api-keys cronjob
  - UI
  - Drive and its backup
- [Zimit](https://zimit.kiwix.org)
  - API DB (postgres) and its backup
  - API
  - Background tasks worker
  - UI (farm)
  - Drive and its backup
  - Frontend API
  - Frontend UI

```
bittorrent       tracker-deployment-df7f8dc76-dpns7                           scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         api-db-backup-29480283-sk4hn                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         api-db-deployment-5b686c845f-fs2v7                           scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         api-deployment-58644d7bd5-b5qgw                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         ui-db-backup-29481120-n6kjt                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         ui-db-deployment-6ddf86b648-7lc4v                            scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         ui-deployment-774584dc6f-8kvxn                               scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         ui-media-backup-29481120-m4tdf                               scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cms              api-db-backup-29480284-lh649                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cms              api-db-deployment-9d476bcb4-j5sfx                            scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cms              api-deployment-795b9dfd56-kptbt                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cms              ui-deployment-b9656c4d4-2xllc                                scw-kiwix-prod-foreign-8dd780078597459d8d396a8
debug            debug-network-tools-daemonset-9vtsr                          scw-kiwix-prod-foreign-8dd780078597459d8d396a8
donation         api-deployment-575d6684-t2tkp                                scw-kiwix-prod-foreign-8dd780078597459d8d396a8
drives           drives-app-64b9ff47dc-88wnz                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
drives           drives-backup-29481120-d4h22                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
drives           drives-backup-manual-t99-vksh4                               scw-kiwix-prod-foreign-8dd780078597459d8d396a8
login            ory-admin-ui-deployment-55ff95b77-99vrm                      scw-kiwix-prod-foreign-8dd780078597459d8d396a8
mirrors-qa       api-db-backup-29480285-wz54t                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
mirrors-qa       api-db-sts-0                                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
mirrors-qa       api-deployment-656fff457d-g2lqs                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
mirrors-qa       scheduler-deployment-5bcd4cb794-9glnt                        scw-kiwix-prod-foreign-8dd780078597459d8d396a8
mirrors-qa       ui-db-backup-29480285-jbjqr                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
mirrors-qa       ui-db-sts-0                                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
mirrors-qa       ui-deployment-b7bbd4475-qqnwg                                scw-kiwix-prod-foreign-8dd780078597459d8d396a8
nautilus         api-db-backup-29480285-wfsfr                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
nautilus         api-db-sts-0                                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
nautilus         api-deployment-54f686fcb9-9l674                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
nautilus         api-worker-deployment-f5d474df9-snwqt                        scw-kiwix-prod-foreign-8dd780078597459d8d396a8
nautilus         frontend-deployment-569fcd5845-zfj4x                         scw-kiwix-prod-foreign-8dd780078597459d8d396a8
nautilus         redis-sts-0                                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
pwa              mozext-deployment-6b8974b4f6-rww44                           scw-kiwix-prod-foreign-8dd780078597459d8d396a8
pwa              pwa-deployment-857b89fd5-l8jmf                               scw-kiwix-prod-foreign-8dd780078597459d8d396a8
test             test-deployment-69ccf5c96-mdp68                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
test             test-website-deployment-cf87d7f84-42nfq                      scw-kiwix-prod-foreign-8dd780078597459d8d396a8
website          db-backup-29481120-6gffq                                     scw-kiwix-prod-foreign-8dd780078597459d8d396a8
website          files-backup-29481120-pbp4h                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
wiki             kiwix-wiki-backup-29481120-lw6dl                             scw-kiwix-prod-foreign-8dd780078597459d8d396a8
wiki             kiwix-wiki-deployment-6885c48fc4-hpbg7                       scw-kiwix-prod-foreign-8dd780078597459d8d396a8
wiki             openzim-wiki-backup-29480286-72bgw                           scw-kiwix-prod-foreign-8dd780078597459d8d396a8
wiki             openzim-wiki-deployment-749f4c877-hx85r                      scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zim              dev-drive-backup-29481120-lp2hf                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zim              dev-drive-backup-manual-zg7-ww9l5                            scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zim              dev-drive-deployment-5c79d74479-tjjxb                        scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zim              svc-borg-accessor-mfb5z                                      scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zim              svc-mb-update-geoip-29481124-kw9gm                           scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zim              svc-mirrorbrain-db-sts-0                                     scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zim              svc-mirrorbrain-web-deployment-574d678fbb-rhbzl              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          api-deployment-59dcbffd4c-5knp9                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          api-deployment-59dcbffd4c-m6cfc                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          api-postgres-db-backup-29480285-5nxks                        scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          api-postgres-db-sts-0                                        scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          background-tasks-deployment-58cd48c87f-tk5fl                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          drive-backup-29481120-qff7d                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          drive-deployment-8d8bfd9bb-v4jmt                             scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          report-youtube-api-keys-29366040-b6r96                       scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          report-youtube-api-keys-29453880-rdpz6                       scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          report-youtube-api-keys-manual-v2n-jh5lb                     scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimfarm          ui-deployment-5bf9bb59b8-zzk2j                               scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            api-deployment-797f8946c4-blgqd                              scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            api-postgres-db-backup-29480285-fmssw                        scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            api-postgres-db-deployment-0                                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            background-tasks-deployment-556df448d4-kvjv5                 scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            drive-backup-29481120-8k7pw                                  scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            drive-deployment-69db87d77c-f7td5                            scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            farm-ui-deployment-64f57697c5-fslj9                          scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            zimit-frontend-api-deployment-5bd58d9df5-76zfc               scw-kiwix-prod-foreign-8dd780078597459d8d396a8
zimit            zimit-frontend-ui-deployment-574dff6877-rvvxq                scw-kiwix-prod-foreign-8dd780078597459d8d396a8
cardshop         api-db-backup                    services
cardshop         ui-db-backup                     services
cardshop         ui-media-backup                  services
cms              api-db-backup                    services
drives           drives-backup                    services
mirrors-qa       api-db-backup                    services
mirrors-qa       ui-db-backup                     services
nautilus         api-db-backup                    services
website          db-backup                        services
website          files-backup                     services
wiki             kiwix-wiki-backup                services
wiki             openzim-wiki-backup              services
zim              dev-drive-backup                 services
zim              svc-mb-update-geoip              services
zimfarm          api-postgres-db-backup           services
zimfarm          drive-backup                     services
zimfarm          report-youtube-api-keys          services
zimit            api-postgres-db-backup           services
zimit            drive-backup                     services
```

## stats

- [Our Matomo instance](https://stats.kiwix.org)
  - DB (mysql) and its backup
  - Archive job
  - App (php)
  - Frontend (nginx)
- Zimfarm's monitoring

```
debug            debug-network-tools-daemonset-ddmsw                          scw-kiwix-prod-foreign-7aaa98d57ede4cf0ba95d14
stats            backup-29478300-thzcb                                        scw-kiwix-prod-foreign-7aaa98d57ede4cf0ba95d14
stats            matomo-app-deployment-77c58995d6-lg859                       scw-kiwix-prod-foreign-7aaa98d57ede4cf0ba95d14
stats            matomo-archive-29481665-hcjdp                                scw-kiwix-prod-foreign-7aaa98d57ede4cf0ba95d14
stats            matomo-db-sts-0                                              scw-kiwix-prod-foreign-7aaa98d57ede4cf0ba95d14
stats            matomo-web-deployment-564dd8d6d6-x2p7f                       scw-kiwix-prod-foreign-7aaa98d57ede4cf0ba95d14
zimfarm          monitoring-deployment-5ffc6f59ff-785pr                       scw-kiwix-prod-foreign-7aaa98d57ede4cf0ba95d14
stats            backup                           stats
stats            matomo-archive                   stats
```

## demo

- [demo.hotspot.kiwix.org](https://demo.hotspot.kiwix.org/)

### hotspot-dl

- [imager](https://imager.kiwix.org/) images (both custom and Content Bundles) HTTP host at [scw.dl.hotspot.kiwix.org](https://scw.dl.hotspot.kiwix.org/) worker

## sisyphus

- [zimfarm](https://farm.openzim.org) worker
- [zimit](https://zimit.kiwix.org) worker

### ondemand

- [zimfarm](https://farm.openzim.org) worker

## mwcurator-b

- [wp1](https://wp1.openzim.org)
- [wp1-selection-tool](https://github.com/openzim/wp1_selection_tools)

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

## rhys

Promox host, running a github-runner VM for openZIM org and a github-runner VM for Kiwix org