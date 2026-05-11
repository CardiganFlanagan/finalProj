# DNS Infrastructure — Ansible Automation

## Описание

Полная автоматизация настройки DNS-инфраструктуры на Linux (Bind9) с помощью Ansible.
Проект разделён на 4 участника, каждый отвечает за свою Ansible-роль.

## Архитектура

```
                         ИНТЕРНЕТ
                            │
                     ┌──────┴──────┐
                     │  GATEWAY    │
                     │ 192.168.1.1 │
                     └──────┬──────┘
                            │
   ─────────────────────────┼──────────────────── LAN 192.168.1.0/24
   │            │           │           │
┌──┴───┐   ┌───┴──┐   ┌────┴──┐   ┌────┴──┐
│PRIMARY│   │SECOND│   │CACHING│   │FORWARD│
│ns1    │◄──│ns2   │   │cache  │   │fwd    │
│.1.10  │   │.1.11 │   │.1.12  │   │.1.13  │
│Master │   │Slave │   │256MB  │   │→8.8.8 │
└───────┘   └──────┘   └───────┘   └───────┘
```

## Распределение задач

| # | Участник | Ansible Role | Ветка |
|---|----------|-------------|-------|
| 1 | Человек 1 | `roles/primary-dns` | `feature/primary-dns` |
| 2 | Человек 2 | `roles/secondary-dns` | `feature/secondary-dns` |
| 3 | Человек 3 | `roles/caching-dns` | `feature/caching-dns` |
| 4 | Человек 4 | `roles/forwarding-dns` | `feature/forwarding-dns` |

## Быстрый старт

```bash
# 1. Установить Ansible на контроль-ноду
sudo apt update && sudo apt install -y ansible

# 2. Настроить SSH-доступ ко всем серверам
ssh-copy-id root@192.168.1.10
ssh-copy-id root@192.168.1.11
ssh-copy-id root@192.168.1.12
ssh-copy-id root@192.168.1.13

# 3. Отредактировать inventory
nano inventory/hosts.yml

# 4a. Развернуть ВСЮ инфраструктуру:
ansible-playbook -i inventory/hosts.yml site.yml

# 4b. Развернуть только одну роль:
ansible-playbook -i inventory/hosts.yml site.yml --tags primary
ansible-playbook -i inventory/hosts.yml site.yml --tags secondary
ansible-playbook -i inventory/hosts.yml site.yml --tags caching
ansible-playbook -i inventory/hosts.yml site.yml --tags forwarding

# 5. Проверить:
ansible-playbook -i inventory/hosts.yml tests/test-all.yml
```

## Структура проекта

```
dns-ansible/
├── inventory/
│   ├── hosts.yml                # Серверы и их роли
│   └── group_vars/
│       └── all.yml              # Общие переменные (домен, хосты, IP)
├── site.yml                     # Главный playbook (запускает все роли)
├── roles/
│   ├── common/                  # Общее: установка bind9, firewall, логи
│   │   ├── tasks/main.yml
│   │   ├── handlers/main.yml
│   │   └── defaults/main.yml
│   ├── primary-dns/             # Человек 1: Master DNS
│   │   ├── tasks/main.yml
│   │   ├── templates/
│   │   │   ├── named.conf.options.j2
│   │   │   ├── named.conf.local.j2
│   │   │   ├── forward.zone.j2
│   │   │   └── reverse.zone.j2
│   │   ├── handlers/main.yml
│   │   └── defaults/main.yml
│   ├── secondary-dns/           # Человек 2: Slave DNS
│   ├── caching-dns/             # Человек 3: Caching DNS
│   ├── forwarding-dns/          # Человек 4: Forwarding DNS
│   └── nginx-dashboard/         # Мониторинг (бонус)
├── tests/
│   └── test-all.yml             # Ansible тесты
├── docs/                        # Документация для каждого участника
├── Vagrantfile                  # Локальное тестирование
└── README.md
```

## Требования к видеозаписям

Каждый участник записывает видео своей части:

| Видео | Название | Содержание |
|-------|----------|------------|
| 1 | `Step 1 — Installing Ansible and Preparing Inventory` | Установка Ansible, настройка hosts.yml |
| 2 | `Step 2 — Primary DNS Configuration` | Запуск роли, проверка зон |
| 3 | `Step 3 — Secondary DNS Configuration` | Zone transfer, синхронизация |
| 4 | `Step 4 — Caching DNS Configuration` | Кеширование, тесты скорости |
| 5 | `Step 5 — Forwarding DNS Configuration` | Upstream + conditional |
| 6 | `Step 6 — Full Infrastructure Test` | Все 4 сервера работают |
