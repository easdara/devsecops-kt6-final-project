# Задание КТ №6 (Финальный проект)

В VirtualBox создайте три ВМ с Linux: router, client-dhcp, client-static. У роутера два адаптера в режиме Internal Network (net-dhcp и net-static), у клиентов — по одному в соответствующей сети. На роутере назначьте адреса 10.0.10.1/24 и 10.0.20.1/24, включите ip_forward, настройте isc-dhcp-server на выдачу адресов из диапазона 10.0.10.100–150 с шлюзом 10.0.10.1 в сети net-dhcp. Клиент client-static получает статический адрес 10.0.20.10/24 со шлюзом 10.0.20.1, клиент client-dhcp — адрес по DHCP. Убедитесь, что клиенты пингуют друг друга через роутер.

## Отчет

Скриншоты сетевых настроек виртуальных машин. Скриншоты выводов команд.

## Команды для отчёта

### На роутере:
```bash
ip a
ip r
sysctl net.ipv4.ip_forward
cat /etc/dhcp/dhcpd.conf
systemctl status isc-dhcp-server --no-pager
ss -lunp | grep :67
dhcp-lease-list --lease
cat /var/lib/dhcp/dhcpd.leases
tcpdump -i enp0s3 -n port 67 or port 68
tcpdump -i enp0s8 -n icmp -c 6
```

### На client-dhcp:
```bash
ip a show enp0s3
ip r
cat /var/lib/dhcp/dhclient.leases
dhclient -v enp0s3
ping -c 3 10.0.10.1
ping -c 3 10.0.20.10
```

### На client-static:
```bash
ip a show enp0s3
ip r
ping -c 3 10.0.20.1
ping -c 3 10.0.10.100
```
