DNS cache
--

- DNS cache is a tiny **data about frequently used domains** and websites. 
- The primary purpose of DNS cache is to speed up browsing, and when remote or ISP DNS servers are down, 
you can reach that website using Chrome DNS cache. 
- However, **when a website changes its DNS entry** or due to some other faulty network condition, 
you need to flush out the DNS cache to reach to correct IP address on the Internet.

![](https://raw.githubusercontent.com/lamatola-os/lamatola-devops/master/dns_cache_example.png)

```bash
jajjarcode $ nslookup amazon.com
Server:		2001:558:feed::1
Address:	2001:558:feed::1#53

Non-authoritative answer:
Name:	amazon.com
Address: 52.94.236.248
Name:	amazon.com
Address: 54.239.28.85
Name:	amazon.com
Address: 205.251.242.103
```

DNS Cache clear
---

```
## DNS 404 issues
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

## nslookup amazon.com IPs might change after flush unless the server hosts are always good, remain the same
```