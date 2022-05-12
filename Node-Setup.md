- Setup a Debian 11 host on a single partition
- comment-out swap entries in /etc/fstab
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
- Add node's IP to bastion's /etc/hosts (otherwise ProxyJump will fail #1)
- Setup IP blocklist (from our bastion and WMF's)

```sh
cat <<EOF | tee -a /etc/hosts.allow
sshd: localhost
sshd: bastion.kiwix.org
sshd: 51.159.132.199
sshd: [2001:bc8:1200:570a::1]
sshd: 185.15.56.0/24
EOF
echo "sshd: ALL" | tee -a /etc/hosts.deny
```

- if external block storage

```sh
lsblk -f
fdisk /dev/xxx # create a single primary Linux partition
mkfs.ext4 -L data /dev/sdb1
mkdir -p /data
echo "UUID=xxxxxxxxx /data ext4 defaults 0 0" | tee -a /etc/fstab
mount -a
ls -l /data
```

- downloaded and fixed multicloud-init.sh for tags (not [scaleway version](https://scwcontainermulticloud.s3.fr-par.scw.cloud/multicloud-init.sh))

```sh
curl -LO https://raw.githubusercontent.com/kiwix/k8s/main/cluster-mgmt/multicloud-init-kiwix.sh
chmod +x multicloud-init-kiwix.sh
```

- setup kubelet `./multicloud-init-kiwix.sh -p $KIWIX_PROD_FOREIGN_POOL -r fr-par -t $SCW_SECRET_KEY -a k8s.kiwix.org/role=MYROLE` (role is `services`, `storage`, etc).
- Await addition of node on Scaleway (status=`ready` != status=`creating`)

```sh
http https://api.scaleway.com/k8s/v1/regions/fr-par/clusters/$KIWIX_PROD_CLUSTER/nodes "X-Auth-Token: $SCW_SECRET_KEY"
```

- check node status on cluster

```sh
kubectl get nodes -o wide
```

- set role label on node

```sh
kubectl label node NODENAME node-role.kubernetes.io/MYROLE=true
```