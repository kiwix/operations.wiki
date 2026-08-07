In order to ensure mirrors are correctly reachable by IPv6 clients, we need to be able to reach those over IPv6 in our tests.
Given GitHub Actions workers are not connected via IPv6, we need a way to make IPv6 requests.

We have thus deployed a [SOCKS5 proxy server](https://github.com/heiher/hev-socks5-server) that can be connected to via IPv4 and transforms traffic into IPv6.

It is deployed on [`proxy6`](https://github.com/kiwix/operations/tree/main/proxy6) server (smallest possible instance at SCW).

## Usage

There are two services deployed, one that proxies only to IPv6 and one that proxies a dual stack.

| Protocols | Hostname | Port | Sample URL |
| --- | --- | --- | --- |
| IPv6 | `proxy6.kiwix.org` | `1080` (socks5 default) | `socks5h://USER:PASS@proxy6.kiwix.org` |
| IPv6+IPv4 | `proxy6.kiwix.org` | `1081` | `socks5h://USER:PASS@proxy6.kiwix.org:1081` |

In this example, we're using `socks5h` which means to also proxy DNS requests.

There is no default credentials. Create yours in `/etc/proxy/auth.txt` and restart both services.

### ENV variables

A fair number of programs are using the following, explicitly-named variables: `HTTP_PROXY`, `HTTPS_PROXY` and `ALL_PROXY`

### curl

If you set the ENV, `curl` uses automatically. Use `--no-proxy` to bypass it.

```sh
# without proxy, my IPv4
❯ curl https://api4.ipify.org
196.200.90.182

# using v6 proxy, IPv4 is not working
❯ curl --proxy socks5h://reg:[REDACTED]@proxy6.kiwix.org https://api4.ipify.org
curl: (97) Can't complete SOCKS5 connection to api4.ipify.org. (8)

# using v6 proxy, IPv6 is working
❯ curl --proxy socks5h://reg:[REDACTED]@proxy6.kiwix.org https://api6.ipify.org
2001:bc8:1d90:1f44:dc00:ff:fe2b:1339

# using v6 proxy, testing dual stack shows IPv6
❯ curl --proxy socks5h://reg:[REDACTED]@proxy6.kiwix.org https://api64.ipify.org
2001:bc8:1d90:1f44:dc00:ff:fe2b:1339

# using dual proxy, IPv4 is working
❯ curl --proxy socks5h://reg:[REDACTED]@proxy6.kiwix.org:1081 https://api4.ipify.org
151.115.81.28

# using dual proxy, IPv6 is working
❯ curl --proxy socks5h://reg:[REDACTED]@proxy6.kiwix.org:1081 https://api6.ipify.org
2001:bc8:1d90:1f44:dc00:ff:fe2b:1339

# using dual proxy, testing dual stack shows IPv6
❯ curl --proxy socks5h://reg:[REDACTED]@proxy6.kiwix.org:1081 https://api64.ipify.org
2001:bc8:1d90:1f44:dc00:ff:fe2b:1339
```

### Python requests

[`requests`](https://docs.python-requests.org/en/latest/user/advanced/#proxies) package accepts a `proxies` parameter to request methods.
It also automatically uses the same three ENV. Pass empty values to `proxies=` to disable.

Make sure to install socks dependency

```sh
❯ pip install requests[socks]
```


```py
import requests

print(requests.get("https://api6.ipify.org", proxies={"https": "socks5h://reg:[REDACTED]@proxy6.kiwix.org"}).text)
2001:bc8:1d90:1f44:dc00:ff:fe2b:1339
```