---
outline: deep
---

# tcpdump

抓取ens33网卡udp数据包

```shell
tcpdump -i ens33 -w test.pcap -v -n 'udp'
```

