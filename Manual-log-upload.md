A few services are not using [matomo](https://stats.kiwix.org) directly but rely on an importer that parses web server logs and imports those into matomo.

Should this fail for any reason, we may need to manually re-import the logs. This describes the procedure.

- Must be one of [download-kiwix](https://github.com/kiwix/k8s/blob/main/zim/download-kiwix/upload-kiwix-logs.cronjob.yaml), [download-openzim](https://github.com/kiwix/k8s/blob/main/zim/download-openzim/upload-openzim-logs.cronjob.yaml), [library-kiwix](https://github.com/kiwix/k8s/blob/main/zim/library/upload-library-logs.cronjob.yaml), [demo-library-kiwix](https://github.com/kiwix/k8s/blob/main/zim/library/upload-demo-library-logs.cronjob.yaml)
- Date(s) to re-import should be less than 30d (see [downloads-logrotate](https://github.com/kiwix/k8s/blob/main/zim/downloads-logrotate.cronjob.yaml))
- Start [manual-log-uploader](https://github.com/kiwix/k8s/blob/main/zim/manual-log-uploader.job.yaml) and attach to shell
- export `MATOMO_SITE_ID` to the site you're targeting
- Logs for date YYYY-MM-DD is in file `/var/log/nginx/<project>/access.log-YYYY-MM-<DD+1>.gz`
- Extract the gzip file `gunzip -k <access.log-xxxx.gz>`(you need to do it from the machine itself since FS is readonly from within container)
- set `LOG_PATH` to full path of the extracted file
- set `HOST` to the domain-name of the website
- run `import-log`

Example for `2022-07-10`:

```sh
kubectl apply -f zim/manual-log-uploader.job.yaml
```

```sh
cd /var/log/nginx/download-kiwix
gunzip -k access.log-20220711.gz
MATOMO_SITE_ID=2 HOST=download.kiwix.org LOG_PATH=/var/log/nginx/download-kiwix/access.log-20220711 import-log
rm ./access.log-20220711
```

```sh
kubectl delete job manual-log-uploader
```


----

```
MATOMO_SITE_ID=2 HOST=download.kiwix.org
MATOMO_SITE_ID=6 HOST=download.openzim.org
MATOMO_SITE_ID=13 HOST=library.kiwix.org
MATOMO_SITE_ID=16 HOST=browse.library.kiwix.org
```