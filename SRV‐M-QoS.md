`SRV-M`, our _master_ server and mirror only has 1Gbps bandwidth.

It serves the following services, in order of importance:

- Rsync source for all our official mirrors
  - whitelisted
  - anonymous syncing (1 slot for kiwix, 1 slot for openZIM)
- HTTP download mirror
  - single source for kiwix and openZIM binary releases and nightlies (not mirrored)
  - mirror (amongst others but gets it first) of ZIM files
- FTP download mirror
  - kiwix release/nightlies
  - openZIM release/nightlies
  - anonymous only (25 slots)

## QoS Strategy

<img width="800" alt="QoS SRV-M" src="https://github.com/user-attachments/assets/7a5e4fcd-5f65-4687-b9e4-239ebfa7e751" />

- no limit on those services if there's available bandwidth
- limit to 10mbps for any traffic outside those services (so it can be identified and classified if legitimate)
- in case it's saturated with downloads on all those services at the same time (theoretical) we'd get:
  - 660mbps (82MB/s) bandwidth for rsync
  - 240mbps (30MB/s) bandwidth for HTTP
  - 80mbps (10MB/s) bandwidth for FTP
  - 10mbps for the rest
  - always a working 5mbps for SSH and k8s internals
- all lanes have an SFQ discipline to ensure users within them are treated fairly.

## Setup

- [`setup-qos.sh`](https://github.com/kiwix/operations/blob/main/SRV-M/QoS/setup-qos.sh) run by [`master-qos.service`]((https://github.com/kiwix/operations/blob/main/SRV-M/QoS/master-qos.service)) systemd service on startup.
- relies on `iptables` for _marking_ traffic (we flag by port)
- `tc` then assigns is to our lanes
- we identify IP-based traffic using tc filter and not iptables so we can use prio.

At any time, you can reset to what's in the script with `systemctl restart master-qos.service`

### Disable

```sh
systemctl stop master-qos.service
```

or manually

```sh
# clear QoS root (everything goes away)
tc qdisc del dev eno1 root

# clear POSTROUTING chain in mangle table of the firewall
iptables -t mangle -F POSTROUTING
```

### Check that it's working

```sh
# list qdiscs
tc qdisc show dev eno1
# list classes
tc -graph class show dev eno1
# list filters
tc filter show dev eno1

# show stats per class.
tc -s -d class show dev eno1
```

### Temporarily limit one lane

```sh
# limit downloads all-together to 10mbit
tc class replace dev eno1 parent 1: classid 1:30 htb rate 10mbit ceil 10mbit prio 3
```

### Temporarily increase speed for an IP

By assigning it to a specific lane

```sh
# assigns any traffic from 196.200.90.182 to 1:10 lane
# notice the 1 and 2 numbers indicating to place those rules on top of the chain.
iptables -t mangle -I POSTROUTING 1 -o eno1 -p tcp -d 196.200.90.182 -j MARK --set-mark 10
iptables -t mangle -I POSTROUTING 2 -o eno1 -p tcp -d 196.200.90.182 -j RETURN
```

Remove rule once done

```sh
# check the rules numbers first
iptables -t mangle -L POSTROUTING --line-numbers -n
# remove the first two rules (assuming from previous example)
iptables -t mangle -D POSTROUTING 2
iptables -t mangle -D POSTROUTING 1
```

### Create a new lane

Prio0 was intentionnaly left so you can create ones for hot-fixes

```sh
tc class add dev eno1 parent 1:1 classid 1:90 htb rate 1gbit ceil 1gbit prio 0
```

You would want to combine this with other tweaks like limiting others or assigning one's traffic to this lane

> [!WARNING]
> When adding IP-related rules, it is important to use internet-routed IPs and not the other LAN-only ones from the kube or kilo.
> It does not work.
> If the machine are both on `PAR2` routing will remain in the DC.

## Example

In June 2026, `SRV-B` dies and we had to sync all ZIMs from `SRV-M` to it. In order to minimize the sync duration, we decided to limit outgoing traffic to the very minimum and only let `SRV-B` consume everything.

```
# traffic with SRV-B IP goes to :10
tc filter add dev eno1 protocol ip parent 1: prio 1 u32 match ip dst 51.159.104.204 flowid 1:10

# all other classes (:20, :30 and its children :31 and :32) all set to 10mbps
tc class replace dev eno1 parent 1: classid 1:20 htb rate 10mbit ceil 10mbit prio 2
tc class replace dev eno1 parent 1: classid 1:30 htb rate 10mbit ceil 10mbit prio 2
tc class replace dev eno1 parent 1:30 classid 1:31 htb rate 10mbit ceil 10mbit prio 3
tc class replace dev eno1 parent 1:30 classid 1:32 htb rate 10mbit ceil 10mbit prio 4
```

In retrospect, it would have been better to sync from another mirror first as to not disrupt regular traffic.

## References

- https://www.man7.org/linux/man-pages/man8/tc.8.html
- https://www.man7.org/linux/man-pages/man8/tc-fw.8.html
- https://tldp.org/HOWTO/Adv-Routing-HOWTO/lartc.qdisc.classful.html
- https://gist.github.com/mcastelino/c38e71eb0809d1427a6650d843c42ac2
- http://luxik.cdi.cz/~devik/qos/htb/manual/userg.htm