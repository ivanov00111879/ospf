# Тема: Статическая и динамическая маршрутизация, OSPF 

## Задание
1. Развернуть три виртуальные машины и соединить их отдельными L2-сегментами (`virtualbox__intnet`).
2. Поднять OSPF между маршрутизаторами на базе FRR (современная замена Quagga).
3. Продемонстрировать асимметричную маршрутизацию.
4. Сделать один из линков «дорогим» так, чтобы маршрутизация оставалась симметричной.
5. Формат сдачи: `Vagrantfile` + Ansible + документация.

## Схема сети
Образ ВМ: `ubuntu-26` (сетевые адаптеры 2, 3, 4 в гостевой ОС имеют имена `eth1`, `eth2`, `eth3`).

- `router1` (`router-id 1.1.1.1`):
  - `eth1`: `10.0.10.1/30` (`r1-r2`)
  - `eth2`: `10.0.12.1/30` (`r1-r3`)
  - `eth3`: `192.168.10.1/24` (`net1`)
  - management: `192.168.50.10/24`
- `router2` (`router-id 2.2.2.2`):
  - `eth1`: `10.0.10.2/30` (`r1-r2`)
  - `eth2`: `10.0.11.2/30` (`r2-r3`)
  - `eth3`: `192.168.20.1/24` (`net2`)
  - management: `192.168.50.11/24`
- `router3` (`router-id 3.3.3.3`):
  - `eth1`: `10.0.11.1/30` (`r2-r3`)
  - `eth2`: `10.0.12.2/30` (`r1-r3`)
  - `eth3`: `192.168.30.1/24` (`net3`)
  - management: `192.168.50.12/24`

Решение: 
Клонируем репозиторий: 
git clone https://github.com/ivanov00111879/ospf

В систему импортирован box ubuntu-26:
ubuntu@HOST:~/ospf$ vagrant box list
ubuntu-26   (virtualbox, 0, (amd64))

Запускаем стенд:
cd ospf/
vagrant up

## Особенности реализации
- Вместо устаревшего пакета Quagga используется FRRouting (`zebra=yes`, `ospfd=yes`).
- Включена маршрутизация транзитных пакетов (`net.ipv4.conf.all.forwarding=1`) и отключена строгая фильтрация обратного пути (`net.ipv4.conf.all.rp_filter=0`), чтобы ядро не отбрасывало пакеты при асимметричном маршруте.
- Конфигурация `/etc/frr/frr.conf` формируется из шаблона `ansible/templates/frr.conf.j2`.
- Переключение режимов выполняется переменной `symmetric_routing` (по умолчанию `false` в `ansible/defaults/main.yml`) и тегом `setup_ospf`:
  - `symmetric_routing: false` — `ip ospf cost 1000` задаётся только на `eth1` у `router1`. Запросы `192.168.10.1 -> 192.168.20.1` идут через `router3` (`eth2` на `router2`), ответы возвращаются напрямую через `r2-r1` (`eth1` на `router2`).
  - `symmetric_routing: true` — `ip ospf cost 1000` задаётся на `eth1` с обеих сторон линка `r1-r2` (`router1` и `router2`). Трафик в обе стороны идёт через `router3` (`eth2` на `router2`).

## Запуск и переключение режимов
```bash
# Поднять стенд и выполнить провижининг
vagrant up

# Асимметричный режим (по умолчанию)
ANSIBLE_CONFIG=ansible/ansible.cfg ansible-playbook -i ansible/hosts -l all ansible/provision.yml -t setup_ospf

# Симметричный режим при «дорогом» линке r1-r2
ANSIBLE_CONFIG=ansible/ansible.cfg ansible-playbook -i ansible/hosts -l all ansible/provision.yml -t setup_ospf -e '{"symmetric_routing": true}'
```

## Результаты проверки

### 1. Асимметричная маршрутизация (`symmetric_routing: false`)
Запросы приходят на `router2` через `eth2` (от `router3`), ответы уходят напрямую через `eth1`:
```text
listening on eth2, link-type EN10MB (Ethernet), snapshot length 262144 bytes
18:25:33.874695 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7984, seq 1, length 64
18:25:34.875757 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7984, seq 2, length 64
18:25:35.878393 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7984, seq 3, length 64
18:25:36.880685 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7984, seq 4, length 64

listening on eth1, link-type EN10MB (Ethernet), snapshot length 262144 bytes
18:28:37.763927 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7985, seq 1, length 64
18:28:38.765085 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7985, seq 2, length 64
18:28:39.766159 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7985, seq 3, length 64
18:28:40.768870 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7985, seq 4, length 64
```

### 2. Симметричная маршрутизация (`symmetric_routing: true`)
Маршрут на `router2` до `192.168.10.0/24` перестраивается на `via 10.0.11.1, eth2` (`[110/300]`). Запросы и ответы проходят через `eth2`, а `ttl` меняется с `64` на `63`:
```text
listening on eth2, link-type EN10MB (Ethernet), snapshot length 262144 bytes
18:36:33.731899 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7987, seq 1, length 64
18:36:33.731981 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7987, seq 1, length 64
18:36:34.733571 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7987, seq 2, length 64
18:36:34.733684 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7987, seq 2, length 64
18:36:35.736198 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7987, seq 3, length 64
18:36:35.736266 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7987, seq 3, length 64
18:36:36.741050 IP 192.168.10.1 > 192.168.20.1: ICMP echo request, id 7987, seq 4, length 64
18:36:36.741126 IP 192.168.20.1 > 192.168.10.1: ICMP echo reply, id 7987, seq 4, length 64
8 packets captured
8 packets received by filter
0 packets dropped by kernel
```
