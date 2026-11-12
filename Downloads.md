<div align="center"><strong>

[Downloads](https://github.com/kiwix/operations/wiki/Downloads) | [Mirroring](https://github.com/kiwix/operations/wiki/Mirroring) | [Load-balancer](https://github.com/kiwix/operations/wiki/Load%E2%80%90balancer)

</strong></div>

---

| Files | Location | Server |
| ---  | --- | --- |
| Kiwix releases | [https://master.download.kiwix.org/release/](https://master.download.kiwix.org/release/) | `SRV-M` |
| Kiwix nightly | [https://master.download.kiwix.org/nightly/](https://master.download.kiwix.org/nightly/) | `SRV-M` |
| Kiwix archives | [https://archive.download.kiwix.org/](https://archive.download.kiwix.org/) | `SRV-B` |
| openZIM releases | [https://download.openzim.org/release/](https://download.openzim.org/release/) | `SRV-M` |
| openZIM nightly | [https://download.openzim.org/nightly/](https://download.openzim.org/nightly/) | `SRV-M` |
| openZIM wp1 | [https://wp1.download.openzim.org/](https://wp1.download.openzim.org/) | `SRV-B` |
| ZIM files | [https://lb.download.kiwix.org/zim/](https://lb.download.kiwix.org/zim/) | `SRV-S` (load-balancer, no files) |
| ZIM files | [https://mirror.download.kiwix.org/zim/](https://mirror.download.kiwix.org/zim/) | `SRV-R` (our mirror) |

Except for the ZIM Catalog (see below), all those download services are simple nginx HTTP servers running on said server.

> [!IMPORTANT]
>
> Use BitTorrent to download ZIM files!
>
> It's the best solution for everybody: ensures data integrity, fastest and doesn't impose bandwith and resources stress our servers and mirrors. ⬇️

# Releases

There are **permalinks for all releases**, in the form of `/release/{folder}/{versionless-filename}` redirecting to the last version of the matching file.

```sh
❯ curl -s -I https://master.download.kiwix.org/release/kiwix-desktop-macos/kiwix-macos.dmg |grep location
location: https://master.download.kiwix.org/release/kiwix-macos/kiwix-macos_3.15.1.dmg
```

> [!WARNING]
> From time to time, one *release* might change its output filename.
> In this case, the *old* permalink needs to be manually tweaked to point to the new file pattern.
> Let us know if you find that we've forgotten one such file.

For instance, up to Kiwix Android 3.13.0, the APK filename was `kiwix-{version}.apk`. It currently is `org.kiwix.kiwixmobile.standalone-{version}.apk`

```sh
# prior to manual fix
❯ curl -s -I https://master.download.kiwix.org/release/kiwix-android/kiwix.apk |grep location
location: https://master.download.kiwix.org/release/kiwix-android/kiwix-3.13.0.apk

# after the manual fix
❯ curl -s -I https://master.download.kiwix.org/release/kiwix-android/kiwix.apk |grep location
location: https://master.download.kiwix.org/release/kiwix-android/org.kiwix.kiwixmobile.standalone-v3.14.1.apk
```

Both Kiwix and openZIM releases includes **statically generated md5 files** (at `{filename}.md5`) from time of upload.

```sh
❯ curl -s $(curl -I -Ls -o /dev/null -w %{url_effective} https://master.download.kiwix.org/release/kiwix-desktop-macos/kiwix-macos.dmg).md5
d8b5a7b9116088ece27a0e66d51ac704  kiwix-macos_3.15.1.dmg
```

All releases are also available **via FTP and rsync**.

- `ftp://master.download.kiwix.org/`
- `rsync://master.download.kiwix.org/download.kiwix.org/`

# Nightly builds

Both Kiwix and openZIM softwares offers nightly builds.

Nightly builds are per-day folders containing a flat list of all built-that-day files. There are folders for **the last 30 days**.

There are **permalinks for all nightly files** for both projects in the form of `/nightly/{versionless-filename}` redirecting to the last nightly of the matching file.

```sh
❯ curl -s -I https://download.openzim.org/nightly/libzim_linux-armv6.tar.gz |grep location
location: https://download.openzim.org/nightly/2026-06-24/libzim_linux-armv6-2026-06-24.tar.gz
```

All nightlies are also available **via FTP and rsync** (see Catalog below).

# WP1

[WP1](https://wp1.openzim.org/#/) support files ([TSV](https://en.wikipedia.org/wiki/Tab-separated_values) files of collections and top articles from Wikipedia) are available in per-language (source Wiki code), per-month folders named as `{lang}wiki_{version}`.

The version is the month the files were created. We keep **only the last 2 versions**.

There are **permalinks to the last version** in the form of `/{lang}wiki/*` redirecting to the last version of the matching folder.

```sh
❯ curl -s -I https://wp1.download.openzim.org/enwiki/customs/computer.tsv |grep location
location: https://wp1.download.openzim.org/enwiki_2026-06/customs/computer.tsv
```

# ZIM Catalog

The [Kiwix Catalog](https://get.kiwix.org/solutions/catalog/) is the collection of ZIM files that are publicly available and integrated into Kiwix readers.

> [!NOTE]
> There's now a [Community Library](https://browse.community.library.kiwix.org) with a different status for now. [Learn more](https://wiki.openzim.org/wiki/Contribute_a_ZIM_file)

## Browsing

Our recommended way for end-users to browse the catalog is either in-app or via the [Browse Library web service](https://browse.library.kiwix.org).

If you prefer to **explore the file tree**, you can do so via:

- HTTP at [https://lb.download.kiwix.org/zim/](https://lb.download.kiwix.org/zim/), using nginx's autoindex.
- FTP at [ftp://mirror.download.kiwix.org/zim/](ftp://mmirror.download.kiwix.org/zim/).
- Rsync at [`rsync://mirror.download.kiwix.org/download.kiwix.org/zim/`](rsync://mirror.download.kiwix.org/download.kiwix.org/zim/).

> [!NOTE]
>
> Rsync server limits the number of concurrent anonymous connections (1 at the moment) so you might have to wait for a slot to free up.

## Integrating

If you want to **integrate the Catalog**, then you should be looking at the [OPDS API](https://opds.library.kiwix.org/catalog/v2). That's what Kiwix readers (including `kiwix-serve`) uses.

Please read the [OPDS API Documentation](https://kiwix-tools.readthedocs.io/en/latest/kiwix-serve.html#catalog-v2-opds-api).

The fastest way to hack on the Catalog is to retrieve it completely:

```sh
❯ curl --compressed 'https://opds.library.kiwix.org/catalog/v2/entries?count=-1' -o catalog.xml
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  451k  100  451k    0     0   473k      0 --:--:-- --:--:-- --:--:--  473k
```

> [!CAUTION]
>
> The OPDS API is a **critical piece** in Kiwix's infrastructure in that it is called by every Kiwix reader user at launch and relied upon by the apps to download files.
>
> Be mindful in how and how-frequently you query it. Make sure you always request compression (it's cached) and use the various features of the API to request only what you need.
>
> If your usage seems unusual or excessive, contact us.

## Load-balancer and mirrors

[`lb.download.kiwix.org/zim/`](https://lb.download.kiwix.org/zim/) is a *load-balancer*. The server itself does not have access to the ZIM files but redirects each request to *the most appropriate* mirror.

The are **currently 14 active mirrors** but when requesting a file all of them **may not be candidates to serve you**. The [code](https://github.com/kiwix/minibrain/blob/main/server/mod_mirrorbrain/mod_mirrorbrain.c) considers which mirror has the file you request of course, if it is currently online and then checks if your IP+Location are within their serving list. Some mirrors are dedicated to specific countries, some to continents, etc. In general, if there's a mirror in your country, it will serve your requests.

The *current* list of mirrors is available at [`mirrors.json`](https://lb.download.kiwix.org/mirrors.json).

Mirrors that *could* serve you are then sorted by their **score** (and randomness). The score is based on how fast it usually is (median) to download from this mirror from all the countries it is serving. [mirrors-qa](https://mirrors-qa.kiwix.org/) provides this data.

> [!NOTE]
>
> We're always looking for additional mirrors, especially in Asia. [Learn more](https://github.com/kiwix/operations/wiki/Mirroring) about joining-up.

Each file served by the load-balancer is accompanied by metadata. 

| Endpoint | Value |
| --- | --- |
| [`.mirrorlist`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.mirrorlist) | Web page showing all metadata and the list of mirrors that *could* serve you |
| [`.meta4`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.meta4) | [Metalink](https://en.wikipedia.org/wiki/Metalink) v4 file that contains metadata, pieces digests and mirror links |
| [`.metalink`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.metalink) | [Metalink](https://en.wikipedia.org/wiki/Metalink) v3 file that contains metadata, pieces digests and mirror links |
| [`.md5`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.md5) | [MD5](https://en.wikipedia.org/wiki/MD5) checksum digest (hex) |
| [`.sha1`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.sha1) | [SHA-1](https://en.wikipedia.org/wiki/SHA-1) checksum digest (hex) |
| [`.sha256`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.sha256) | [SHA-256](https://en.wikipedia.org/wiki/SHA-256) checksum digest (hex) |
| [`.btih`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.btih) | [BitTorrent](https://en.wikipedia.org/wiki/BitTorrent) info hash (hex) |
| [`.torrent`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.torrent) | [BitTorrent](https://en.wikipedia.org/wiki/BitTorrent) file, including metadata and pieces digests |
| [`.magnet`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.magnet) | [BitTorrent](https://en.wikipedia.org/wiki/BitTorrent) [magnet](https://en.wikipedia.org/wiki/Magnet_URI_scheme) link including BTIH, load-balancer URL as webseed and all available mirrors as webseed |
| [`.lb`](https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim.lb) | JSON endpoint listing file metadata and list of mirrors offering it (might require a `confirmed=yes` cookie) |

### BitTorrent

[BitTorrent](https://en.wikipedia.org/wiki/BitTorrent) is the preferred download method for it ensures downloaded file integrity, is generally faster and spreads the bandwidth requirement amongst all BitTorrent peers instead of consuming the mirrors' precious bandwidth and resources.

We are in the process (June 2026) of integrating BitTorrent directly into Kiwix readers to become torrent-first.

#### Tracker

Our torrents are all announced on `udp://tracker.openzim.org:6969/announce`. This [tracker](https://en.wikipedia.org/wiki/BitTorrent_tracker) uses a [whitelist](https://lb.download.kiwix.org/well-known/btihs.txt) (might require a `confirmed=yes` cookie) which only accepts torrents from the Kiwix Catalog (it considers all infohashes of files known to the load-balancer).

Torrents also registers to the following DHT Nodes:

- `dht.libtorrent.org:25401`
- `dht.transmissionbt.com:6881`
- `router.bittorrent.com:6881`
- `router.utorrent.com:6881`
- `dht.aelitis.com:6881`

#### Seeder

We also have a BitTorrent seeder that keeps an **always up-to-date copy of the Catalog** with decent bandwidth. This ensures you'll always be able to start your torrent download 💯.

You can become a seeder too by using [Kiwix Seeder](https://github.com/kiwix/seeder) which lets you configure what to mirror with precision.

## Permalinks

The load-balancer also provides **permalinks for ZIM files** in the form of `/zim/{versionless-filename}` redirecting to the last version of the matching ZIM.

```sh
❯ curl -s -I https://lb.download.kiwix.org/zim/mali-pour-les-nuls_fr_all.zim |grep location
location: https://lb.download.kiwix.org/zim/videos/mali-pour-les-nuls_fr_all_2025-09.zim
```

---

All of this is Open and Public and we encourage anyone to use and hack on this.

That said, it's documentation, not a contract so if you rely on any of this, let us know so we can discuss before breaking things 😅