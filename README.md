# course-homework4

## task 1

```
ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:b2:13:68 brd ff:ff:ff:ff:ff:ff
    inet 192.168.100.94/24 brd 192.168.100.255 scope global dynamic noprefixroute eth0
       valid_lft 258975sec preferred_lft 258975sec
    inet6 fe80::f93:717:8f92:abb4/64 scope link noprefixroute
       valid_lft forever preferred_lft forever


```

---

```
traceroute 8.8.8.8
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  192.168.100.1 (192.168.100.1)  0.620 ms  0.689 ms  0.786 ms
 2  100.123.0.1 (100.123.0.1)  11.521 ms  11.457 ms  11.207 ms
 3  93.84.80.49 (93.84.80.49)  3.555 ms  3.394 ms  3.318 ms
 4  66.190.124.178.core.beltelecom.by (178.124.190.66)  3.664 ms 94.190.124.178.core.beltelecom.by (178.124.190.94)  3.954 ms  3.716 ms
 5  124.190.124.178.core.beltelecom.by (178.124.190.124)  4.329 ms 122.190.124.178.core.beltelecom.by (178.124.190.122)  4.226 ms 126.190.124.178.core.beltelecom.by (178.124.190.126)  3.960 ms
 6  207.190.124.178.core.beltelecom.by (178.124.190.207)  10.253 ms 209.190.124.178.core.beltelecom.by (178.124.190.209)  5.853 ms 207.190.124.178.core.beltelecom.by (178.124.190.207)  6.230 ms
 7  * 142.251.203.244 (142.251.203.244)  24.290 ms *
 8  192.178.97.15 (192.178.97.15)  10.555 ms 108.170.234.167 (108.170.234.167)  10.507 ms 192.178.97.13 (192.178.97.13)  11.716 ms
 9  dns.google (8.8.8.8)  31.481 ms  28.218 ms 142.250.224.89 (142.250.224.89)  11.849 ms

```

---

```
$ ping -c 3 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=29.9 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=116 time=29.8 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=116 time=29.5 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2118ms
rtt min/avg/max/mdev = 29.467/29.730/29.921/0.192 ms

```

```
 ss -tulnp
Netid   State    Recv-Q   Send-Q                      Local Address:Port     Peer Address:Port   Process
udp     UNCONN   960      0          [fe80::f93:717:8f92:abb4]%eth0:546              [::]:*
udp     UNCONN   0        0                                       *:1716                *:*       users:(("kdeconnectd",pid=1699,fd=19))
tcp     LISTEN   0        128                               0.0.0.0:22            0.0.0.0:*
tcp     LISTEN   0        50                                      *:1716                *:*       users:(("kdeconnectd",pid=1699,fd=20))
tcp     LISTEN   0        128                                  [::]:22               [::]:*

```

---

```
netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         192.168.100.1   0.0.0.0         UG        0 0          0 eth0
192.168.100.0   0.0.0.0         255.255.255.0   U         0 0          0 eth0

```

---

```
 dig google.com

; <<>> DiG 9.20.20-1-Debian <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 63187
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             195     IN      A       142.250.181.238

;; Query time: 3 msec
;; SERVER: 192.168.100.1#53(192.168.100.1) (UDP)
;; WHEN: Fri Apr 10 05:47:37 CDT 2026
;; MSG SIZE  rcvd: 55
```

---

## task 2

Kali <– NAT1 – debian1 <– NAT2 – debian2

- **debian1** выступает в роли промежуточного маршрутизатора
- **debian2** является клиентом во внутренней сети
- Настроена трансляция адресов (NAT) для обеспечения доступа в интернет

---

IP forwarding (debian1)

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

---

```
cat /proc/sys/net/ipv4/ip_forward
1
```

### debian1 (между Kali и debian2)

```
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
iptables -A FORWARD -i eth0 -o eth1 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

---

```
Kali (внешний NAT)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

### debian1

```
Файл /etc/resolv.conf:
nameserver 8.8.8.8
```

### debian2

```
Файл /etc/resolv.conf:
nameserver 1.1.1.1
```

## task 3
