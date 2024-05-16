```bash
ezbot@raspi:/etc/systemd/network$ journalctl -xe | grep networkd
May 10 21:50:35 raspi systemd-networkd[634]: wlan0: Lost carrier
May 10 21:50:35 raspi systemd-networkd[634]: wlan0: DHCP lease lost
May 10 21:50:35 raspi dbus-daemon[649]: [system] Activating via systemd: service name='org.freedesktop.hostname1' unit='dbus-org.freedesktop.hostname1.service' requested by ':1.0' (uid=100 pid=634 comm="/lib/systemd/systemd-networkd " label="unconfined")
May 10 21:50:35 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:50:35 raspi systemd-networkd[634]: wlan0: Gained carrier
May 10 21:50:35 raspi systemd-networkd[634]: wlan0: Link DOWN
May 10 21:50:35 raspi systemd-networkd[634]: wlan0: Lost carrier
May 10 21:50:35 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:50:36 raspi systemd-networkd[634]: wlan0: Re-configuring with /run/systemd/network/10-netplan-wlan0.network
May 10 21:50:36 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:50:36 raspi systemd-networkd[634]: wlan0: Link UP
May 10 21:50:36 raspi systemd-networkd[634]: wlan0: Re-configuring with /run/systemd/network/10-netplan-wlan0.network
May 10 21:50:36 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:50:42 raspi systemd-networkd[634]: wlan0: Gained carrier
May 10 21:50:42 raspi systemd-networkd[634]: wlan0: DHCPv4 address 192.168.120.83/24 via 192.168.120.136
May 10 21:50:43 raspi systemd-networkd[634]: wlan0: Gained IPv6LL
May 10 21:51:25 raspi systemd-networkd[634]: wlan0: Lost carrier
May 10 21:51:25 raspi systemd-networkd[634]: wlan0: DHCP lease lost
May 10 21:51:25 raspi dbus-daemon[649]: [system] Activating via systemd: service name='org.freedesktop.hostname1' unit='dbus-org.freedesktop.hostname1.service' requested by ':1.0' (uid=100 pid=634 comm="/lib/systemd/systemd-networkd " label="unconfined")
May 10 21:51:25 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:51:25 raspi systemd-networkd[634]: wlan0: Gained carrier
May 10 21:51:26 raspi systemd-networkd[634]: wlan0: Re-configuring with /run/systemd/network/10-netplan-wlan0.network
May 10 21:51:26 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:51:26 raspi systemd-networkd[634]: wlan0: Re-configuring with /run/systemd/network/10-netplan-wlan0.network
May 10 21:51:26 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:51:26 raspi systemd-networkd[634]: wlan0: Lost carrier
May 10 21:51:26 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 21:51:32 raspi systemd-networkd[634]: wlan0: Gained carrier
May 10 21:51:32 raspi systemd-networkd[634]: wlan0: DHCPv4 address 192.168.120.83/24 via 192.168.120.136
May 10 22:18:42 raspi systemd[1]: Stopping Dispatcher daemon for systemd-networkd...
░░ Subject: A stop job for unit networkd-dispatcher.service has begun execution
░░ A stop job for unit networkd-dispatcher.service has begun execution.
May 10 22:18:42 raspi systemd[1]: networkd-dispatcher.service: Deactivated successfully.
░░ The unit networkd-dispatcher.service has successfully entered the 'dead' state.
May 10 22:18:42 raspi systemd[1]: Stopped Dispatcher daemon for systemd-networkd.
░░ Subject: A stop job for unit networkd-dispatcher.service has finished
░░ A stop job for unit networkd-dispatcher.service has finished.
May 10 22:18:42 raspi systemd-networkd[634]: wlan0: DHCP lease lost
░░ Subject: A stop job for unit systemd-networkd.service has begun execution
░░ A stop job for unit systemd-networkd.service has begun execution.
May 10 22:18:42 raspi systemd-networkd[634]: wlan0: DHCPv6 lease lost
May 10 22:18:42 raspi systemd[1]: systemd-networkd.service: Deactivated successfully.
░░ The unit systemd-networkd.service has successfully entered the 'dead' state.
░░ Subject: A stop job for unit systemd-networkd.service has finished
░░ A stop job for unit systemd-networkd.service has finished.
May 10 22:18:45 raspi systemd[1]: systemd-networkd.socket: Deactivated successfully.
░░ The unit systemd-networkd.socket has successfully entered the 'dead' state.
░░ Subject: A stop job for unit systemd-networkd.socket has finished
░░ A stop job for unit systemd-networkd.socket has finished.
░░ Subject: A start job for unit systemd-networkd.service has begun execution
░░ A start job for unit systemd-networkd.service has begun execution.
May 10 22:18:48 raspi systemd-networkd[635]: wlan0: Link UP
May 10 22:18:48 raspi systemd-networkd[635]: lo: Link UP
May 10 22:18:48 raspi systemd-networkd[635]: lo: Gained carrier
May 10 22:18:48 raspi systemd-networkd[635]: Enumeration completed
May 10 22:18:48 raspi systemd-networkd[635]: wlan0: Link DOWN
░░ Subject: A start job for unit systemd-networkd.service has finished successfully
░░ A start job for unit systemd-networkd.service has finished successfully.
May 10 22:18:48 raspi systemd-networkd[635]: wlan0: Link UP
░░ Subject: A start job for unit systemd-networkd-wait-online.service has begun execution
░░ A start job for unit systemd-networkd-wait-online.service has begun execution.
May 10 22:18:51 raspi systemd-networkd[635]: wlan0: Connected WiFi access point: Vincent (12:11:41:95:1e:74)
May 10 22:18:51 raspi systemd-networkd[635]: wlan0: Gained carrier
May 10 22:18:51 raspi systemd-networkd[635]: wlan0: DHCPv4 address 192.168.120.83/24 via 192.168.120.136
May 10 22:18:53 raspi systemd-networkd[635]: wlan0: Gained IPv6LL
May 10 22:21:10 raspi systemd-networkd-wait-online[636]: Timeout occurred while waiting for network connectivity.
May 10 22:21:10 raspi systemd[1]: systemd-networkd-wait-online.service: Main process exited, code=exited, status=1/FAILURE
░░ An ExecStart= process belonging to unit systemd-networkd-wait-online.service has exited.
May 10 22:21:10 raspi systemd[1]: systemd-networkd-wait-online.service: Failed with result 'exit-code'.
░░ The unit systemd-networkd-wait-online.service has entered the 'failed' state with result 'exit-code'.
░░ Subject: A start job for unit systemd-networkd-wait-online.service has failed
░░ A start job for unit systemd-networkd-wait-online.service has finished with a failure.
May 10 22:21:11 raspi systemd[1]: Starting Dispatcher daemon for systemd-networkd...
░░ Subject: A start job for unit networkd-dispatcher.service has begun execution
░░ A start job for unit networkd-dispatcher.service has begun execution.
May 10 22:21:12 raspi dbus-daemon[649]: [system] Activating systemd to hand-off: service name='org.freedesktop.hostname1' unit='dbus-org.freedesktop.hostname1.service' requested by ':1.1' (uid=100 pid=635 comm="/lib/systemd/systemd-networkd " label="unconfined")
May 10 22:21:13 raspi systemd[1]: Started Dispatcher daemon for systemd-networkd.
░░ Subject: A start job for unit networkd-dispatcher.service has finished successfully
░░ A start job for unit networkd-dispatcher.service has finished successfully.
May 10 22:22:43 raspi systemd-networkd[635]: wlan0: Lost carrier
May 10 22:22:43 raspi systemd-networkd[635]: wlan0: DHCP lease lost
May 10 22:22:43 raspi dbus-daemon[649]: [system] Activating via systemd: service name='org.freedesktop.hostname1' unit='dbus-org.freedesktop.hostname1.service' requested by ':1.1' (uid=100 pid=635 comm="/lib/systemd/systemd-networkd " label="unconfined")
May 10 22:22:43 raspi systemd-networkd[635]: wlan0: DHCPv6 lease lost
May 10 22:22:49 raspi systemd-networkd[635]: wlan0: Connected WiFi access point: Vincent (16:ff:9e:12:1c:bc)
May 10 22:22:49 raspi systemd-networkd[635]: wlan0: Gained carrier
May 10 22:22:49 raspi systemd-networkd[635]: wlan0: DHCPv4 address 192.168.120.83/24 via 192.168.120.136
```


# disablying ipv6 

add 
```bash
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```
and 
```bash
sudo sysctl -p
```


# waht interface is required for online ?
## wlan0 
```bash
ezbot@raspi:~$ sudo networkctl status wlan0
[sudo] password for ezbot: 
● 3: wlan0                                                                     
                     Link File: /usr/lib/systemd/network/99-default.link
                  Network File: /run/systemd/network/10-netplan-wlan0.network
                          Type: wlan
                         State: routable (configured)
                  Online state: unknown
                          Path: platform-fe300000.mmcnr
                        Driver: brcmfmac
                    HW Address: e4:5f:01:93:ba:c2 (Raspberry Pi Trading Ltd)
                           MTU: 1500 (min: 68, max: 1500)
                         QDisc: fq_codel
  IPv6 Address Generation Mode: eui64
             WiFi access point: Vincent (16:ff:9e:12:1c:bc)
          Queue Length (Tx/Rx): 1/1
                       Address: 192.168.120.83 (DHCP4 via 192.168.120.136)
                                2a02:8440:610f:8780:e65f:1ff:fe93:bac2
                                fe80::e65f:1ff:fe93:bac2
                       Gateway: 192.168.120.136
                                fe80::14ff:9eff:fe12:1cbc
                           DNS: 192.168.120.136
                                2a02:8440:610f:8780::e3
             Activation Policy: up
           Required For Online: no
               DHCP4 Client ID: IAID:0xda1051b1/DUID
             DHCP6 Client DUID: DUID-EN/Vendor:0000ab11d991731127a9899d0000

May 10 22:58:05 raspi systemd-networkd[635]: wlan0: Link UP
May 10 22:58:05 raspi systemd-networkd[635]: wlan0: Link DOWN
May 10 22:58:05 raspi systemd-networkd[635]: wlan0: Link UP
May 10 22:58:07 raspi systemd-networkd[635]: wlan0: Connected WiFi access point: Vincent (16:ff:9e:12:1c:bc)
May 10 22:58:07 raspi systemd-networkd[635]: wlan0: Gained carrier
May 10 22:58:07 raspi systemd-networkd[635]: wlan0: DHCPv4 address 192.168.120.83/24 via 192.168.120.136
May 10 22:58:08 raspi systemd-networkd[635]: wlan0: Gained IPv6LL
ezbot@raspi:~$ ls /run/systemd/net
netif/   network/ 
ezbot@raspi:~$ ls /run/systemd/network/
10-netplan-wlan0.network
ezbot@raspi:~$ cat /run/systemd/network/10-netplan-wlan0.network 
[Match]
Name=wlan0

[Link]
RequiredForOnline=no

[Network]
DHCP=ipv4
LinkLocalAddressing=ipv6

[DHCP]
RouteMetric=600
UseMTU=true
```
## eth0 
```bash
ezbot@raspi:~$ networkctl list 
IDX LINK  TYPE     OPERATIONAL SETUP     
  1 lo    loopback carrier     unmanaged
  2 eth0  ether    off         unmanaged
  3 wlan0 wlan     routable    configured

3 links listed.
ezbot@raspi:~$ sudo networkctl status eth0
● 2: eth0                                                                   
                     Link File: /usr/lib/systemd/network/99-default.link
                  Network File: n/a
                          Type: ether
                         State: off (unmanaged)
                  Online state: unknown
                          Path: platform-fd580000.ethernet
                        Driver: bcmgenet
                    HW Address: e4:5f:01:93:ba:c1 (Raspberry Pi Trading Ltd)
                           MTU: 1500 (min: 68, max: 1500)
                         QDisc: noop
  IPv6 Address Generation Mode: eui64
          Queue Length (Tx/Rx): 5/5
             Activation Policy: up
           Required For Online: yes
```

### changing that to not required for online

```bash
ezbot@raspi:~$ sudo networkctl status eth0
```



# what worked

```bash
sudo systemctl mask systemd-networkd-wait-online.service
Created symlink /etc/systemd/system/systemd-networkd-wait-online.service → /dev/null.
```

