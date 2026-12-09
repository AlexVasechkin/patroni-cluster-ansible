# Передача WAL из защищённого контура в незащищённый (pgBackRest + S3)

Пошаговая ручная настройка. Источник `wal-src` в защищённом контуре кладёт
бэкапы и WAL в S3-бакет на MinIO `wal-s3`, который стоит на границе контуров.
Standby `wal-standby` в незащищённом контуре разворачивается из бэкапа и дальше
догоняет источник, читая WAL из того же бакета (`restore_command` → `archive-get`)
**с read-only ключом**.

Стенд поднимается командой `wal-transfer/up.sh`. Что уже сделано: стоят
пакеты, MinIO работает по HTTPS с бакетом `pgbackrest`, CA MinIO смонтирован на
PG-узлы в `/etc/pgbackrest/s3-ca.crt`. **Пользователи и политики MinIO, конфиги
pgBackRest и параметры PostgreSQL настраиваем руками по этой инструкции.**

Основная схема: S3 (разделы 0–9). Альтернативы с отдельным repo-хостом
pgBackRest описаны в разделах [10 (SSH)](#10-альтернатива-a-отдельный-repo-хост-ssh)
и [11 (TLS)](#11-альтернатива-b-repo-хост-с-tls-вместо-ssh).

---

## Оглавление

0. [Топология и потоки](#0-топология-и-потоки)
1. [Проверка стенда](#1-проверка-стенда)
2. [MinIO: пользователи и политики](#2-minio-пользователи-и-политики)
3. [Источник wal-src: репозиторий S3 и архивирование WAL](#3-источник-wal-src-репозиторий-s3-и-архивирование-wal)
4. [Stanza и первый полный бэкап](#4-stanza-и-первый-полный-бэкап)
5. [Standby wal-standby: restore из S3](#5-standby-wal-standby-restore-из-s3)
6. [Проверка передачи WAL](#6-проверка-передачи-wal)
7. [Проверка изоляции контуров и прав](#7-проверка-изоляции-контуров-и-прав)
8. [Замечания по безопасности схемы](#8-замечания-по-безопасности-схемы)
9. [Объём S3 и расписание бэкапов](#9-объём-s3-и-расписание-бэкапов)
10. [Альтернатива A: отдельный repo-хост (SSH)](#10-альтернатива-a-отдельный-repo-хост-ssh)
11. [Альтернатива B: repo-хост с TLS вместо SSH](#11-альтернатива-b-repo-хост-с-tls-вместо-ssh)
12. [Траблшутинг](#12-траблшутинг)
13. [Очистка](#13-очистка)

---

## 0. Топология и потоки

| Узел          | Контур        | IP                        | Что внутри                              | С хоста                               |
|---------------|---------------|---------------------------|-----------------------------------------|---------------------------------------|
| `wal-src`     | защищённый    | 172.30.0.10               | PG 16, кластер `16/main` запущен        | ssh `-p 2301`, PG `5451`              |
| `wal-s3`      | граница       | 172.30.0.40 / 172.31.0.40 | MinIO (HTTPS), бакет `pgbackrest`       | S3 API `https://localhost:9100`, консоль `https://localhost:9101` |
| `wal-standby` | незащищённый  | 172.31.0.20               | PG 16 **без кластера**                  | ssh `-p 2303`, PG `5452`              |
| `wal-final`   | незащищённый  | 172.31.0.30               | PG 16, кластер `16/main` запущен        | ssh `-p 2304`, PG `5453`              |

`wal-src` и `wal-standby` сидят в разных docker-сетях и друг друга не видят.
Единственная общая точка у них `wal-s3`.

Потоки (кто инициирует соединение):

```
 защищённый контур              │ граница │          незащищённый контур
                                │         │
 wal-src ── backup, archive-push ──HTTPS──▶ wal-s3 ◀──HTTPS── restore, archive-get ── wal-standby
          (ключ pgbr-src: RW)                         (ключ pgbr-standby: RO)
```

| # | Откуда → куда             | Ключ S3        | Права          | Зачем                                                       |
|---|---------------------------|----------------|----------------|-------------------------------------------------------------|
| 1 | `wal-src` → `wal-s3:9000`   | `pgbr-src`     | чтение/запись  | `stanza-create`, `backup`, `expire`, `archive-push`, `check` |
| 2 | `wal-standby` → `wal-s3:9000` | `pgbr-standby` | только чтение | `info`, `restore` (один раз), `archive-get` (постоянно)      |

В отличие от схемы с repo-хостом, **все команды pgBackRest для источника
запускаются на самом источнике**, а `wal-s3` ни к кому не подключается сам.
Входящих соединений в защищённый контур нет.

Удобные алиасы на хосте:

```bash
M="docker exec wal-s3 mc --insecure"   # mc внутри контейнера MinIO (алиас local = root)
```

---

## 1. Проверка стенда

```bash
cd wal-transfer && ./up.sh          # если ещё не поднят
docker exec wal-src     pg_lsclusters          # 16 main 5432 online
docker exec wal-standby pg_lsclusters          # пусто: кластера нет
docker exec wal-final   pg_lsclusters          # 16 main 5432 online
for n in wal-src wal-standby; do docker exec $n pgbackrest version; done   # pgBackRest 2.60.0

# HTTPS до MinIO с обеих сторон, сертификат проверяется по нашему CA
for n in wal-src wal-standby; do
  docker exec $n curl -s -o /dev/null -w "$n: %{http_code} verify=%{ssl_verify_result}\n" \
    --cacert /etc/pgbackrest/s3-ca.crt https://wal-s3:9000/minio/health/live
done                                           # 200 verify=0

$M ls local                                    # бакет pgbackrest/
```

Root-креды MinIO лежат в `wal-transfer/.env`, сертификаты MinIO и CA в
`wal-transfer/pki/s3/` (оба файла в `.gitignore`).

> pgBackRest работает с S3 **только по HTTPS**, поэтому TLS на MinIO нужен
> обязательно. Самоподписанный CA подключается через `repo1-storage-ca-file`.

---

## 2. MinIO: пользователи и политики

Заводим двух пользователей с разными политиками. Источнику нужны чтение,
запись и удаление (удаление делает `expire`), standby только чтение.

```bash
# алиас local под root (идемпотентно)
docker exec wal-s3 sh -c 'mc alias set local https://localhost:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD" --insecure'

docker exec -i wal-s3 sh -c 'cat > /tmp/pgbr-rw.json' <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
     "Resource": ["arn:aws:s3:::pgbackrest"]},
    {"Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
     "Resource": ["arn:aws:s3:::pgbackrest/transfer/*"]}
  ]
}
EOF

docker exec -i wal-s3 sh -c 'cat > /tmp/pgbr-ro.json' <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
     "Resource": ["arn:aws:s3:::pgbackrest"]},
    {"Effect": "Allow", "Action": ["s3:GetObject"],
     "Resource": ["arn:aws:s3:::pgbackrest/transfer/*"]}
  ]
}
EOF

$M admin policy create local pgbr-rw /tmp/pgbr-rw.json
$M admin policy create local pgbr-ro /tmp/pgbr-ro.json

# секреты генерируем на хосте и сохраняем в wal-transfer/.s3-keys (600, в .gitignore)
cd wal-transfer
[ -f .s3-keys ] || (umask 077; printf 'SRC_SECRET=%s\nSTB_SECRET=%s\n' "$(openssl rand -hex 20)" "$(openssl rand -hex 20)" > .s3-keys)
source ./.s3-keys

$M admin user add local pgbr-src     "$SRC_SECRET"
$M admin user add local pgbr-standby "$STB_SECRET"
$M admin policy attach local pgbr-rw --user pgbr-src
$M admin policy attach local pgbr-ro --user pgbr-standby

$M admin user info local pgbr-src        # PolicyName: pgbr-rw
$M admin user info local pgbr-standby    # PolicyName: pgbr-ro
docker exec wal-s3 rm -f /tmp/pgbr-rw.json /tmp/pgbr-ro.json
```

> `repo1-path=/transfer` (ниже) кладёт репозиторий в префикс `transfer/` бакета,
> поэтому права на объекты выданы только на `pgbackrest/transfer/*`. Префиксом
> можно разделить несколько источников в одном бакете с разными ключами.

---

## 3. Источник wal-src: репозиторий S3 и архивирование WAL

### 3.1. Конфиг pgBackRest

Секреты берутся из `wal-transfer/.s3-keys` (п.2). В новой сессии терминала
сначала выполните `source wal-transfer/.s3-keys`.

```bash
docker exec -i wal-src tee /etc/pgbackrest/pgbackrest.conf >/dev/null <<EOF
[global]
repo1-type=s3
repo1-s3-endpoint=wal-s3
repo1-storage-port=9000
repo1-storage-ca-file=/etc/pgbackrest/s3-ca.crt
repo1-s3-uri-style=path
repo1-s3-region=us-east-1
repo1-s3-bucket=pgbackrest
repo1-s3-key=pgbr-src
repo1-s3-key-secret=$SRC_SECRET
repo1-path=/transfer
repo1-retention-full=2

start-fast=y
compress-type=zst
log-level-console=info
log-level-file=detail

[transfer]
pg1-path=/var/lib/postgresql/16/main
EOF
docker exec wal-src chown postgres:postgres /etc/pgbackrest/pgbackrest.conf
docker exec wal-src chmod 600 /etc/pgbackrest/pgbackrest.conf     # в файле секрет
```

- `repo1-s3-uri-style=path` обязателен для MinIO: адрес вида `https://wal-s3:9000/pgbackrest/...`,
  а не `https://pgbackrest.wal-s3/...`.
- `repo1-s3-region` MinIO игнорирует, но pgBackRest требует его для подписи запросов.
- Ключи нельзя передать в командной строке (`option 'repo1-s3-key' is not allowed on the command-line`):
  только конфиг или переменные `PGBACKREST_REPO1_S3_KEY` и `PGBACKREST_REPO1_S3_KEY_SECRET`.

> **Шифрование репозитория** (`repo1-cipher-type=aes-256-cbc`, `repo1-cipher-pass=...`)
> включается **до** `stanza-create`, потом его не добавить без пересоздания
> stanza. В S3-схеме шифрует сам клиент, поэтому один и тот же `repo1-cipher-pass`
> нужен **на `wal-src` и на `wal-standby`**. Зато MinIO хранит только шифротекст.

### 3.2. Параметры PostgreSQL

```bash
docker exec -u postgres wal-src psql -c "ALTER SYSTEM SET archive_mode = 'on'"
docker exec -u postgres wal-src psql -c "ALTER SYSTEM SET archive_command = 'pgbackrest --stanza=transfer archive-push %p'"
docker exec -u postgres wal-src psql -c "ALTER SYSTEM SET archive_timeout = '60s'"   # форсировать переключение WAL раз в минуту
docker exec -u postgres wal-src psql -c "ALTER SYSTEM SET wal_level = 'replica'"    # уже по умолчанию, фиксируем явно
docker exec wal-src systemctl restart postgresql@16-main                             # archive_mode требует рестарта
docker exec -u postgres wal-src psql -c "SHOW archive_mode" -c "SHOW archive_command"
```

> `archive_timeout` задаёт верхнюю границу отставания standby при низкой нагрузке:
> пока сегмент не закрыт, он не уходит в архив. На проде значение выбирают по
> требуемому RPO (обычно 60–300s).

> На стенде `archive_mode`/`archive_command` могли остаться от прошлой схемы с
> repo-хостом. Тогда, пока не создана stanza (п.4), архиватор копит неотправленные
> сегменты в `pg_wal` и пишет ошибки в лог. После `stanza-create` он сам
> отправит накопленное.

---

## 4. Stanza и первый полный бэкап

Всё выполняется **на источнике**:

```bash
docker exec -u postgres wal-src pgbackrest --stanza=transfer stanza-create
docker exec -u postgres wal-src pgbackrest --stanza=transfer check               # переключает WAL и ждёт его в S3
docker exec -u postgres wal-src pgbackrest --stanza=transfer --type=full backup
docker exec -u postgres wal-src pgbackrest --stanza=transfer info

$M ls --recursive local/pgbackrest/transfer/ | head   # archive/transfer/..., backup/transfer/...
```

**Ожидание:** `check` завершается `check command end: completed successfully`,
`info` показывает `status: ok`, один `full backup` и непустой диапазон `wal archive min/max`.

Регулярные бэкапы и `expire` тоже запускаются на `wal-src`. Оценка объёма S3
и расписание (full раз в 2 суток, diff раз в 8 ч, incr ежечасно, systemd-таймеры) описаны в
[разделе 9](#9-объём-s3-и-расписание-бэкапов).

---

## 5. Standby wal-standby: restore из S3

### 5.1. Конфиг pgBackRest (read-only ключ)

```bash
docker exec -i wal-standby tee /etc/pgbackrest/pgbackrest.conf >/dev/null <<EOF
[global]
repo1-type=s3
repo1-s3-endpoint=wal-s3
repo1-storage-port=9000
repo1-storage-ca-file=/etc/pgbackrest/s3-ca.crt
repo1-s3-uri-style=path
repo1-s3-region=us-east-1
repo1-s3-bucket=pgbackrest
repo1-s3-key=pgbr-standby
repo1-s3-key-secret=$STB_SECRET
repo1-path=/transfer

log-level-console=info
log-level-file=detail

[transfer]
pg1-path=/var/lib/postgresql/16/main
EOF
docker exec wal-standby chown postgres:postgres /etc/pgbackrest/pgbackrest.conf
docker exec wal-standby chmod 600 /etc/pgbackrest/pgbackrest.conf
```

Здесь нет `repo1-retention-*`: standby бэкапов не делает и ничего не удаляет
(не сможет: ключ read-only).

Проверка доступа к репозиторию с незащищённой стороны:

```bash
docker exec -u postgres wal-standby pgbackrest --stanza=transfer info   # тот же бэкап, что в п.4
```

### 5.2. Каркас кластера (Debian-раскладка)

В Ubuntu конфиги лежат в `/etc/postgresql/16/main`, а не в PGDATA, и в бэкап
не попадают. Создаём кластер ради конфигов и systemd-юнита, а data-каталог
очищаем:

```bash
docker exec wal-standby pg_createcluster 16 main            # без --start
docker exec wal-standby bash -c 'rm -rf /var/lib/postgresql/16/main/*'
```

Если `wal-src` будет нужен с нестандартными параметрами (`max_connections`,
`max_wal_senders`, `max_worker_processes` и т.п.), на standby значения должны быть
**не меньше**, чем на источнике, иначе recovery остановится. Править их здесь:
`/etc/postgresql/16/main/postgresql.conf`. `archive_mode` на standby оставить `off`.

### 5.3. Restore в режиме standby

```bash
docker exec -u postgres wal-standby pgbackrest --stanza=transfer --type=standby restore
```

`--type=standby` создаёт `standby.signal` и прописывает в
`postgresql.auto.conf`:

```
restore_command = 'pgbackrest --stanza=transfer archive-get %f "%p"'
```

Убедиться:

```bash
docker exec wal-standby ls /var/lib/postgresql/16/main/standby.signal
docker exec wal-standby cat /var/lib/postgresql/16/main/postgresql.auto.conf
```

### 5.4. Запуск

```bash
docker exec wal-standby systemctl enable --now postgresql@16-main
docker exec wal-standby tail -n 30 /var/log/postgresql/postgresql-16-main.log
```

**Ожидание в логе:** `entering standby mode`, `restored log file "0000000100000000000000XX" from archive`,
`consistent recovery state reached`, `database system is ready to accept read-only connections`.

`archive_mode = 'on'`, пришедший из `postgresql.auto.conf` источника, на standby
ничего не архивирует (для этого нужен `always`), поэтому он безвреден.

---

## 6. Проверка передачи WAL

```bash
# Состояние standby
docker exec -u postgres wal-standby psql -c "SELECT pg_is_in_recovery(), pg_last_wal_replay_lsn(), pg_last_xact_replay_timestamp()"

# Пишем на источнике и принудительно закрываем сегмент
docker exec -u postgres wal-src psql -c "CREATE TABLE IF NOT EXISTS transfer_probe(id serial, ts timestamptz DEFAULT now(), note text)"
docker exec -u postgres wal-src psql -c "INSERT INTO transfer_probe(note) VALUES ('probe '||now())"
docker exec -u postgres wal-src psql -c "SELECT pg_switch_wal()"

# Сегмент в S3
docker exec -u postgres wal-src psql -Atc "SELECT last_archived_wal, failed_count FROM pg_stat_archiver"
docker exec -u postgres wal-src pgbackrest --stanza=transfer info | grep 'wal archive'

# Через ~5–10 с данные на standby
docker exec -u postgres wal-standby psql -c "SELECT * FROM transfer_probe ORDER BY id DESC LIMIT 3"
```

**Ожидание:** `pg_is_in_recovery = t`, строка из `INSERT` видна на standby,
`pg_last_wal_replay_lsn` растёт.

Сквозная проверка задержки без `pg_switch_wal()`: вставить строку и засечь,
через сколько она появится на standby. Ожидание: ≤ `archive_timeout` + ~5 с
(standby опрашивает `restore_command` раз в 5 с после неудачного `archive-get`).

Попытка записи на standby должна падать:

```bash
docker exec -u postgres wal-standby psql -c "INSERT INTO transfer_probe(note) VALUES ('x')"
# ERROR:  cannot execute INSERT in a read-only transaction
```

---

## 7. Проверка изоляции контуров и прав

```bash
# Прямой связи источник ↔ standby нет
docker exec wal-src     ping -c1 -W1 172.31.0.20    # 100% packet loss
docker exec wal-standby ping -c1 -W1 172.30.0.10    # 100% packet loss
docker exec wal-standby nc -zv -w2 172.30.0.10 5432 # fail

# Ключ standby: чтение есть, записи и удаления нет
docker exec wal-s3 sh -c "mc alias set stb https://localhost:9000 pgbr-standby '$STB_SECRET' --insecure >/dev/null"
$M ls stb/pgbackrest/transfer/                                   # OK: archive/ backup/
docker exec wal-s3 sh -c 'echo x > /tmp/x; mc --insecure cp /tmp/x stb/pgbackrest/transfer/x'           # Access Denied
$M rm --recursive --force stb/pgbackrest/transfer/archive        # Access Denied
$M ls --recursive local/pgbackrest/transfer/archive | wc -l      # число объектов не изменилось
docker exec wal-s3 sh -c 'mc alias rm stb; rm -f /tmp/x'

# Ключ standby не имеет доступа к другим бакетам
$M mb local/other && docker exec wal-s3 sh -c "mc alias set stb https://localhost:9000 pgbr-standby '$STB_SECRET' --insecure >/dev/null"
$M ls stb/other                                                  # Access Denied
docker exec wal-s3 mc alias rm stb; $M rb local/other
```

Проверено на этом стенде (pgBackRest 2.60.0 + MinIO 2025-07-23): с политикой
`pgbr-ro` проходят `info`, `restore --type=standby` и `archive-get`, а
`archive-push` получает `AccessDenied`.

> `archive-push` со standby для проверки прав не годится: если сегмент с таким
> же содержимым уже есть в архиве, pgBackRest только предупредит и завершится
> успешно, ничего не записав. Поэтому права проверяем напрямую через `mc`.

---

## 8. Замечания по безопасности схемы

1. **Входящих соединений в защищённый контур нет.** Все соединения
   инициирует `wal-src` (исходящий HTTPS на `wal-s3:9000`). Это главное отличие
   от схемы с repo-хостом, где `backup` требует соединения repo → источник
   (см. [10.8](#108-особенности-схемы-с-repo-хостом)).
2. **Standby действительно только читает.** Права ограничены IAM-политикой
   MinIO (`pgbr-ro`), а не доверием к shell-доступу: записать, удалить или
   подменить WAL и бэкапы с открытой стороны нельзя. Читать он может всё
   внутри `transfer/`, но это ему и нужно для восстановления.
3. **Секреты.** RW-ключ хранится только на `wal-src`, RO-ключ только на
   `wal-standby`, оба в `pgbackrest.conf` с правами `600`. Root-креды MinIO
   лежат в `wal-transfer/.env` и на узлах не нужны. Утечка RO-ключа = утечка
   данных (см. п.4), но не порча репозитория.
4. **Состав данных.** WAL содержит **всё**: все БД кластера, роли и хэши
   паролей (`pg_authid`). Если в открытый контур можно передавать только часть
   данных, физическая репликация не подходит. Нужна логическая (publication
   на конкретные таблицы), например с источника на `wal-final`: см.
   [07-logical-replication-from-standby.md](07-logical-replication-from-standby.md).
5. **Шифрование.** Без `repo1-cipher-type` объекты в MinIO лежат сжатыми, но
   открытыми, и компрометация `wal-s3` раскрывает всё. С шифрованием MinIO
   видит только шифротекст, но ключ шифрования есть на standby (п.3.1).
   Дополнительно можно включить шифрование на стороне MinIO (SSE-KMS), но от
   владельца MinIO оно не защищает.
6. **MinIO как граница.** `wal-s3` подключён к обеим сетям. В проде обычно
   ставят два MinIO, по одному в каждом контуре, с **односторонней** bucket
   replication (защищённый → открытый). Тогда открытый контур вообще не имеет
   сетевого доступа к защищённому сегменту, а standby читает из «своего» MinIO.
7. **Целостность.** pgBackRest проверяет контрольные суммы файлов при
   `restore`/`archive-get`, поэтому подмена объекта в S3 будет обнаружена, но
   не предотвращена. Предотвращают её права (п.2) и, при необходимости,
   object lock / версионирование бакета.

---

## 9. Объём S3 и расписание бэкапов

### 9.1. Почему размер pg_dump не подходит для оценки

pgBackRest копирует **физические файлы** кластера, поэтому считать надо от
размера на диске, а не от логического дампа. В дампе нет того, что занимает
место в PGDATA:

- **индексы**: в дампе только их DDL, а на диске это часто 30–60% объёма;
- **bloat**: мёртвые строки и пустые страницы в таблицах и индексах;
- **сжатие** дампа в формате `-Fc`.

Поэтому при дампе 200 ГБ и кластере 1 ТБ сжатый полный бэкап обычно будет
**больше дампа, но заметно меньше 1 ТБ**.

### 9.2. Замеры на источнике

**Состав кластера:**

```sql
-- Таблицы (вместе с TOAST) против индексов, в текущей БД
SELECT pg_size_pretty(sum(pg_table_size(c.oid)))   AS tables_with_toast,
       pg_size_pretty(sum(pg_indexes_size(c.oid))) AS indexes,
       pg_size_pretty(pg_database_size(current_database())) AS db_total
FROM pg_class c
WHERE c.relkind IN ('r','m','p');

-- Все БД кластера
SELECT datname, pg_size_pretty(pg_database_size(datname)) FROM pg_database ORDER BY pg_database_size(datname) DESC;
```

Если велик bloat, стоит сделать `pg_repack` или `VACUUM FULL` **до** первого
полного бэкапа: пустые страницы почти ничего не весят после сжатия, а
мёртвые строки весят.

**Коэффициент сжатия** на выборке реальных файлов тем же алгоритмом, что у
pgBackRest (`compress-type=zst`, уровень 3 по умолчанию):

```bash
# на источнике; CLI zstd по умолчанию не установлен (pgBackRest использует библиотеку)
sudo apt-get install -y zstd

# под postgres: ~50 случайных файлов из base/
cd /var/lib/postgresql/16/main/base
find . -type f -size +10M | shuf -n 50 > /tmp/sample.lst
raw=$(xargs du -cb < /tmp/sample.lst | tail -1 | cut -f1)
zst=$(xargs cat < /tmp/sample.lst | zstd -3 -T0 -c | wc -c)
awk -v r="$raw" -v z="$zst" 'BEGIN { printf "raw=%.1f GB  zst=%.1f GB  ratio=%.2f\n", r/2^30, z/2^30, r/z }'
```

На стенде файлов больше 10 МБ почти нет, поэтому там уберите `-size +10M`.

Типичные значения: 3–5× для обычных таблиц и индексов, 1–1,5× для уже
сжатых данных (`bytea` с медиа, сжатый TOAST).

**Объём WAL:**

```sql
-- Замер за сутки
SELECT pg_current_wal_lsn();      -- запомнить, например 1A2/3B000000
-- через 24 часа:
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), '1A2/3B000000'));

-- Или накопительно (PG14+)
SELECT pg_size_pretty(wal_bytes) AS wal_since_reset, stats_reset FROM pg_stat_wal;
```

Учитывайте пики: ночные ETL, массовые `UPDATE`, `VACUUM`, перестроение
индексов. WAL сжимается примерно в 2–4 раза.

### 9.3. Формула

Для расписания из п.9.6 (full раз в 2 суток, diff раз в 8 ч, incr ежечасно,
`repo1-retention-archive-type=diff`, `repo1-retention-archive=3`):

```
P    = PGDATA
F    = c × P                    один full; c — доля после сжатия
Пик  = (N + 1) × F              N = repo1-retention-full
     + 5 × d × F                3 diff (~24–40 ч) + ~28 incr, block incremental; d — доля изменений за сутки
     + W                        WAL за окно 16–24 ч ≈ сутки, сжатый
Итог = Пик × 1,3 / 0,8          рост БД 30% и заполнение S3 не более 80%
```

**`N + 1`:** `expire` удаляет старый полный бэкап только после того, как
**новый успешно завершился**. На время создания очередного полного бэкапа в
репозитории лежит на один полный больше, чем задаёт `repo1-retention-full`.

**Diff/incr:** по умолчанию pgBackRest копирует изменённый файл целиком, так
что одна изменённая строка в 1-ГБ сегменте таблицы стоит 1 ГБ. **Block
incremental** (`repo1-bundle=y` + `repo1-block=y`, pgBackRest ≥ 2.46)
копирует только изменённые блоки и уменьшает diff/incr в разы.

**WAL:** при `retention-archive-type=diff` хранится WAL только за окно 16–24 ч,
а не за весь цикл full. Паузы бэкапов (п.9.6.1) и сбои бэкапов добавляют
W за каждые сутки без успешного бэкапа.

### 9.4. Суммарный объём S3

Допущения (замените своими замерами из п.9.2):

| Параметр | Значение | Комментарий |
|---|---|---|
| c — доля после сжатия | **0,8** | много JSON в TOAST: PostgreSQL уже сжал его (pglz/lz4), zst почти ничего не добавляет. Для обычных таблиц и индексов ~0,3 |
| d — изменения за сутки | 5% | `UPDATE` JSON-поля переписывает TOAST-значение целиком, при частых обновлениях больше |
| W — WAL за сутки, сжатый | 12% от P | зависит от нагрузки, а не от размера |
| Рост БД / заполнение S3 | ×1,3 / ≤ 80% | рост применяется ко всему объёму |

**`repo1-retention-full=1`** (2 full на пике): Итог ≈ (1,6 + 0,2 + 0,12) × 1,3 / 0,8 ≈ **3,1 × P**

| ГБ | 100 | 1100 | 2800 |
|---|---|---|---|
| Один full, F = 0,8P | 80 | 880 | 2240 |
| 2 full на пике (2F) | 160 | 1760 | 4480 |
| diff + incr (5 × d × F) | 20 | 220 | 560 |
| WAL (0,12P) | 12 | 132 | 336 |
| **Пик** | 192 | 2112 | 5376 |
| × 1,3 (рост) | 250 | 2746 | 6989 |
| **/ 0,8 (заполнение)** | **312** | **3432** | **8736** |

**`repo1-retention-full=2`** (3 full на пике, как в конфиге п.9.6): Итог ≈ (2,4 + 0,2 + 0,12) × 1,3 / 0,8 ≈ **4,4 × P**

| ГБ | 100 | 1100 | 2800 |
|---|---|---|---|
| 3 full на пике (3F) | 240 | 2640 | 6720 |
| diff + incr (5 × d × F) | 20 | 220 | 560 |
| WAL (0,12P) | 12 | 132 | 336 |
| **Пик** | 272 | 2992 | 7616 |
| × 1,3 (рост) | 354 | 3890 | 9901 |
| **/ 0,8 (заполнение)** | **442** | **4862** | **12 376** |

Сводно:

| PGDATA | `retention-full=1` | `retention-full=2` |
|---|---|---|
| 100 ГБ | **~310 ГБ** | **~440 ГБ** |
| 1100 ГБ | **~3,4 ТБ** | **~4,9 ТБ** |
| 2800 ГБ | **~8,7 ТБ** | **~12,4 ТБ** |

`retention-full=1` экономит один full, но сразу после нового full окно WAL
сжимается до длительности full (п.9.6): отстающий standby теряет сегменты.

Не входят в расчёт: erasure coding MinIO (×1,33–1,5 на сырых дисках, п.9.8),
длительные паузы бэкапов, версионирование бакета.

Самый точный способ — сделать один настоящий полный бэкап и посмотреть
`pgbackrest info`. Значение `repo1: backup set size` и есть реальный F, а
c = F / P. Затем неделю наблюдать за ростом WAL и размером diff/incr.

### 9.5. Длительность полного бэкапа и нагрузка

Время определяет самое медленное звено:

| Звено | Оценка | Время на 1 ТБ |
|---|---|---|
| Чтение с диска источника | 300–500 МБ/с (SSD) | ~35–60 мин |
| Сжатие zst-3 | ~150–300 МБ/с на поток × `process-max` | при `process-max=4` ~15–30 мин |
| Сеть до S3 (сжатые ~290 ГБ) | 1 Гбит/с ≈ 110 МБ/с | ~45 мин |
| То же через узкий межконтурный канал | 100 Мбит/с | **~7 ч** |

Канал до `wal-s3` замерьте заранее: через межсетевой экран или шлюз между
контурами он часто оказывается главным ограничением.

Нагрузка на источник:
- 1 ТБ чтения с диска (вытесняет кэш ОС) и CPU на сжатие: регулируется `process-max`;
- `start-fast=y` вызывает немедленный checkpoint, а это пик записи. Для плановых
  бэкапов лучше `start-fast=n`: бэкап дождётся очередного checkpoint;
- каждый полный бэкап — это **полная копия базы через границу контуров**. Если
  передача согласуется или проходит аудит, это аргумент за редкие full
  плюс incr с block incremental.

### 9.6. Расписание: full раз в 2 суток, diff раз в 8 часов, incr ежечасно

S3 используется как канал передачи, поэтому WAL в нём держим ровно столько,
сколько нужно, чтобы standby успел его прочитать, плюс запас. Удаляет WAL
штатный `expire`, который pgBackRest запускает после каждого успешного
бэкапа. Граница удаления WAL привязана к full/diff, поэтому фактически WAL
очищается после diff (и full), а после incr не меняется. Ручного удаления
объектов в S3 нет.

| Тип  | Когда                                      | Зачем |
|------|--------------------------------------------|-------|
| full | 01:00 по нечётным числам                   | основа цепочки |
| diff | 09:00 и 17:00 ежедневно, 01:00 по чётным   | обрезает цепочку incr и сдвигает границу WAL |
| incr | каждый час, кроме 01:00, 09:00, 17:00      | точки restore между diff |

Для restore нужно не больше full + diff + 7 incr.

> `*-*-1/2` в systemd означает нечётные числа месяца. После 31-го идёт 1-е,
> поэтому раз в несколько месяцев full выполняется два дня подряд, а diff в 01:00
> в эти дни не делается. На хранение WAL это не влияет.

`[global]` на `wal-src` целиком (заменяет конфиг из п.3.1):

```bash
docker exec -i wal-src tee /etc/pgbackrest/pgbackrest.conf >/dev/null <<EOF
[global]
repo1-type=s3
repo1-s3-endpoint=wal-s3
repo1-storage-port=9000
repo1-storage-ca-file=/etc/pgbackrest/s3-ca.crt
repo1-s3-uri-style=path
repo1-s3-region=us-east-1
repo1-s3-bucket=pgbackrest
repo1-s3-key=pgbr-src
repo1-s3-key-secret=$SRC_SECRET
repo1-path=/transfer
# 2 full: diff прошлого цикла живут, пока жив их full, и после нового full окно WAL не обнуляется
repo1-retention-full=2
# 3 последних diff (+ их incr); diff старше удаляются вместе со своими incr
repo1-retention-diff=3
# WAL хранится от начала 3-го с конца full/diff: окно 16–24 ч
repo1-retention-archive-type=diff
repo1-retention-archive=3
# block incremental: diff/incr копируют только изменённые блоки
repo1-bundle=y
repo1-block=y

compress-type=zst
process-max=4
# плановый бэкап без принудительного checkpoint
start-fast=n
log-level-console=info
log-level-file=detail

[transfer]
pg1-path=/var/lib/postgresql/16/main
EOF
docker exec wal-src chown postgres:postgres /etc/pgbackrest/pgbackrest.conf
docker exec wal-src chmod 600 /etc/pgbackrest/pgbackrest.conf
```

> pgBackRest не поддерживает комментарии в конце строки: всё после `=` становится
> значением. Комментарии пишем только отдельной строкой с `#`.

#### Как `expire` удаляет WAL

`repo1-retention-archive-type=diff` + `repo1-retention-archive=3`: после
каждого бэкапа берутся 3 последних бэкапа типа full или diff, и WAL старше
начала самого старого из них удаляется. Incr в этом счёте не участвуют,
поэтому граница сдвигается только при новом diff или full. WAL, нужный для
консистентности каждого хранимого бэкапа (от его start до stop), сохраняется
всегда, поэтому любой бэкап в S3 восстанавливаем. PITR между старыми бэкапами
при этом невозможен, но для канала передачи он и не нужен.

**Окно WAL для standby:** сразу после diff ≈ (`retention-archive` − 1) × 8 ч,
перед следующим diff ≈ `retention-archive` × 8 ч. При `=3` это **16–24 ч**.
Если `wal-standby` отстанет сильнее, `archive-get` не найдёт удалённый
сегмент, и standby придётся пересоздавать (п.9.6.1). Окно нужно выбирать
больше, чем restore плюс догон standby и плюс допустимый простой.

Связи параметров:

- `repo1-retention-diff` ≥ `repo1-retention-archive`. Иначе full/diff в репозитории
  меньше, чем `retention-archive`, и окно становится меньше расчётного.
- `repo1-retention-full=2`. При `=1` новый full удаляет старый вместе со
  всеми его diff, и WAL остаётся только от начала нового full, то есть окно в
  этот момент равно длительности full.

Объём S3 на пике ≈ 3 full + 3 diff + их incr + WAL за 16–24 ч: для данных с
большим количеством JSON в TOAST это ~4,4 × PGDATA (расчёт в п.9.4).

Мониторинг на standby (алерт, если отставание больше половины окна):

```sql
SELECT now() - pg_last_xact_replay_timestamp() AS replay_lag;   -- на простое источника растёт ложно
```

#### Нагрузка

- Каждый бэкап, даже incr, проходит по всем файлам PGDATA (stat), выполняет
  `pg_backup_start/stop` и checkpoint. При `start-fast=n` бэкап ждёт
  spread-checkpoint (до ~`checkpoint_timeout`).
- Без `repo1-block=y` diff и incr копируют изменённый файл таблицы **целиком** (до 1 ГБ).
  С block incremental копируются только изменённые блоки, но изменённые
  файлы всё равно читаются полностью.
- Бэкапы не должны перекрываться. Юнит ниже пропускает запуск, если идёт
  другой бэкап. Incr, пропущенный из-за долгого full, не страшен, но **full
  длиннее 8 ч съест diff в 09:00**. Длительность full оценивается по п.9.5;
  для 2 ТБ через канал 1 Гбит/с это ~1,5–2 ч.

#### systemd-таймеры

В контейнерах стенда нет cron, поэтому используем systemd-таймеры. Вариант
для cron описан ниже.

```bash
docker exec -i wal-src tee /etc/systemd/system/pgbackrest-backup@.service >/dev/null <<'EOF'
[Unit]
Description=pgBackRest %i backup (stanza transfer)
After=postgresql@16-main.service

[Service]
Type=oneshot
User=postgres
# если идёт другой бэкап, этот запуск пропускается (exit 0), а не падает на lock stanza
ExecStart=/usr/bin/flock -n -E 0 /run/lock/pgbackrest-transfer.lock /usr/bin/pgbackrest --stanza=transfer --type=%i backup
EOF

mktimer() { # $1 — тип, $2.. — строки OnCalendar
  local t=$1; shift
  { printf '[Unit]\nDescription=pgBackRest %s backup\n\n[Timer]\n' "$t"
    for c in "$@"; do printf 'OnCalendar=%s\n' "$c"; done
    printf 'Persistent=true\nUnit=pgbackrest-backup@%s.service\n\n[Install]\nWantedBy=timers.target\n' "$t"
  } | docker exec -i wal-src tee /etc/systemd/system/pgbackrest-$t.timer >/dev/null
}
mktimer full '*-*-1/2 01:00:00'
mktimer diff '*-*-* 09,17:00:00' '*-*-2/2 01:00:00'
mktimer incr '*-*-* 00,02..08,10..16,18..23:00:00'

docker exec wal-src systemctl daemon-reload
docker exec wal-src systemctl enable --now pgbackrest-full.timer pgbackrest-diff.timer pgbackrest-incr.timer
docker exec wal-src systemctl list-timers 'pgbackrest-*'
```

Проверка без ожидания расписания:

```bash
docker exec -u postgres wal-src pgbackrest --stanza=transfer info | grep -E 'backup:|wal archive'
docker exec wal-src systemctl start pgbackrest-backup@diff.service     # выполнится синхронно
docker exec wal-src systemctl status pgbackrest-backup@diff.service --no-pager | tail -5
docker exec -u postgres wal-src pgbackrest --stanza=transfer info | grep -E 'backup:|wal archive'
docker exec wal-src grep -E "remove archive|expire" /var/log/pgbackrest/transfer-backup.log | tail -5
```

**Ожидание:** появился новый `diff backup`. Когда в репозитории больше 3 full/diff,
`wal archive min` после каждого diff сдвигается к началу 3-го с конца full/diff,
а в логе появляются строки `remove archive ...`. После incr `wal archive min`
не меняется.

Ручные запуски из п.4 при `start-fast=n` будут ждать checkpoint. Для ручного
запуска можно добавить `--start-fast` в командной строке.

#### cron (вместо systemd-таймеров)

На серверах, где бэкапы принято запускать из cron, то же расписание задаётся
одним файлом в `/etc/cron.d`. **Включайте что-то одно**, cron или таймеры: общий
`flock` не даст бэкапам пересечься, но запуски будут дублироваться и пропускаться.

```bash
sudo tee /etc/cron.d/pgbackrest-transfer >/dev/null <<'EOF'
SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=""
LOCK=/run/lock/pgbackrest-transfer.lock
LOG=/var/log/pgbackrest/transfer-cron.log

# m h  dom     mon dow user     command
# full: 01:00 по нечётным числам
0 1    1-31/2  *   *   postgres flock -n $LOCK pgbackrest --stanza=transfer --type=full backup >>$LOG 2>&1
# diff: 09:00 и 17:00 ежедневно, 01:00 по чётным числам
0 9,17 *       *   *   postgres flock -n $LOCK pgbackrest --stanza=transfer --type=diff backup >>$LOG 2>&1
0 1    2-30/2  *   *   postgres flock -n $LOCK pgbackrest --stanza=transfer --type=diff backup >>$LOG 2>&1
# incr: каждый час, кроме 01, 09, 17
0 0,2-8,10-16,18-23 * * * postgres flock -n $LOCK pgbackrest --stanza=transfer --type=incr backup >>$LOG 2>&1
EOF
sudo chmod 644 /etc/cron.d/pgbackrest-transfer      # cron.d: владелец root, 644, в имени файла нет точек
```

- `1-31/2` и `2-30/2` — нечётные и чётные числа, как `*-*-1/2` и `*-*-2/2` в таймерах.
- Если идёт другой бэкап, `flock -n` молча пропускает запуск. В
  `transfer-cron.log` попадает только консольный вывод pgBackRest; подробный
  лог остаётся в `transfer-backup.log`.
- Переменные из шапки файла (`LOCK`, `LOG`) cron передаёт в окружение, а
  раскрывает их `/bin/sh` при запуске команды.
- В отличие от `Persistent=true` у таймеров, cron не выполняет пропущенные запуски
  после простоя сервера: следующий бэкап будет по расписанию.
- `/var/log/pgbackrest` принадлежит `postgres`, поэтому cron-задача от `postgres`
  может туда писать.

Проверка:

```bash
sudo grep -i pgbackrest /var/log/syslog | tail -5    # CRON[...]: (postgres) CMD (flock -n ...)
tail -5 /var/log/pgbackrest/transfer-cron.log
sudo -u postgres pgbackrest --stanza=transfer info | grep -E 'backup:|wal archive'
```

#### 9.6.1. Пересоздание standby: пауза бэкапов

Restore большой базы (2 ТБ — часы) и догон standby должны уложиться в окно WAL.
Кроме того, если restore идёт из diff или incr, `expire` может удалить сам этот
бэкап прямо во время restore. Поэтому на время пересоздания бэкапы на
источнике останавливаем: без бэкапов нет `expire`, и в S3 ничего не удаляется,
а `archive-push` продолжает работать.

```bash
# 1. пауза: таймеры off, дождаться окончания текущего бэкапа
docker exec wal-src systemctl stop pgbackrest-full.timer pgbackrest-diff.timer pgbackrest-incr.timer
#    для cron вместо этого: sudo mv /etc/cron.d/pgbackrest-transfer /root/pgbackrest-transfer.cron.paused
docker exec wal-src flock /run/lock/pgbackrest-transfer.lock true

# 2. restore по п.5.2–5.4 из последнего бэкапа (не старше часа); --process-max ускоряет restore
docker exec -u postgres wal-standby pgbackrest --stanza=transfer --type=standby --process-max=8 restore

# 3. дождаться, пока standby догонит источник (п.6: replay_lag мал, новые строки видны)

# 4. вернуть таймеры
docker exec wal-src systemctl start pgbackrest-full.timer pgbackrest-diff.timer pgbackrest-incr.timer
#    для cron: sudo mv /root/pgbackrest-transfer.cron.paused /etc/cron.d/pgbackrest-transfer
```

`pgbackrest stop` на `wal-src` для паузы не подходит: он останавливает и
`archive-push`, и WAL начинает копиться в `pg_wal` источника.

**Standby расписание бэкапов не касается:** он восстановлен один раз и дальше
только читает WAL.

### 9.7. Почему не «один full и дальше только WAL»

Технически это работает: standby хватает одного restore и непрерывного WAL. Но:

| Последствие | Почему |
|---|---|
| S3 растёт без ограничения (~600 ГБ в месяц в примере) | `expire` не трогает WAL новее самого старого хранимого full, а он единственный |
| Пересоздание standby — часы или сутки | restore + проигрывание **всего** WAL с момента full; применение WAL однопоточное (~50–200 МБ/с) |
| Один битый или потерянный сегмент ломает цепочку навсегда | дальше пройти нельзя ни standby, ни новому restore; нужен новый full |
| Full всё равно понадобится | после `pg_upgrade` (новый system identifier → `stanza-upgrade` + full) |

Удалять WAL в обход pgBackRest (lifecycle-правилом MinIO или скриптом) не нужно:
регулярные бэкапы и `repo1-retention-archive-type=diff` (п.9.6) ограничивают WAL
штатно, а все бэкапы в S3 остаются восстанавливаемыми.

### 9.8. Что ещё учесть в объёме

- **Erasure coding MinIO:** сырой объём дисков = полезный × (data+parity)/data,
  например ×1,5 при EC:4 на 12 дисках. В режиме с одним диском без накладных расходов.
- **Версионирование или object lock бакета:** удалённые `expire` объекты занимают
  место до истечения срока хранения версий.
- **Шифрование** (`repo1-cipher-type`) объём не меняет: шифруется уже сжатый поток.
- **Standby** места в S3 не занимает, но ему нужен свой диск под развёрнутый кластер (1 ТБ+).
- **Рост базы** за горизонт планирования.

---

## 10. Альтернатива A: отдельный repo-хост (SSH)

Классическая схема pgBackRest: репозиторий лежит на диске отдельного хоста
`wal-repo`, узлы ходят к нему по SSH. Используйте её, если S3 недоступен.

| # | Откуда → куда              | Пользователь                  | Зачем                                              |
|---|----------------------------|-------------------------------|----------------------------------------------------|
| 1 | `wal-src` → `wal-repo`     | `postgres` → `pgbackrest`     | `archive-push`, `check`                            |
| 2 | `wal-repo` → `wal-src`     | `pgbackrest` → `postgres`     | `backup`, `stanza-create` (только с repo-хоста)    |
| 3 | `wal-standby` → `wal-repo` | `postgres` → `pgbackrest`     | `restore`, `archive-get`                           |

### 10.1. Запуск repo-хоста

`wal-repo` описан в compose под профилем `repo-host` и по умолчанию не поднимается:

```bash
cd wal-transfer
docker compose --profile repo-host up -d --build wal-repo
docker exec wal-repo pgbackrest version          # 2.60.0, как на PG-узлах
```

Адреса: 172.30.0.41 (защищённый) и 172.31.0.41 (открытый), ssh с хоста `-p 2302`.
Репозиторий хранится в томе `repo-data` (`/var/lib/pgbackrest`), владелец `pgbackrest`.

> Перед переходом на эту схему уберите S3-конфиги из `/etc/pgbackrest/pgbackrest.conf`
> на `wal-src` и `wal-standby`: stanza в S3 и на repo-хосте независимы.

### 10.2. SSH-доверие

```bash
# ключи (если ещё нет)
docker exec -u pgbackrest wal-repo    bash -c 'mkdir -m 700 -p ~/.ssh; [ -f ~/.ssh/id_ed25519 ] || ssh-keygen -q -t ed25519 -N "" -f ~/.ssh/id_ed25519'
docker exec -u postgres   wal-src     bash -c 'mkdir -m 700 -p ~/.ssh; [ -f ~/.ssh/id_ed25519 ] || ssh-keygen -q -t ed25519 -N "" -f ~/.ssh/id_ed25519'
docker exec -u postgres   wal-standby bash -c 'mkdir -m 700 -p ~/.ssh; [ -f ~/.ssh/id_ed25519 ] || ssh-keygen -q -t ed25519 -N "" -f ~/.ssh/id_ed25519'

# wal-src → wal-repo (поток 1)
docker exec wal-src cat /var/lib/postgresql/.ssh/id_ed25519.pub \
  | docker exec -i -u pgbackrest wal-repo sh -c 'cat >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'
# wal-standby → wal-repo (поток 3)
docker exec wal-standby cat /var/lib/postgresql/.ssh/id_ed25519.pub \
  | docker exec -i -u pgbackrest wal-repo sh -c 'cat >> ~/.ssh/authorized_keys'
# wal-repo → wal-src (поток 2). На wal-standby ключ repo-хоста НЕ кладём
docker exec wal-repo cat /home/pgbackrest/.ssh/id_ed25519.pub \
  | docker exec -i -u postgres wal-src sh -c 'cat >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'

# known_hosts (у ssh-keyscan нет флага -q)
docker exec -u postgres   wal-src     sh -c 'ssh-keyscan -t ed25519 wal-repo 2>/dev/null >> ~/.ssh/known_hosts'
docker exec -u postgres   wal-standby sh -c 'ssh-keyscan -t ed25519 wal-repo 2>/dev/null >> ~/.ssh/known_hosts'
docker exec -u pgbackrest wal-repo    sh -c 'ssh-keyscan -t ed25519 wal-src  2>/dev/null >> ~/.ssh/known_hosts'

# проверка: печатают имя хоста без запроса пароля
docker exec -u postgres   wal-src     ssh -o BatchMode=yes pgbackrest@wal-repo hostname
docker exec -u postgres   wal-standby ssh -o BatchMode=yes pgbackrest@wal-repo hostname
docker exec -u pgbackrest wal-repo    ssh -o BatchMode=yes postgres@wal-src     hostname
```

### 10.3. Конфиг wal-repo

```bash
docker exec -i wal-repo tee /etc/pgbackrest/pgbackrest.conf >/dev/null <<'EOF'
[global]
repo1-path=/var/lib/pgbackrest
repo1-retention-full=2
start-fast=y
compress-type=zst
log-level-console=info
log-level-file=detail

[transfer]
pg1-host=wal-src
pg1-host-user=postgres
pg1-path=/var/lib/postgresql/16/main
EOF
docker exec wal-repo chown pgbackrest:pgbackrest /etc/pgbackrest/pgbackrest.conf
docker exec wal-repo chmod 640 /etc/pgbackrest/pgbackrest.conf
```

Шифрование здесь задаётся только на repo-хосте (`repo1-cipher-*` в `[global]`):
db-хосты получают уже расшифрованные данные через remote-протокол.

### 10.4. Конфиг wal-src

```bash
docker exec -i wal-src tee /etc/pgbackrest/pgbackrest.conf >/dev/null <<'EOF'
[global]
repo1-host=wal-repo
repo1-host-user=pgbackrest
log-level-console=info
log-level-file=detail

[transfer]
pg1-path=/var/lib/postgresql/16/main
EOF
docker exec wal-src chown postgres:postgres /etc/pgbackrest/pgbackrest.conf
```

Параметры PostgreSQL те же, что в [п.3.2](#32-параметры-postgresql).

### 10.5. Конфиг wal-standby

Такой же, как на `wal-src` (п.10.4): `repo1-host=wal-repo`, `repo1-host-user=pgbackrest`.

### 10.6. Stanza и бэкап: только с repo-хоста

```bash
docker exec -u pgbackrest wal-repo pgbackrest --stanza=transfer stanza-create
docker exec -u postgres   wal-src  pgbackrest --stanza=transfer check
docker exec -u pgbackrest wal-repo pgbackrest --stanza=transfer --type=full backup
docker exec -u pgbackrest wal-repo pgbackrest --stanza=transfer info
```

Запуск `backup` на `wal-src` при удалённом репозитории завершится ошибкой
`backup command must be run on the repository host`.

### 10.7. Restore standby

Шаги [5.2–5.4](#52-каркас-кластера-debian-раскладка) без изменений.

### 10.8. Особенности схемы с repo-хостом

- **Поток №2 входит в защищённый контур.** `backup` и `stanza-create` идут
  с repo-хоста на источник, и без этого соединения бэкап не сделать. Если
  входящие соединения в защищённую зону запрещены, правило на межсетевом
  экране можно открывать только на окно бэкапа. Если это невозможно,
  используйте S3 (основная схема).
- **Доступ standby к репозиторию не read-only.** SSH-ключ даёт shell под
  владельцем репозитория. Проверка:

  ```bash
  docker exec -u postgres wal-standby ssh pgbackrest@wal-repo \
    'touch /var/lib/pgbackrest/archive/transfer/.probe && echo WRITE OK; rm -f /var/lib/pgbackrest/archive/transfer/.probe'
  # WRITE OK — standby может писать и удалять в репозитории
  ```

  Смягчить можно ограничением ключа в `authorized_keys`
  (`from="172.31.0.20",restrict,command="..."`) или переходом на TLS
  ([раздел 11](#11-альтернатива-b-repo-хост-с-tls-вместо-ssh)), но и там
  клиент в рамках своей stanza может писать.

---

## 11. Альтернатива B: repo-хост с TLS вместо SSH

pgBackRest (≥ 2.37) умеет работать без SSH: на принимающей стороне запускается
`pgbackrest server` (порт **8432/tcp**), клиенты подключаются по TLS с
взаимной проверкой сертификатов (mTLS).

| Поток | Клиент → сервер (`:8432`) | Сервер работает под |
|---|---|---|
| 1 `archive-push`, `check` | `wal-src` → `wal-repo` | `pgbackrest` |
| 2 `backup` | `wal-repo` → `wal-src` | `postgres` |
| 3 `restore`, `archive-get` | `wal-standby` → `wal-repo` | `pgbackrest` |

`pgbackrest server` нужен на `wal-repo` и `wal-src`, а `wal-standby` выступает только клиентом.

Раздел — вариант [альтернативы A](#10-альтернатива-a-отдельный-repo-хост-ssh):
он заменяет SSH-доверие (п.10.2) и блоки `*-host*` в конфигах п.10.3–10.5.
Остальные шаги (запуск repo-хоста 10.1, параметры PG 3.2, stanza и бэкап 10.6,
restore 10.7) те же. Если стенд
уже работает по SSH, достаточно переписать конфиги: stanza и бэкапы
остаются как есть.

### 11.1. Сертификаты (собственный CA)

Один сертификат на узел: `CN` и `SAN` равны имени хоста (`CN` клиента
сверяется с `tls-server-auth`, `SAN` сервера с именем, по которому к нему
подключаются). Флаги `serverAuth` и `clientAuth` ставим оба, потому что `wal-repo` и `wal-src`
выступают в обеих ролях.

Генерируем **на хосте**, чтобы ключ CA не попадал на узлы стенда:

```bash
cd wal-transfer && mkdir -p pki && cd pki      # pki/ в .gitignore

openssl req -x509 -newkey rsa:4096 -nodes -days 3650 \
  -keyout ca.key -out ca.crt -subj "/CN=pgbackrest-transfer-ca"

for h in wal-repo wal-src wal-standby; do
  printf 'subjectAltName=DNS:%s\nextendedKeyUsage=serverAuth,clientAuth\nkeyUsage=digitalSignature,keyEncipherment\n' "$h" > $h.ext
  openssl req -newkey rsa:2048 -nodes -keyout $h.key -out $h.csr -subj "/CN=$h"
  openssl x509 -req -in $h.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
    -days 825 -extfile $h.ext -out $h.crt
done

openssl verify -CAfile ca.crt wal-repo.crt wal-src.crt wal-standby.crt   # все: OK
```

Раскладка: на узел попадают только `ca.crt` и его собственные `crt`/`key`,
владелец совпадает с пользователем, под которым там работает pgBackRest:

```bash
put() { # $1 — узел, $2 — владелец
  docker exec $1 install -d -o $2 -g $2 -m 700 /etc/pgbackrest/cert
  for f in ca.crt $1.crt $1.key; do docker cp $f $1:/etc/pgbackrest/cert/; done
  docker exec $1 sh -c "chown $2:$2 /etc/pgbackrest/cert/*; chmod 600 /etc/pgbackrest/cert/$1.key"
}
put wal-repo    pgbackrest
put wal-src     postgres
put wal-standby postgres
```

### 11.2. wal-repo: сервер для потоков 1 и 3, клиент для потока 2

`/etc/pgbackrest/pgbackrest.conf`:

```ini
[global]
repo1-path=/var/lib/pgbackrest
repo1-retention-full=2
start-fast=y
compress-type=zst
log-level-console=info
log-level-file=detail

# TLS-сервер
tls-server-address=*
tls-server-ca-file=/etc/pgbackrest/cert/ca.crt
tls-server-cert-file=/etc/pgbackrest/cert/wal-repo.crt
tls-server-key-file=/etc/pgbackrest/cert/wal-repo.key
# <CN клиента>=<stanza[,stanza...]>
tls-server-auth=wal-src=transfer
tls-server-auth=wal-standby=transfer

[transfer]
pg1-host=wal-src
pg1-host-type=tls
pg1-host-ca-file=/etc/pgbackrest/cert/ca.crt
pg1-host-cert-file=/etc/pgbackrest/cert/wal-repo.crt
pg1-host-key-file=/etc/pgbackrest/cert/wal-repo.key
pg1-path=/var/lib/postgresql/16/main
```

### 11.3. wal-src: клиент для потока 1, сервер для потока 2

```ini
[global]
repo1-host=wal-repo
repo1-host-type=tls
repo1-host-ca-file=/etc/pgbackrest/cert/ca.crt
repo1-host-cert-file=/etc/pgbackrest/cert/wal-src.crt
repo1-host-key-file=/etc/pgbackrest/cert/wal-src.key
log-level-console=info
log-level-file=detail

# TLS-сервер: пускает только repo-хост
tls-server-address=*
tls-server-ca-file=/etc/pgbackrest/cert/ca.crt
tls-server-cert-file=/etc/pgbackrest/cert/wal-src.crt
tls-server-key-file=/etc/pgbackrest/cert/wal-src.key
tls-server-auth=wal-repo=transfer

[transfer]
pg1-path=/var/lib/postgresql/16/main
```

### 11.4. wal-standby: только клиент

```ini
[global]
repo1-host=wal-repo
repo1-host-type=tls
repo1-host-ca-file=/etc/pgbackrest/cert/ca.crt
repo1-host-cert-file=/etc/pgbackrest/cert/wal-standby.crt
repo1-host-key-file=/etc/pgbackrest/cert/wal-standby.key
log-level-console=info
log-level-file=detail

[transfer]
pg1-path=/var/lib/postgresql/16/main
```

Секций `tls-server-*` здесь нет: открытая сторона ничего не слушает.

### 11.5. systemd-юнит pgbackrest server (wal-repo и wal-src)

```bash
mkunit() { # $1 — узел, $2 — пользователь сервера
  docker exec -i $1 tee /etc/systemd/system/pgbackrest.service >/dev/null <<EOF
[Unit]
Description=pgBackRest Server
After=network.target

[Service]
Type=simple
User=$2
Restart=always
RestartSec=1
ExecStart=/usr/bin/pgbackrest server
ExecReload=/bin/kill -HUP \$MAINPID

[Install]
WantedBy=multi-user.target
EOF
  docker exec $1 systemctl daemon-reload
  docker exec $1 systemctl enable --now pgbackrest
}
mkunit wal-repo pgbackrest
mkunit wal-src  postgres

docker exec wal-repo ss -ltnp | grep 8432
docker exec wal-src  ss -ltnp | grep 8432
```

После правки `tls-server-*` (например, отзыва клиента) делаем
`systemctl reload pgbackrest`, сервер перечитает конфиг по `SIGHUP`.

### 11.6. Отключить SSH-доверие

Чтобы pgBackRest гарантированно не ходил по SSH, удаляем ключи из п.10.2:

```bash
docker exec -u pgbackrest wal-repo sh -c ': > ~/.ssh/authorized_keys'
docker exec -u postgres   wal-src  sh -c ': > ~/.ssh/authorized_keys'
```

### 11.7. Проверка

```bash
# TLS-рукопожатие и авторизация
docker exec -u postgres   wal-src     pgbackrest server-ping wal-repo
docker exec -u postgres   wal-standby pgbackrest server-ping wal-repo
docker exec -u pgbackrest wal-repo    pgbackrest server-ping wal-src

# Все три потока через TLS
docker exec -u postgres   wal-src     pgbackrest --stanza=transfer check                 # поток 1
docker exec -u pgbackrest wal-repo    pgbackrest --stanza=transfer --type=incr backup    # поток 2
docker exec -u postgres   wal-standby pgbackrest --stanza=transfer info                  # поток 3
```

Если stanza ещё не создана, выполните здесь п.10.6 (`stanza-create` → `check` → `backup`)
и п.10.7 без изменений.

Негативные проверки:

```bash
# Сертификат standby не пускают на источник (нет сетевого пути + нет записи в tls-server-auth)
docker exec -u postgres wal-standby pgbackrest server-ping wal-src          # ошибка: имя/адрес недоступен

# Клиент без сертификата нашего CA
docker exec wal-standby sh -c 'echo | openssl s_client -connect wal-repo:8432 2>&1 | grep -iE "alert|verify|error" | head -3'

# Отзыв клиента: убрать строку tls-server-auth=wal-standby=... на wal-repo
docker exec wal-repo systemctl reload pgbackrest
docker exec -u postgres wal-standby pgbackrest --stanza=transfer info       # ошибка доступа к stanza
```

### 11.8. Что даёт TLS по сравнению с SSH

| | SSH | TLS (`pgbackrest server`) |
|---|---|---|
| Shell на удалённом узле | да, под владельцем репо | нет |
| Ограничение по stanza | нет (только `command=` в `authorized_keys`) | `tls-server-auth=<cn>=<stanza>` |
| Отзыв клиента | убрать ключ из `authorized_keys` | убрать CN из `tls-server-auth` + `reload` |
| Read-only доступ standby | нет | **нет**: в своей stanza клиент может писать (`archive-push`) |
| Порт | 22 | 8432 |
| Поток №2 внутрь защищённого контура | есть | **остаётся** (`wal-repo → wal-src:8432`) |
| Срок действия | бессрочно | сроки сертификатов нужно отслеживать и перевыпускать |

Ограничения из [п.10.8](#108-особенности-схемы-с-repo-хостом) про read-only
доступ и поток №2 TLS не снимает, он только сужает поверхность атаки.

---

## 12. Траблшутинг

### S3 (основная схема)

| Симптом | Причина / что делать |
|---|---|
| `archive-push` не проходит, `pg_stat_archiver.failed_count` растёт | Stanza не создана (п.4), неверный ключ или нет прав. Лог: `/var/log/pgbackrest/transfer-archive-push-async.log` / `transfer-archive-push.log` на `wal-src` |
| `option 'repo1-s3-key' is not allowed on the command-line` | Ключи только в конфиге или в `PGBACKREST_REPO1_S3_KEY` и `PGBACKREST_REPO1_S3_KEY_SECRET` |
| `InvalidAccessKeyId` / `SignatureDoesNotMatch` | Неверный ключ или секрет в `pgbackrest.conf`, либо пользователь не создан (`mc admin user info`) |
| `AccessDenied` на `wal-src` | Нет политики `pgbr-rw` у `pgbr-src`, либо `repo1-path` не совпадает с префиксом в политике (`transfer/`) |
| `AccessDenied` на `wal-standby` при `restore`/`archive-get` | У `pgbr-standby` не прикреплена `pgbr-ro` или префикс не тот |
| `unable to verify certificate` / `certificate verify failed` | Не указан или не тот `repo1-storage-ca-file`, либо в `SAN` сертификата MinIO нет имени `wal-s3` |
| `NoSuchBucket` | Бакет не создан (`$M ls local`) или опечатка в `repo1-s3-bucket` |
| Запросы уходят на `pgbackrest.wal-s3` (DNS-ошибка) | Не задан `repo1-s3-uri-style=path` |
| `RequestTimeTooSkewed` | Расхождение часов между узлом и MinIO > 15 мин |
| `mc` из `up.sh` пишет `connection refused` | MinIO ещё перезапускается после bitnami-setup: подождать несколько секунд |

### Общее

| Симптом | Причина / что делать |
|---|---|
| `version mismatch` | Разные версии pgBackRest на узлах (п.1) |
| `restore` ругается `unable to restore while PostgreSQL is running` или `... directory is not empty` | Кластер на standby запущен или data-каталог не пустой (п.5.2), либо `--delta` |
| `pg_last_wal_replay_lsn()` на standby стоит на месте | Источник не закрывает сегменты или не архивирует: `archive_timeout`, `SELECT * FROM pg_stat_archiver` на `wal-src`. Лог standby: `/var/log/pgbackrest/transfer-archive-get.log` |
| `hot standby is not possible because ... max_connections = N is a lower setting than on the primary` | Поднять параметр на standby (п.5.2) |
| Мониторинг лага | на источнике `pg_stat_archiver.last_archived_wal`, на standby `pg_last_wal_replay_lsn()` и `now() - pg_last_xact_replay_timestamp()` |

### Repo-хост (альтернативы A/B)

| Симптом | Причина / что делать |
|---|---|
| `Host key verification failed` | Не выполнен `ssh-keyscan` (п.10.2) |
| `backup command must be run on the repository host` | `backup` запущен на `wal-src`, а нужно на `wal-repo` (п.10.6) |
| TLS: `unable to connect to 'wal-repo:8432'` | Не запущен `pgbackrest server` на целевом узле (п.11.5): `systemctl status pgbackrest`, `ss -ltn \| grep 8432` |
| TLS: `certificate verify failed` | Сертификат не нашим CA, истёк, или `SAN` не совпадает с именем хоста (п.11.1) |
| TLS: `access denied` / `... is not authorized for stanza` | `CN` клиента нет в `tls-server-auth` на сервере или stanza не та. После правки `systemctl reload pgbackrest` |
| TLS: `unable to open key file` / permission denied | Владелец `/etc/pgbackrest/cert/*` не совпадает с пользователем pgBackRest на узле (п.11.1) |

---

## 13. Очистка

```bash
cd wal-transfer
docker compose --profile repo-host down       # контейнеры + сети, тома остаются
docker compose --profile repo-host down -v    # + тома (данные кластеров, MinIO и repo-хоста)
rm -rf pki .env .s3-keys                      # сертификаты, root-креды MinIO и ключи pgBackRest
```
