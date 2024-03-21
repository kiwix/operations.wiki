## Machine / VM setup

- Setup a Debian host on a single partition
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
- Add node's IP and DNS name to bastion's /etc/hosts (otherwise ProxyJump might fail when using DNS name to reach target)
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

## Configure k8s 

- execute Scaleway installation tool

(below is a copy of Scaleway procedure, program is also backed-up at https://dev.kiwix.org/node-agent_linux_amd64_2023_08_31)

Note that this is the new procedure (as of September 2023), only used on `system` node for now. Other nodes (`stats`, `services` and `storage`) have been provisioned with an older tool/procedure.

1. Retrieve the node-agent program (suffix can be either amd64 or arm64 depending on the node architecture).

```sh
wget https://scwcontainermulticloud.s3.fr-par.scw.cloud/node-agent_linux_amd64 && chmod +x node-agent_linux_amd64
```

2. Export the required environment variables. Replace the values where needed.
```sh
export POOL_ID=4a574aa5-737e-4993-961a-1a8d629ee4ea POOL_REGION=fr-par SCW_SECRET_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

3. Execute the program to attach the node to the Multi-cloud pool.
```sh
sudo -E ./node-agent_linux_amd64 -loglevel 0 -no-controller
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

- enable kubelet service

```
systemctl enable kubelet.service
```