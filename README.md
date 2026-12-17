# КТ №6 — Финальный проект (Введение в DevSecOps)

Контрольная точка по теме «Финальный проект».

## Задание

В VirtualBox создайте три ВМ с Linux: `router`, `client-dhcp`, `client-static`.  
У роутера два адаптера в режиме **Internal Network** (`net-dhcp` и `net-static`), у клиентов — по одному в соответствующей сети.

- **router**: `10.0.10.1/24` (net-dhcp) и `10.0.20.1/24` (net-static), включён `ip_forward`, настроен `isc-dhcp-server` (выдача `10.0.10.100–150`, шлюз `10.0.10.1`, сеть `net-dhcp`).
- **client-static**: `10.0.20.10/24`, шлюз `10.0.20.1`.
- **client-dhcp**: адрес по DHCP.
- Проверка: клиенты пингуют друг друга через роутер.

## Топология

| ВМ | Адаптер | Internal Network | IP | Шлюз |
|---|---|---|---|---|
| router | enp0s3 | `net-dhcp` | `10.0.10.1/24` | — |
| router | enp0s8 | `net-static` | `10.0.20.1/24` | — |
| client-dhcp | enp0s3 | `net-dhcp` | DHCP (`10.0.10.100–150`) | `10.0.10.1` |
| client-static | enp0s3 | `net-static` | `10.0.20.10/24` | `10.0.20.1` |

## Структура репозитория

```text
.
├── README.md
├── assignment.md
├── commands.md
├── configs/
│   ├── router/
│   │   ├── 01-netcfg.yaml          # netplan: адреса на router
│   │   ├── dhcpd.conf              # конфиг isc-dhcp-server
│   │   ├── isc-dhcp-server         # /etc/default/isc-dhcp-server
│   │   └── 99-ipforward.conf       # включение ip_forward
│   ├── client-dhcp/
│   │   └── 01-netcfg.yaml
│   └── client-static/
│       └── 01-netcfg.yaml
└── screenshots/                    # сюда добавить скриншоты для отчёта
```

## Порядок выполнения

1. Создать 3 ВМ в VirtualBox (Ubuntu Server/Debian): `router`, `client-dhcp`, `client-static`.
2. Настроить адаптеры:
   - router: Adapter 1 = Internal Network `net-dhcp`, Adapter 2 = Internal Network `net-static`.
   - client-dhcp: Adapter 1 = Internal Network `net-dhcp`.
   - client-static: Adapter 1 = Internal Network `net-static`.
   - **Сделать скриншоты настроек сети каждой ВМ.**
3. На `router` применить конфиги из `configs/router/`:
   - скопировать `01-netcfg.yaml` в `/etc/netplan/01-netcfg.yaml`, выполнить `sudo netplan apply`;
   - скопировать `99-ipforward.conf` в `/etc/sysctl.d/99-ipforward.conf`, выполнить `sudo sysctl --system`;
   - установить DHCP: `sudo apt update && sudo apt install -y isc-dhcp-server`;
   - скопировать `isc-dhcp-server` в `/etc/default/isc-dhcp-server`;
   - скопировать `dhcpd.conf` в `/etc/dhcp/dhcpd.conf`;
   - запустить: `sudo systemctl enable --now isc-dhcp-server`.
4. На `client-static` применить `configs/client-static/01-netcfg.yaml` и `sudo netplan apply`.
5. На `client-dhcp` применить `configs/client-dhcp/01-netcfg.yaml` и `sudo netplan apply` (или `sudo dhclient -v enp0s3`).
6. Проверить пинги между клиентами через роутер.
7. Собрать выводы команд из `commands.md` и сделать скриншоты.

## Отчёт (что нужно сдать)

- Скриншоты сетевых настроек виртуальных машин (VirtualBox → Settings → Network).
- Скриншоты выводов команд из `commands.md`.

Скриншоты положить в папку `screenshots/` и/или приложить в ЛХП.

## Примечания

- Имена интерфейсов (`enp0s3`, `enp0s8`) могут отличаться — проверить через `ip a` и подставить свои.
- Если `isc-dhcp-server` не стартует, проверить `journalctl -xeu isc-dhcp-server --no-pager` и корректность имени интерфейса в `/etc/default/isc-dhcp-server`.
- Если пинг между клиентами не проходит, проверить `sysctl net.ipv4.ip_forward` и правила firewall (`sudo iptables -L FORWARD`).
