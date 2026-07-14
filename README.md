# Роль: `postgresql_ha`

PostgreSQL 16 HA: primary + standby, streaming replication и управление через **repmgr** (+ демон `repmgrd` для автоfailover).

**Репозиторий:** https://github.com/RGVanya/ansible-role-postgresql-ha  
**Задача тренинга:** Task 4 (также используется в Task 7 / Task 10)

---

## Как работает

Роль разбита на отдельные entry-point файлы — плейбук вызывает их по порядку на разных группах хостов.

### 1. `tasks/main.yml` — общая установка (master + replica)

- Добавляет APT-репозиторий PGDG
- Ставит `postgresql-16`, client и `postgresql-16-repmgr`
- Создаёт каталоги WAL archive / repmgr
- Рендерит шаблоны:
  - `postgresql.conf.j2` — listen, wal_level, hot_standby, archive
  - `pg_hba.conf.j2` — доступ replication/repmgr с peer-хостов
  - `repmgr.conf.j2` — node_id, conninfo, failover
- Handler: **Restart PostgreSQL**

### 2. `tasks/setup_master.yml` — только primary

- Стартует PostgreSQL
- Создаёт пользователей `replicator` и `repmgr`, БД `repmgr`
- Регистрирует узел: `repmgr primary register --force`

### 3. `tasks/setup_replica.yml` — только standby

- Берёт internal IP мастера из `hostvars[groups['db-master'][0]]`
- Если нет `standby.signal`:
  - останавливает PG, чистит data dir
  - `repmgr standby clone --fast-checkpoint`
- Стартует PostgreSQL
- `repmgr standby register --force`

### 4. `tasks/repmgrd.yml` — автоfailover

- Включает `repmgrd` через `/etc/default/repmgrd`
- `systemctl enable --now repmgrd`

### Inventory (в главном проекте)

```yaml
# inventory/yc/hosts_task04.yml
db-master:  # дети группы db, node_id=1
db-replica: # дети группы lb, node_id=2
```

Группы `db` / `lb` приходят из Yandex Cloud labels (`ansible_group`).

### Структура

```
tasks/
  main.yml
  setup_master.yml
  setup_replica.yml
  repmgrd.yml
templates/
  postgresql.conf.j2
  pg_hba.conf.j2
  repmgr.conf.j2
handlers/
  main.yml
defaults/
  main.yml
```

### Теги

| Тег | Описание |
|-----|----------|
| `postgresql` | все задачи роли |
| `postgresql:install` | пакеты / repo |
| `postgresql:configure` | шаблоны конфигов |
| `postgresql:master` | setup_master |
| `postgresql:replica` | setup_replica |
| `postgresql:repmgr` | repmgr / repmgrd |
| `postgresql:users` | пользователи |

---

## Требования

- Ansible >= 2.14
- Ubuntu 22.04 / 24.04
- Группы `db-master` и `db-replica` в inventory
- Внутренняя сеть между узлами (репликация идёт по private IP)
- Порт `5432` открыт между master ↔ replica
- Секреты: `postgresql_replication_password`, `repmgr_password` (в тренинге — из Vault)

---

## Как запускать

### Полный кластер (рекомендуется)

```bash
source scripts/env.sh
ansible-playbook playbooks/task04_postgresql.yml
# или
make task4
```

Плейбук делает 5 plays:

1. Gather facts на `db-master:db-replica`
2. `roles: [postgresql_ha]` — install + configs
3. `tasks_from: setup_master` на `db-master`
4. `tasks_from: setup_replica` на `db-replica`
5. `tasks_from: repmgrd` на оба узла + verify

### Только конфиги / только master

```bash
ansible-playbook playbooks/task04_postgresql.yml --tags postgresql:configure
ansible-playbook playbooks/task04_postgresql.yml --tags postgresql:master
```

### Пример ручного вызова частей роли

```yaml
- hosts: db-master:db-replica
  become: true
  roles:
    - postgresql_ha

- hosts: db-master
  become: true
  tasks:
    - import_role:
        name: postgresql_ha
        tasks_from: setup_master

- hosts: db-replica
  become: true
  tasks:
    - import_role:
        name: postgresql_ha
        tasks_from: setup_replica

- hosts: db-master:db-replica
  become: true
  tasks:
    - import_role:
        name: postgresql_ha
        tasks_from: repmgrd
```

### Восстановление реплики (Task 10)

Отдельный плейбук `task10_vault_restore.yml` снова делает `repmgr standby clone` после «аварии».

---

## Переменные

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `postgresql_version` | `16` | версия PG |
| `postgresql_port` | `5432` | порт |
| `postgresql_data_dir` | `/var/lib/postgresql/16/main` | data |
| `postgresql_conf_dir` | `/etc/postgresql/16/main` | конфиги |
| `postgresql_replication_user` | `replicator` | пользователь репликации |
| `postgresql_replication_password` | `Repl@Train2026` | пароль (лучше Vault) |
| `repmgr_user` / `repmgr_db` | `repmgr` | пользователь и БД repmgr |
| `repmgr_password` | `Repmgr@Train2026` | пароль (лучше Vault) |
| `repmgr_conf_file` | `/etc/repmgr/16/repmgr.conf` | конфиг repmgr |
| `postgresql_node_id` | `1` | ID узла (переопределяется в inventory) |
| `postgresql_node_name` | hostname | имя узла в repmgr |

---

## Проверка

```bash
# Кто primary / standby
ssh ansible@<MASTER> "sudo -u postgres psql -c 'SELECT pg_is_in_recovery();'"
# → f на primary, t на standby

# Статус кластера repmgr
ssh ansible@<MASTER> "sudo -u postgres repmgr -f /etc/repmgr/16/repmgr.conf cluster show"

# Лаг репликации
ssh ansible@<MASTER> "sudo -u postgres psql -c 'SELECT * FROM pg_stat_replication;'"

# repmgrd
ssh ansible@<MASTER> "systemctl status repmgrd --no-pager"
```
