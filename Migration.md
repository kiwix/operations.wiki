# Urgent

| Status | Source | Service | Containers |
| --- | --- | --- | --- |
| ✅ | drive.farm.openzim.org | download-server | |
| ✅ | drive.offspot.it | download-server | |
| ✅ | stats.kiwix.org | download-server | `matomo-db`, `matomo-app`, `matomo-web`, `matomo-backup` |
| ☑️ | CI ssh upload | download-server | |
| ⁉️ | ftpd | download-server | DNS to change |
| ⁉️ | rsyncd | download-server | DNS to change |
| ⁉️ | tmp.kiwix.org | download-server | DNS to change |
| ⁉️ | download.openzim.org | download-server | DNS to change |
| ⁉️ | mirror.download.kiwix.org | download-server | DNS to change |
| ☑️ | library.kiwix.org | download-server | |
| ⁉️ | matomo-log-analytics-download | download-server |  Needs logrotate |
| ⁉️ | matomo-log-analytics-openzim | download-server | Needs logrotate (node-level [#3](https://github.com/kiwix/k8s/issues/3) ?) |
| ☑️ | mirrorbrain-backup | download-server | |
| ☑️ | download.kiwix.org | download-server | `mirrorbrain-db`, `mirrorbrain-update`, `mirrorbrain-web` |
| ☑️ | download-backup | download-server | ❓ Must sort-out backup strategy: keep single repo or not |
| ⁉️ | zimfarm-receiver | download-server | DNS to change and UPLOAD_URI on zimfarm disp |


# Non-urgent

| Status | Source | Service | Containers |
| --- | --- | --- | --- |
| ✅ | pwa.kiwix.org | sloppy | |
| ✅ | moz-extension.kiwix.org | sloppy | |
| ✅ | zimfarm-watcher | download-server | |
| ☑️ | monitoring.openzim.org | download-server | |
| ☑️ | dev.library.kiwix.org | download-server  | |
| ☑️ | watcherbot | sloppy | |
| ☑️ | wiki.kiwix.org | sloppy | |
| ☑️ | wiki.openzim.org | sloppy | |
| ☑️ | metrics.kiwix.org | sloppy | |
| ☑️ | cms.openzim.org | sloppy | `cms-db`, `cms-app`, `cms-web`, `cms-backup` |
| ☑️ | cardshop.hotspot.kiwix.org | sloppy | `scheduler`, `scheduler-mongo`, `scheduler-mongo-backup`, `manager`, `manager-mariadb`, `manager-mariadb-backup` |
| ☑️ | farm.openzim.org | sloppy | `dispatcher`, `dispatcher-mongo`, `dispatcher-mongo-backup`, `ui` |
| ☑️ | youzim.it | sloppy | `dispatcher`, `dispatcher-mongo`, `farm-ui`, `ui` |