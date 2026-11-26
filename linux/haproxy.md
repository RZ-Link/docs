---
outline: deep
---

# HAProxy

## 安装

```shell
dnf install haproxy
```

## 配置

配置文件/etc/haproxy/haproxy.cfg

```shell
frontend front1
    mode tcp
    bind :3306
    default_backend back1

backend back1
    mode tcp
    server s1 192.168.1.10:3306 check
```

检查配置文件的语法是否正确

```shell
haproxy -c -f /etc/haproxy/haproxy.cfg
```

## 启动

```shell
systemctl start haproxy
```

## Enable transparent proxying

1. On the load balancer, edit /etc/sysctl.conf and add

```text
net.ipv4.ip_forward = 1
net.ipv4.ip_nonlocal_bind = 1
```

2. Restart the systemd-sysctl service

```shell
systemctl restart systemd-sysctl
```

3. Create firewall and routing rules

```shell
iptables -t mangle -N DIVERT
iptables -t mangle -A PREROUTING -p tcp -m socket -j DIVERT
iptables -t mangle -A PREROUTING -p udp -m socket -j DIVERT
iptables -t mangle -A DIVERT -j MARK --set-mark 1
iptables -t mangle -A DIVERT -j ACCEPT
ip rule add fwmark 1 lookup 100
ip route add local 0.0.0.0/0 dev lo table 100
```

4. Run as the root user by removing the user and group directives from the global section

5. Add a source directive to the backend section

```shell
backend servers
  mode tcp
  source 0.0.0.0 usesrc clientip
  server web1 192.168.56.12:80
```

6. On the backend server, make the load balancer the default gateway

