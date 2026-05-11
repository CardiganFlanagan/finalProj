# Правила работы в команде

## Ветки

```
main ← стабильная (защищённая)
 └── dev ← общая разработка
      ├── feature/primary-dns     ← Человек 1 (roles/primary-dns/)
      ├── feature/secondary-dns   ← Человек 2 (roles/secondary-dns/)
      ├── feature/caching-dns     ← Человек 3 (roles/caching-dns/)
      └── feature/forwarding-dns  ← Человек 4 (roles/forwarding-dns/)
```

## Что делает каждый участник

| Участник | Что редактирует | Playbook |
|----------|----------------|----------|
| Человек 1 | `roles/primary-dns/*` | `playbooks/01-primary.yml` |
| Человек 2 | `roles/secondary-dns/*` | `playbooks/02-secondary.yml` |
| Человек 3 | `roles/caching-dns/*` | `playbooks/03-caching.yml` |
| Человек 4 | `roles/forwarding-dns/*` | `playbooks/04-forwarding.yml` |
| Все | `inventory/group_vars/all.yml`, `site.yml`, `tests/` |

## Рабочий процесс

```bash
git clone <repo>
git checkout feature/<ваш-тип>-dns

# Работаете над своей ролью
vim roles/<тип>-dns/tasks/main.yml

# Тестируете
ansible-playbook -i inventory/hosts.yml playbooks/0X-<тип>.yml

# Коммитите
git add . && git commit -m "feat(primary): added forward zone template"
git push

# Создаёте PR → dev → review → merge
```

## Видеозаписи

Каждый участник должен записать отдельное видео:

1. `Step X — <Тип> DNS Configuration` — запуск ansible-playbook, вывод
2. Показать: dig-запросы к серверу, подтверждение работы
3. Показать: файлы конфигурации на сервере
