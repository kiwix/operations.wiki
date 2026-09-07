## Basic Machine / VM setup

- Setup a Debian host on a single partition
- comment-out swap entries in /etc/fstab if machine is a k8s worker
- `mount -a`
- `timedatectl set-timezone UTC`
- `apt update && apt upgrade -y`
- `apt install -y vim screen rsync htop ncdu fail2ban tree`
- Edit /etc/motd with [hostname ASCII](https://textkool.com/en/ascii-art-generator?hl=controlled%20smushing&vl=full&font=Doom&text=bastion)
- Enhance shell

```sh
cat <<EOF | tee -a /etc/profile.d/aliases.sh
export LS_OPTIONS='--color=auto'
eval "\$(dircolors)"
alias ls='ls $LS_OPTIONS'
alias ll='ls $LS_OPTIONS -l'
alias l='ls $LS_OPTIONS -lA'

#Some more alias to avoid making mistakes:
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
EOF
```
- Add node's IP and DNS name to bastion's /etc/hosts (otherwise ProxyJump might fail when using DNS name to reach target)
- Setup IP blocklist (from our bastion and WMF's)

```sh
cat <<EOF | tee -a /etc/hosts.allow
sshd: localhost
sshd: bastion.kiwix.org
sshd: 151.115.144.205
sshd: [2001:bc8:1210:db71:dc00:ff:fe99:433e]
sshd: 185.15.56.0/24
sshd: 2a02:ec80:a000::/56
EOF
echo "sshd: ALL" | tee -a /etc/hosts.deny
```

- if RAID layout is not to your liking, consider [Setting up a custom RAID](Setup-custom-RAID-on-Scaleway)

## External block storage

If using external block storage, configure it appropriatly

```sh
lsblk -f
fdisk /dev/xxx # create a single primary Linux partition
mkfs.ext4 -L data /dev/sdb1
mkdir -p /data
echo "UUID=xxxxxxxxx /data ext4 defaults 0 0" | tee -a /etc/fstab
mount -a
ls -l /data
```

## Monitoring

- if not monitored as k8s node, [add basic monitoring](Monitor-any-server-basic-data-(disk,-cpu,-...))
- in all cases, add machine disks to [disk monitoring dashboard](https://kiwixorg.grafana.net/d/8ee7e349-af68-4aac-8eba-23c561cedbc0/disk-bytes-usage): [instructions](https://github.com/kiwix/operations/blob/main/grafana/snippets/disk-bytes-dashboard.md)

## System Logs

- decide if systemd-journald default log strategy should be amended 

By default on Debian (and many other distros), all systemd logs go to journald. And journald log volumes are capped by default.

```
from https://www.man7.org/linux/man-pages/man5/journald.conf.5.html

SystemMaxUse= and RuntimeMaxUse= control how much disk space
the journal may use up at most.  SystemKeepFree= and
RuntimeKeepFree= control how much disk space systemd-journald
shall leave free for other uses.  systemd-journald will
respect both limits and use the smaller of the two values.

The first pair defaults to 10% and the second to 15% of the
size of the respective file system, but each of the calculated
default values is capped to 4G.
``` 

## Docker outside k8s

If not a k8s node but using docker.

Make sure to store its data in `/data` and rotate logs. Sample `/etc/docker/daemon.json`:

```json
{
  "data-root": "/data/docker-root",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "1g",
    "max-file": "4"
  }
}
```

Change containerd data folder in /etc/containerd/config.toml, by adding following line (consider moving content of /var/lib/containerd if you used on older Docker version < 29)

```
root = "/data/containerd-root" # set folder of your choice, must be fully empty / available for containerd
```

## Configure k8s 

if configuring a k8s node

- install `iptables` package since this is a requirement for our `kilo` CNI: 

```
apt install -y iptables

```

- add custom module loading definition to ensure `nf_conntrack` module is automatically loaded in the kernel (this is a dependency of `kube-proxy` ; as a precaution, I recommend to add 

```
tee /etc/modules-load.d/kubeproxy.conf <<EOF
nf_conntrack
nf_tables
EOF
```

- execute Scaleway installation tool

(below is a copy of [Scaleway procedure](https://www.scaleway.com/en/docs/containers/kubernetes/how-to/edit-kosmos-cluster/)

Note that this changes a lot and servers haven't all been setup with the same procedure.

1. Retrieve the k8s-agent program (suffix can be either amd64 or arm64 depending on the node architecture).

```sh
wget -O /usr/local/bin/k8s-agent https://github.com/scaleway/k8s-agent/releases/latest/download/k8s-agent_linux_amd64 && chmod +x /usr/local/bin/k8s-agent

```

2. Export the required environment variables. Replace the values where needed.
```sh
export POOL_ID=4a574aa5-737e-4993-961a-1a8d629ee4ea POOL_REGION=fr-par SCW_SECRET_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

3. Execute the program to attach the node to the Multi-cloud pool.
```sh
sudo -E /usr/local/bin/k8s-agent -kosmos
```

- Await addition of node on Scaleway (status=`ready` != status=`creating`)

```sh
http https://api.scaleway.com/k8s/v1/regions/fr-par/clusters/$KIWIX_PROD_CLUSTER/nodes "X-Auth-Token: $SCW_SECRET_KEY"
```

- check node status on cluster

```sh
kubectl get nodes -o wide
```

- set role labels on node

```sh
kubectl label node NODENAME node-role.kubernetes.io/MYROLE=true
kubectl label node NODENAME k8s.kiwix.org/role=MYROLE
```

- set core services labels on node (⚠️ only if appropriate)

```sh
kubectl label node NODENAME k8s.kiwix.org/core-services=xxx # `primary` or `secondary`
```

- enable kubelet service

```
systemctl enable kubelet.service
```

## [obsolete] Special setup for dedicated machines on Hetzner

(configuration below is the one from storage2 node, to be adapted)

If not already, boot the server in Rescue mode.

Install OS with `installimage` from Hetzner:
- enable only SSD disks
- create only /boot + first LVM partition and logical volume for /
- everything else does not need to be handled by `installimage` and will be done manually afterwards

Important items of the configuration
```
DRIVE1 /dev/nvme0n1
DRIVE2 /dev/nvme1n1
# DRIVE3 /dev/sda
# DRIVE4 /dev/sdb
# DRIVE5 /dev/sdc
# DRIVE6 /dev/sdd

SWRAID 1
SWRAIDLEVEL 1

HOSTNAME storage2

PART /boot ext3      1G
PART lvm   ssds_r1   250G

LV ssds_r1 root /    ext4  150G
```

This will create two raid1 partitions on nvme disks, one (1G, ext3) for `/boot`, one (250G) for lvm `ssds_r1` VG. And inside `ssds_r1` VG it will create a 150G LV `root`, formatted as ext4 and mounted for `/`. Rest of nvme disks is left unused by `installimage` just like HDDs.

Create /dev/nvme0n1p3 and /dev/nvme1n1p3 with fdisk:
- fdisk /dev/nvme0n1
- n (new partition)
- p (primary)
- 3 (third primary partition)
- t (change type)
- 3 (third primary partition)
- fd (Linux RAID autodetected)
- w (write changes)

Create /dev/md2 and /dev/md3 RAID
```
mdadm --create /dev/md2 --level=0 --raid-devices=2 /dev/nvme0n1p3 /dev/nvme1n1p3
mdadm --create /dev/md3 --level=6 --raid-devices=4 /dev/sda /dev/sdb /dev/sdc /dev/sdd
```

Target:
![356133544-019b33aa-798a-40d8-bce3-10f72b73402d excalidraw](https://github.com/user-attachments/assets/be1fd286-245a-47c4-b118-bc3b22038854)

Configure LVM:
```
vgcreate hdds /dev/md3
lvcreate -L 30T -n data hdds
```

Create /data FS:
```
mkfs.ext4 /dev/hdds/data
```

Modify fstab and reload
- create mount point `mkdir /data`
- add `/dev/hdds/data  /data  ext4  defaults 0 0` to /etc/fstab
- `systemctl daemon-reload` / `mount -a`

Final fstab content is something like this:
```
proc /proc proc defaults 0 0
UUID=f2d49190-2037-4734-b094-aa7160f8bab3 /boot ext3 defaults 0 0
/dev/ssds_r1/root  /  ext4  defaults 0 0
/dev/hdds/data  /data  ext4  defaults 0 0
```

Configure LVM for SSD cache:
```
pvcreate /dev/md2
vgextend hdds /dev/md2
lvcreate -L 1.5G -n cache-meta hdds /dev/md2
lvcreate -l 359035 -n cache hdds /dev/md2
lvconvert --type cache-pool --poolmetadata hdds/cache-meta hdds/cache
lvconvert --type cache --cachepool hdds/cache --cachemode writethrough hdds/data
```

Why 359035 extents in third command? Because we need to keep additionally 384 extents for internal LVM metadata (384 found by running `lvcreate -l 100%FREE` to create the cache LV, and the lvconvert fails with an error speaking about these 384 missing extents), and `ssds_r0` has 359419 free extents after creation of cache-meta (visible with `vgdisplay ssds_r0`).

You can then check status with `lvs --all --options +devices hdds`

```
  LV                  VG   Attr       LSize  Pool          Origin       Data%  Meta%  Move Log Cpy%Sync Convert Devices
  [cache_cpool]       hdds Cwi---C--- <1.37t                            0.09   0.38            0.00             cache_cpool_cdata(0)
  [cache_cpool_cdata] hdds Cwi-ao---- <1.37t                                                                    /dev/md2(384)
  [cache_cpool_cmeta] hdds ewi-ao----  1.50g                                                                    /dev/md2(0)
  data                hdds Cwi-aoC--- 30.00t [cache_cpool] [data_corig] 0.09   0.38            0.00             data_corig(0)
  [data_corig]        hdds owi-aoC--- 30.00t                                                                    /dev/md3(0)
  [lvol0_pmspare]     hdds ewi-------  1.50g                                                                    /dev/md3(7864320)
```

Should you need / want to remove the cache, this is pretty straightforward when needed (and then you can lvremove / vgreduce / pvremove if needed):
```
lvconvert --splitcache hdds/data
```

