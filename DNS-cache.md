DNS cache clear
--

```
## DNS 404 issues
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```