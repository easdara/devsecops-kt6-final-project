# Команды для отчёта (КТ №6)

> Выполнить команды на соответствующих ВМ и сохранить скриншоты выводов.

## Router

```bash
ip a
ip r
sysctl net.ipv4.ip_forward
cat /etc/dhcp/dhcpd.conf
systemctl status isc-dhcp-server --no-pager
ss -lunp | grep :67
dhcp-lease-list --lease
cat /var/lib/dhcp/dhcpd.leases
sudo tcpdump -i enp0s3 -n port 67 or port 68 -c 10
sudo tcpdump -i enp0s8 -n icmp -c 6
```

## client-dhcp

```bash
ip a show enp0s3
ip r
cat /var/lib/dhcp/dhclient.leases
sudo dhclient -v enp0s3
ping -c 3 10.0.10.1
ping -c 3 10.0.20.10
```

## client-static

```bash
ip a show enp0s3
ip r
ping -c 3 10.0.20.1
ping -c 3 10.0.10.100
```

> Примечание: фактический IP client-dhcp может быть любым из диапазона `10.0.10.100–150` (проверьте `ip a` на client-dhcp и при необходимости подставьте его в ping на client-static).
