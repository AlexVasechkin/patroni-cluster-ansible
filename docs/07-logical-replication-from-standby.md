# Логическая репликация со standby, который читает WAL только из архива

Продолжение [06-wal-transfer-secure-to-open.md](06-wal-transfer-secure-to-open.md).
Там `wal-standby` в незащищённом контуре разворачивается из бэкапа pgBackRest
и догоняет `wal-src`, читая WAL из S3 (`restore_command` → `archive-get`).
Здесь поверх этого standby настраиваем **логическую репликацию одной БД** на
`wal-final`: начальная копия через `pg_dump` по снимку слота, дальше подписка
на этот слот.

Ограничения, из которых выведена схема:

- **Сетевых потоков не добавляем.** Из незащищённого контура в защищённый
  соединений нет, `wal-standby` не может стримить WAL с `wal-src`, а
  `wal-final` не может подписаться на `wal-src`.
- **Промежуточных кластеров нет.** На `wal-final` живут БД с других серверов,
  его нельзя восстановить физически из S3, и отдельный кластер-посредник не
  входит в утверждённую схему.
- **БД большая** (порядка 1 ТБ), поэтому `pg_dump` + `pg_restore` занимают
  часы, вероятно сутки.

Итоговая схема: слот `sub_slot` на `wal-standby` → `pg_dump --snapshot` при
**остановленном replay** → `pg_restore` на `wal-final` → подписка на
`sub_slot` → возобновление replay. На время окна на `wal-src` держится
**страховочный слот `guard`**. Зачем он нужен, подробно в [разделе 1](#1-обоснование-зачем-нужен-guard-слот).

Альтернатива без `pg_dump` и паузы: подписка с `copy_data = true`, которая
сама копирует таблицы. Она описана в [разделе 8](#8-вариант-начальная-копия-через-copy_data--true),
guard-слот нужен и там.

---

## Оглавление

0. [Узлы и обозначения](#0-узлы-и-обозначения)
1. [Обоснование: зачем нужен guard-слот](#1-обоснование-зачем-нужен-guard-слот)
2. [Предварительные требования](#2-предварительные-требования)
3. [Пошаговая настройка](#3-пошаговая-настройка)
4. [Мониторинг](#4-мониторинг)
5. [Постоянная защита: скользящий guard](#5-постоянная-защита-скользящий-guard)
6. [Проверка на стенде](#6-проверка-на-стенде)
7. [Траблшутинг](#7-траблшутинг)
8. [Вариант: начальная копия через copy_data = true](#8-вариант-начальная-копия-через-copy_data--true)
9. [Очистка](#9-очистка)

---

## 0. Узлы и обозначения

| Узел          | Контур       | IP          | Роль в этой схеме                                              |
|---------------|--------------|-------------|----------------------------------------------------------------|
| `wal-src`     | защищённый   | 172.30.0.10 | primary: публикация `pub`, роли, слот `guard`                   |
| `wal-standby` | незащищённый | 172.31.0.20 | standby из S3: слот `sub_slot`, источник `pg_dump` и подписки  |
| `wal-final`   | незащищённый | 172.31.0.30 | приёмник: `pg_restore` + подписка `sub`                        |

| Имя        | Где           | Что                                                                 |
|------------|---------------|---------------------------------------------------------------------|
| `appdb`    | везде         | переносимая БД (подставьте свою)                                    |
| `pub`      | `wal-src`     | публикация, на standby приезжает через WAL                          |
| `guard`    | `wal-src`     | логический слот, который никто не читает: держит `catalog_xmin`     |
| `sub_slot` | `wal-standby` | рабочий логический слот (`pgoutput`), с него читает подписка        |
| `sub`      | `wal-final`   | подписка                                                            |
| `repl`     | роль          | `REPLICATION`, под ней подписка подключается к standby              |
| `dumper`   | роль          | `pg_read_all_data`, под ней `pg_dump` читает standby                |

Роли и публикацию создаём на `wal-src`: standby работает только на чтение и
получает их через WAL.

---

## 1. Обоснование: зачем нужен guard-слот

### 1.1. Что слоту нужно от системного каталога

Логическое декодирование превращает WAL в изменения строк. Для этого ему нужен
системный каталог (`pg_class`, `pg_attribute`, `pg_type` и т.д.) **в том виде,
каким он был в момент записи каждого изменения**: какие колонки были у
таблицы, какого типа, входит ли она в публикацию. Поэтому декодер читает
каталог через «исторический» снимок, и старые версии строк каталога должны
физически оставаться на диске, пока они могут понадобиться.

Эту границу задаёт `catalog_xmin` слота. Строки каталога, удалённые
транзакциями не старше `catalog_xmin`, удалять нельзя. `catalog_xmin` слота
двигается вперёд только когда потребитель подтверждает обработку изменений
(`confirmed_flush_lsn`) и декодер проходит очередную запись `running_xacts`.

### 1.2. Как это работает на primary и на обычной реплике

- **Слот на primary.** `catalog_xmin` всех слотов попадает в горизонт
  удаления для каталожных таблиц. VACUUM и on-access pruning просто не
  удаляют нужные слоту строки. Конфликтов нет.
- **Слот на standby со стримингом.** Primary про слот на standby не знает.
  Узнаёт он через `hot_standby_feedback = on`: walreceiver standby
  периодически отправляет primary свой `xmin` и `catalog_xmin` (включая
  `catalog_xmin` локальных слотов), и primary учитывает их, как свои. Чтобы
  это не терялось при разрывах, используют физический слот
  (`primary_slot_name`).

### 1.3. Почему у нас этого механизма нет

`wal-standby` получает WAL только через `restore_command` из S3. **Walreceiver
не запущен, обратного канала к primary нет**, и сделать его нельзя по
требованиям изоляции контуров. Поэтому:

- `hot_standby_feedback = on` на `wal-standby` ни на что не влияет: его
  некому и некуда отправлять;
- `wal-src` ничего не знает про `catalog_xmin` слота `sub_slot` и чистит
  каталог по своему горизонту.

### 1.4. Как слот на standby становится недействительным

Когда VACUUM или pruning на `wal-src` удаляют строки каталожной таблицы, в
WAL пишется запись очистки (prune/vacuum, удаление из индекса и т.п.) с
флагом «каталожная таблица» и `snapshotConflictHorizon`: самым новым `xmax`
среди удалённых строк.

Standby, проигрывая такую запись, проверяет свои логические слоты в той же
БД (для общих каталогов `pg_authid`, `pg_database` и т.п. — все слоты):

```
если  slot.catalog_xmin <= snapshotConflictHorizon  →  слот инвалидируется
```

Это происходит **сразу**, без ожидания: `max_standby_archive_delay` и
`max_standby_streaming_delay` откладывают только отмену запросов, на слоты
они не действуют. После этого в `pg_replication_slots` у слота
`conflicting = t`, в логе standby:

```
LOG:  invalidating obsolete replication slot "sub_slot"
DETAIL:  The slot conflicted with recovery.
```

а подписка получает:

```
ERROR:  can no longer get changes from replication slot "sub_slot"
DETAIL:  This slot has been invalidated because it was conflicting with recovery.
```

Инвалидированный слот не восстанавливается. Его нужно удалить, создать новый
и **заново сделать начальную копию**: для 1 ТБ это ещё сутки.

Каталог на primary меняется постоянно, даже без DDL:

| Источник                               | Какие каталоги                                |
|----------------------------------------|-----------------------------------------------|
| autoanalyze / `ANALYZE`                | `pg_statistic` (UPDATE → мёртвые версии)      |
| временные таблицы                      | `pg_class`, `pg_attribute`, `pg_type`, `pg_depend` |
| DDL, `GRANT`, `COMMENT`, функции, роли | соответствующие каталоги, `pg_authid` (общий) |

Мёртвые версии убирает autovacuum, а также on-access pruning при обычном
чтении страницы каталога. На загруженной базе такие записи в WAL идут
регулярно.

### 1.5. Почему пауза replay сама по себе не спасает

Пауза (`pg_wal_replay_pause()`) решает две задачи:

- `pg_dump` на standby не отменяется конфликтом восстановления;
- пока replay стоит, записи очистки не проигрываются, и слот не может
  инвалидироваться.

Но она только **переносит** риск на момент `pg_wal_replay_resume()`:

```
 время ─────────────────────────────────────────────────────────────────────▶

 wal-src:   [слот создан]  ... VACUUM pg_statistic ... DDL ... VACUUM pg_class ...
                 │                    (сутки работы, всё уходит в S3)
 standby:   replay ──■ пауза ───────────────────────────────────────■ resume ──▶
                     │ pg_dump ......... pg_restore .................│
                     │                                               │ replay догоняет сутки WAL
 sub_slot:   catalog_xmin = X (на момент создания)                   │ быстрее, чем подписка
                                                                     │ их декодирует и применяет
                                                                     ▼
                       первая же запись очистки с horizon >= X  →  слот мёртв
```

После resume standby начинает проигрывать накопленный за окно WAL. Replay
идёт заметно быстрее, чем слот декодирует изменения, а подписка их применяет и
подтверждает. `catalog_xmin` слота остаётся почти на месте, а в backlog
наверняка есть записи очистки каталога, сделанные **после** создания слота,
с горизонтом новее `X`. Результат: слот инвалидирован, сутки работы потеряны.

Подключение подписки до resume не помогает: подписка может подтверждать
только то, что standby уже проиграл, а replay всё равно уходит вперёд.

### 1.6. Как guard-слот снимает риск

`guard` — обычный логический слот на **`wal-src`**, который никто не читает.
На primary его `catalog_xmin` честно учитывается в горизонте удаления для
каталога (см. 1.2). Пока `guard` существует:

1. `wal-src` не удаляет строки каталога, удалённые транзакциями не старше
   `guard.catalog_xmin`;
2. значит, у любой записи очистки каталога в WAL
   `snapshotConflictHorizon < guard.catalog_xmin`;
3. `sub_slot` создаётся на standby **после** того, как standby проиграл точку
   создания `guard`. Его `catalog_xmin` берётся из более поздней записи
   `running_xacts`, а самая старая активная транзакция со временем не
   становится старше. Поэтому `guard.catalog_xmin <= sub_slot.catalog_xmin`;
4. из 2 и 3: `snapshotConflictHorizon < guard.catalog_xmin <= sub_slot.catalog_xmin`.
   Условие инвалидации `sub_slot.catalog_xmin <= horizon` не выполняется
   никогда, сколько бы WAL ни проиграл standby.

По сути `guard` — это ручная замена `hot_standby_feedback` для каталога,
которая работает без обратного канала: primary держит каталог «на всякий
случай» для слота, о котором не знает.

> **Порядок важен.** Если создать `sub_slot` раньше, чем standby проиграет
> создание `guard`, `sub_slot` может получить `catalog_xmin` старше, чем у
> `guard`, и пункт 3 не выполнится. Поэтому в шаге 3.4 явно ждём, пока
> `pg_last_wal_replay_lsn()` на standby пройдёт LSN создания `guard`.

### 1.7. Цена guard-слота

| Что                         | Насколько серьёзно |
|-----------------------------|--------------------|
| **WAL на `wal-src`.** Слот держит `restart_lsn`, поэтому весь WAL за окно остаётся в `pg_wal` на primary (в архив он уходит как обычно). | Главная цена. Объём = скорость генерации WAL × длительность окна. Нужен запас диска, см. 2.1 |
| **Раздувание каталога на `wal-src`.** VACUUM каталога за окно почти ничего не чистит. | Небольшая: каталоги маленькие, после снятия `guard` следующий autovacuum всё уберёт |
| Пользовательские таблицы | Не затрагиваются: логический слот держит только `catalog_xmin`, а не `xmin` |
| Новые сетевые потоки | Нет |

Защита от переполнения диска на primary — `max_slot_wal_keep_size`. При
превышении лимита `guard` инвалидируется (`wal_status = lost`), перестаёт
держать WAL и `catalog_xmin`. **Primary в безопасности, но с этого момента
`sub_slot` снова не защищён** (см. мониторинг, п.4).

### 1.8. Рассмотренные и отклонённые варианты

| Вариант | Почему не подходит |
|---|---|
| `hot_standby_feedback = on` на standby | Без walreceiver ничего не делает (1.3) |
| Стриминг `wal-standby` ← `wal-src` + физический слот | Нужен поток из открытого контура в защищённый |
| Подписка `wal-final` → `wal-src` | То же |
| Физическое восстановление `wal-final` до LSN слота | На `wal-final` живут другие БД |
| Промежуточный кластер (физическая копия + каскадная логическая репликация) | Не входит в утверждённую схему |
| `copy_data = true` прямо со standby **без guard** | Каждая таблица создаёт свой слот на standby, и он часами не читается, пока идёт `COPY`. Слоты таблиц инвалидируются, синхронизация больших таблиц ломается. С guard вариант рабочий, см. [раздел 8](#8-вариант-начальная-копия-через-copy_data--true) |
| `pg_dump` без паузы | Многочасовой `pg_dump` отменяют конфликты восстановления. Без `guard` слот за это время почти наверняка инвалидируется |
| Пауза без `guard` | Риск переносится на resume (1.5) |

---

## 2. Предварительные требования

### 2.1. Диск на `wal-src` под WAL окна

Скорость генерации WAL (замерить в рабочее время, интервал — час):

```bash
docker exec -u postgres wal-src psql -XAt -c "SELECT pg_current_wal_lsn()"            # → LSN1
# через час
docker exec -u postgres wal-src psql -XAt -c "SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), '<LSN1>'))"
```

Нужный запас ≈ (WAL в час) × (длительность `pg_dump` + `pg_restore` + догон)
с коэффициентом 1.5. Если столько места нет, окно нужно сокращать (больше `-j`)
или освобождать диск. Предохранитель:

```bash
docker exec -u postgres wal-src psql -c "ALTER SYSTEM SET max_slot_wal_keep_size = '<лимит, напр. 500GB>'"
docker exec -u postgres wal-src psql -c "SELECT pg_reload_conf()"
```

### 2.2. Таблицы без replica identity на `wal-src`

После `CREATE PUBLICATION ... FOR ALL TABLES` UPDATE и DELETE **на primary**
падают для таблиц без первичного ключа и без `REPLICA IDENTITY`:

```
ERROR:  cannot update table "t" because it does not have a replica identity and publishes updates
```

Проверить **до** создания публикации:

```bash
docker exec -u postgres wal-src psql -X -d appdb -c "
SELECT c.oid::regclass
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r','p')
  AND n.nspname NOT IN ('pg_catalog','information_schema')
  AND n.nspname NOT LIKE 'pg_toast%'
  AND c.relreplident = 'd'
  AND NOT EXISTS (SELECT 1 FROM pg_index i WHERE i.indrelid = c.oid AND i.indisprimary)"
```

Для каждой найденной таблицы: добавить PK, либо `REPLICA IDENTITY USING INDEX <уникальный NOT NULL индекс>`,
либо `REPLICA IDENTITY FULL` (дорого на приёмнике), либо исключить её из
публикации (`FOR TABLE ...` вместо `FOR ALL TABLES`).

### 2.3. Параметры

| Узел          | Параметр                      | Значение          | Применение | Зачем |
|---------------|-------------------------------|-------------------|------------|-------|
| `wal-src`     | `wal_level`                   | `logical`         | restart    | Декодирование на standby проверяет `wal_level` primary (по WAL) |
| `wal-src`     | `max_replication_slots`       | ≥ 1 свободный     | restart    | Под `guard` |
| `wal-standby` | `wal_level`                   | `logical`         | restart    | Декодирование проверяет и локальный `wal_level` |
| `wal-standby` | `max_replication_slots`, `max_wal_senders` | ≥ 1 свободный | restart | Слот и walsender для подписки |
| `wal-standby` | `listen_addresses`            | `'*'`             | restart    | `wal-final` подключается по сети |
| `wal-standby` | `max_standby_archive_delay`   | `-1` на время окна | reload    | Вторая линия защиты `pg_dump`, если пауза слетит (рестарт) |
| `wal-standby` | `hot_standby_feedback`        | не важно          | —          | Без walreceiver не работает (1.3) |
| `wal-final`   | `max_logical_replication_workers`, `max_worker_processes` | с запасом под подписку | restart | Apply worker |

> В разделе 3.2 инструкции 06 на `wal-src` выставляется `wal_level = 'replica'`.
> Для этой схемы его нужно поднять до `logical`.

> `ALTER SYSTEM` на `wal-standby` пишет в `postgresql.auto.conf` в каталоге
> данных. Повторный `pgbackrest restore` этот файл перезапишет, и параметры
> придётся выставить заново.

---

## 3. Пошаговая настройка

### 3.1. `wal-src`: `wal_level = logical`

```bash
docker exec -u postgres wal-src psql -c "ALTER SYSTEM SET wal_level = 'logical'"
docker exec wal-src systemctl restart postgresql@16-main
docker exec -u postgres wal-src psql -XAt -c "SHOW wal_level"        # logical
```

### 3.2. `wal-src`: роли и публикация

```bash
docker exec -u postgres wal-src psql -X -d appdb <<'SQL'
CREATE ROLE repl   LOGIN REPLICATION PASSWORD '<REPL_PW>';
CREATE ROLE dumper LOGIN PASSWORD '<DUMPER_PW>';
GRANT pg_read_all_data TO dumper;
CREATE PUBLICATION pub FOR ALL TABLES;           -- или FOR TABLE ..., см. 2.2
SQL
```

> Публикация должна существовать **до** создания `sub_slot`. Декодер ищет её
> по историческому снимку каталога. Если её там нет, подписка падает с
> `publication "pub" does not exist`, даже если публикацию создали позже.

> `pg_read_all_data` не даёт чтения больших объектов (`pg_largeobject`). Если
> они есть в `appdb`, `pg_dump` нужно запускать под суперпользователем.

### 3.3. `wal-src`: guard-слот

```bash
docker exec -u postgres wal-src psql -X -d appdb -c "SELECT * FROM pg_create_logical_replication_slot('guard', 'pgoutput')"
docker exec -u postgres wal-src psql -XAt -c "SELECT pg_current_wal_lsn()"           # → GUARD_LSN, записать
docker exec -u postgres wal-src psql -X -c "SELECT pg_log_standby_snapshot()" -c "SELECT pg_switch_wal()"
```

`guard` никто не читает, и читать его не нужно: функции
`pg_logical_slot_get_changes` с `pgoutput` без параметров публикации всё равно
не работают. Важны только его `catalog_xmin` и `restart_lsn`.

### 3.4. `wal-standby`: подготовка

Параметры (если ещё не выставлены):

```bash
docker exec -u postgres wal-standby psql -c "ALTER SYSTEM SET wal_level = 'logical'"
docker exec -u postgres wal-standby psql -c "ALTER SYSTEM SET listen_addresses = '*'"
docker exec -u postgres wal-standby psql -c "ALTER SYSTEM SET max_standby_archive_delay = -1"
docker exec wal-standby systemctl restart postgresql@16-main
```

`pg_hba.conf` — локальный файл standby, через WAL он не приходит. Для
логической репликации в нём указывается **имя БД**, а не `replication`:

```bash
docker exec wal-standby bash -c 'cat >> /etc/postgresql/16/main/pg_hba.conf <<EOF
host  appdb  repl    172.31.0.30/32  scram-sha-256
host  appdb  dumper  172.31.0.30/32  scram-sha-256
EOF'
docker exec -u postgres wal-standby psql -c "SELECT pg_reload_conf()"
```

Дождаться, пока standby проиграет создание `guard` (см. порядок в 1.6), а
публикация и роли станут видны:

```bash
docker exec -u postgres wal-standby psql -XAt -d appdb -c "
SELECT pg_last_wal_replay_lsn() >= '<GUARD_LSN>'::pg_lsn AS guard_replayed,
       EXISTS (SELECT 1 FROM pg_publication WHERE pubname = 'pub') AS pub_visible,
       EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'repl') AS repl_visible"
```

**Ожидание:** `t|t|t`. Если `f`, подождите `archive_timeout` + ~5 с (или
`SELECT pg_switch_wal()` на `wal-src`).

### 3.5. `wal-standby`: `sub_slot` с экспортом снимка (сессия A)

Запускайте в `tmux`/`screen` на хосте: обрыв терминала убьёт сессию и вместе с
ней снимок.

```bash
docker exec -it -u postgres wal-standby psql -X "dbname=appdb replication=database"
```

```
appdb=# CREATE_REPLICATION_SLOT sub_slot LOGICAL pgoutput (SNAPSHOT 'export');
 slot_name | consistent_point |    snapshot_name    | output_plugin
-----------+------------------+---------------------+---------------
 sub_slot  | 0/5A000060       | 00000003-00000002-1 | pgoutput
```

Записать `snapshot_name`. **Больше в этой сессии ничего не выполнять и не
закрывать её до конца `pg_dump`:** снимок живёт, пока сессия открыта и не
получила следующую команду.

Если команда висит: standby ждёт запись `running_xacts` от primary, а у нас
она приходит только через архив. Подтолкнуть (в другом терминале, при
необходимости несколько раз):

```bash
docker exec -u postgres wal-src psql -X -c "SELECT pg_log_standby_snapshot()" -c "SELECT pg_switch_wal()"
```

Перед `pg_dump` убедиться, что снимок жив и `pg_dump` попадёт в нужный
экземпляр:

```bash
# файл снимка на standby (имя должно совпасть с snapshot_name)
docker exec wal-standby ls -l /var/lib/postgresql/16/main/pg_snapshots/
# сессия A жива: walsender в БД appdb
docker exec -u postgres wal-standby psql -X -c "SELECT pid, backend_type, datname, state, backend_xmin
  FROM pg_stat_activity WHERE backend_type = 'walsender'"
# пробный импорт по тому же адресу, что у pg_dump
docker exec -u postgres wal-final psql -h 172.31.0.20 -U dumper -d appdb -X \
  -c "BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY" \
  -c "SET TRANSACTION SNAPSHOT '<snapshot_name>'" \
  -c "SELECT pg_is_in_recovery(), inet_server_addr(), inet_server_port()" -c "COMMIT"
```

> Сессию A может молча убить конфликт восстановления: она держит снимок, и
> если `max_standby_archive_delay` не `-1`, через 30 с standby её завершает.
> psql об этом не сообщит, пока в нём ничего не выполнять.

> Пока слот ждёт, replay продолжается, а сессия держит снимок. Без
> `max_standby_archive_delay = -1` (3.4) создание отменится через 30 с с
> `canceling statement due to conflict with recovery`. Пауза replay здесь не
> поможет: слоту нужна запись `running_xacts`, а она приходит только через replay.

### 3.6. `wal-standby`: пауза replay (сессия B)

**Когда:** сразу после 3.5, до `pg_dump`. Снимается в 3.10, после создания подписки.

**Зачем:**

- `pg_dump` не отменяется конфликтами восстановления. Без паузы replay
  записей очистки обычных таблиц конфликтует со снимком `pg_dump`. С
  `max_standby_archive_delay = -1` replay ждёт `pg_dump`, без `-1` дамп отменят.
- Сессия A не будет убита конфликтом до старта `pg_dump` (`invalid snapshot identifier`, см. 7).
- Это вторая линия защиты `sub_slot`: пока replay стоит, слот не может
  инвалидироваться даже без guard. Основная защита — guard (1.6): без паузы
  replay обгоняет декодирование уже во время окна, а не только после resume.
- Пока replay стоит, `sub_slot` не накапливает WAL в `pg_wal` на standby.

**Если шаг пропущен**, а `pg_dump` уже успешно завершился, повторять ничего не
нужно. Снимок гарантирует консистентность дампа независимо от replay, а отмена
из-за конфликта завершила бы `pg_dump` с ошибкой, а не тихим неполным дампом.
Проверьте:

1. `pg_dump` завершился с кодом 0, `pg_restore -l` читает дамп;
2. на standby `sub_slot` в состоянии `conflicting = f`;
3. на `wal-src` guard жив: `wal_status` не `lost`;
4. место на standby: `sub_slot` держит в `pg_wal` весь WAL с момента
   создания, пока не подключится подписка:
   `du -sh /var/lib/postgresql/16/main/pg_wal`.

Если всё в порядке, продолжайте с 3.8/3.9. Шаг 3.10 (`pg_wal_replay_resume`)
в этом случае ничего не делает.

```bash
docker exec -u postgres wal-standby psql -XAt -c "SELECT pg_wal_replay_pause()"
docker exec -u postgres wal-standby psql -XAt -c "SELECT pg_get_wal_replay_pause_state()"     # paused
```

`pause requested` значит, что пауза встанет на следующей записи WAL, то есть
не позже чем через `archive_timeout`.

> Пауза **не переживает рестарт** standby. Если он перезапустится, replay
> продолжится сам. `sub_slot` при этом защищён `guard`-ом, а запросы
> `pg_dump` — `max_standby_archive_delay = -1`.

### 3.7. `wal-final`: `pg_dump` со снимком

`pg_dump` запускаем на `wal-final` по сети к `wal-standby`. Так дамп сразу
оказывается там, где будет `pg_restore`, и не нужно места под 1 ТБ на standby.

```bash
docker exec -u postgres wal-final bash -c '
umask 077
cat >> ~/.pgpass <<EOF
172.31.0.20:5432:appdb:dumper:<DUMPER_PW>
172.31.0.20:5432:appdb:repl:<REPL_PW>
EOF'

docker exec -u postgres wal-final pg_dump -h 172.31.0.20 -U dumper -d appdb \
    --snapshot='<snapshot_name>' -Fd -j 8 \
    --no-publications --no-subscriptions \
    -f /var/tmp/appdb.dump
```

- `--snapshot` вместе с `-j` работает: каждый воркер импортирует тот же снимок.
- `--no-publications`/`--no-subscriptions`: `pub` на `wal-final` не нужна.
- Подключение должно идти **именно к `wal-standby`**: идентификатор снимка
  действует только в том экземпляре, где создан.

После успешного завершения `pg_dump` закройте сессию A (`\q`). Снимок больше
не нужен, `sub_slot` остаётся.

### 3.8. `wal-final`: `pg_restore`

Роли-владельцы объектов должны существовать на `wal-final` (список: `\du` на
standby). Либо восстанавливайте с `--no-owner --no-privileges` и раздайте
права отдельно.

```bash
docker exec -u postgres wal-final createdb appdb
docker exec -u postgres wal-final pg_restore -d appdb -j 8 /var/tmp/appdb.dump
```

### 3.9. `wal-final`: подписка на готовый слот

```bash
docker exec -u postgres wal-final psql -X -d appdb -c "
CREATE SUBSCRIPTION sub
  CONNECTION 'host=172.31.0.20 port=5432 dbname=appdb user=repl'
  PUBLICATION pub
  WITH (create_slot = false, slot_name = 'sub_slot', copy_data = false)"
```

- Пароль берётся из `~/.pgpass` пользователя `postgres` на `wal-final` и не
  попадает в `pg_subscription.subconninfo`.
- `copy_data = false`: данные уже залиты дампом.
- `pg_replication_origin_advance` не нужен: слот начнёт отдавать изменения с
  `consistent_point`, то есть ровно с точки снимка дампа. Ни пропусков, ни
  дублей.

Проверка (replay ещё на паузе, поэтому изменений пока нет):

```bash
docker exec -u postgres wal-final   psql -X -d appdb -c "SELECT subname, pid, received_lsn, latest_end_lsn FROM pg_stat_subscription"
docker exec -u postgres wal-standby psql -X -c "SELECT slot_name, active, active_pid, conflicting FROM pg_replication_slots"
```

**Ожидание:** у `sub` есть `pid`, `sub_slot` в состоянии `active = t`, `conflicting = f`.

### 3.10. `wal-standby`: resume

Сначала убедиться, что сессия A закрыта (3.7). Иначе её снимок вместе с
`max_standby_archive_delay = -1` остановит replay бесконечно, даже после resume:

```bash
docker exec -u postgres wal-standby psql -X -c "
SELECT pid, state, backend_xmin, left(query, 60) FROM pg_stat_activity
WHERE backend_type = 'walsender' AND state LIKE 'idle in transaction%'"     # должно быть пусто
```

```bash
docker exec -u postgres wal-standby psql -XAt -c "SELECT pg_wal_replay_resume()"
docker exec -u postgres wal-standby psql -c "ALTER SYSTEM RESET max_standby_archive_delay"
docker exec -u postgres wal-standby psql -c "SELECT pg_reload_conf()"
```

Дальше standby догоняет архив, подписка догоняет standby. Следите за
мониторингом (п.4).

#### Проверки после запуска подписки

**1. `wal-standby`: replay идёт, а не стоит.** Выполнить дважды с интервалом 60 с.

```bash
docker exec -u postgres wal-standby psql -X -c "
SELECT pg_get_wal_replay_pause_state()            AS pause_state,
       current_setting('max_standby_archive_delay') AS archive_delay,
       pg_last_wal_replay_lsn()                    AS replay_lsn,
       now() - pg_last_xact_replay_timestamp()     AS replay_delay,
       (SELECT wait_event FROM pg_stat_activity WHERE backend_type = 'startup') AS startup_wait"
```

| `startup_wait` | Значит |
|---|---|
| пусто, I/O-ожидания, `RestoreCommand` | Норма: replay идёт, `RestoreCommand` — выборка сегмента из S3 |
| `RecoveryPause` | Не снята пауза: `pg_wal_replay_resume()` |
| `RecoveryConflictSnapshot` / `RecoveryConflictTablespace` / `Lock` | Replay ждёт запрос на standby. Найти по запросу 3 и завершить; `archive_delay` должен быть `30s`, а не `-1` |
| `RecoveryRetrieveRetryInterval` | Следующего сегмента нет в S3: проверить архивирование на `wal-src` (запрос 5) |

Скорость догона и оставшееся время (подставить два замера `replay_lsn` и текущий LSN `wal-src` из запроса 5):

```sql
SELECT pg_size_pretty(pg_wal_lsn_diff('<replay_lsn_2>', '<replay_lsn_1>'))  AS per_minute,
       pg_size_pretty(pg_wal_lsn_diff('<src_lsn>', '<replay_lsn_2>'))       AS remaining,
       round(pg_wal_lsn_diff('<src_lsn>', '<replay_lsn_2>')
             / nullif(pg_wal_lsn_diff('<replay_lsn_2>', '<replay_lsn_1>'), 0) / 60, 1) AS hours_left;
```

Если упирается в `RestoreCommand`, ускорит асинхронный `archive-get` в
`pgbackrest.conf` на standby: `archive-async=y`, `spool-path=/var/spool/pgbackrest`,
`process-max=4`, `archive-get-queue-max=2GiB`. Рестарт PostgreSQL не нужен.

**2. `wal-standby`: слот жив, его читает подписка, и он идёт вслед за replay.**

```bash
docker exec -u postgres wal-standby psql -X -c "
SELECT slot_name, temporary, active, active_pid, conflicting, wal_status, catalog_xmin,
       confirmed_flush_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_last_wal_replay_lsn(), confirmed_flush_lsn)) AS decode_lag,
       pg_size_pretty(pg_wal_lsn_diff(pg_last_wal_replay_lsn(), restart_lsn))         AS held_on_standby
FROM pg_replication_slots ORDER BY slot_name"
```

Норма: `temporary = f`, `active = t`, `conflicting = f`, `confirmed_flush_lsn`
растёт между замерами, `decode_lag` не растёт постоянно.

**3. `wal-standby`: никто не держит снимок и не тормозит replay.**

```bash
docker exec -u postgres wal-standby psql -X -c "
SELECT pid, backend_type, usename, application_name, state, xact_start, backend_xmin, left(query, 60)
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL OR state LIKE 'idle in transaction%'"
```

Норма: только эта же сессия. Walsender `idle in transaction` с
`CREATE_REPLICATION_SLOT` — незакрытая сессия A (см. 7).

**4. `wal-final`: подписка работает без ошибок.**

```bash
docker exec -u postgres wal-final psql -X -d appdb -c "
SELECT subname, pid, received_lsn, latest_end_lsn, latest_end_time, now() - latest_end_time AS since_feedback
FROM pg_stat_subscription" -c "
SELECT subname, apply_error_count, sync_error_count, stats_reset FROM pg_stat_subscription_stats"
docker exec wal-final grep -iE 'logical replication|ERROR' /var/log/postgresql/postgresql-16-main.log | tail -20
```

Норма: у подписки есть `pid`, `received_lsn` растёт, `apply_error_count = 0`.

**5. `wal-src`: архивирование и цена guard.**

```bash
docker exec -u postgres wal-src psql -X -c "
SELECT pg_current_wal_lsn() AS src_lsn,
       pg_walfile_name(pg_current_wal_lsn()) AS current_wal,
       last_archived_wal, last_archived_time, failed_count, last_failed_wal, last_failed_time
FROM pg_stat_archiver" -c "
SELECT slot_name, wal_status, catalog_xmin,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained,
       pg_size_pretty(safe_wal_size) AS safe_wal_size
FROM pg_replication_slots WHERE slot_name = 'guard'"
docker exec wal-src df -h /var/lib/postgresql
```

Норма: `last_archived_wal` отстаёт от `current_wal` на 1–2 сегмента,
`failed_count` не растёт, guard `reserved`/`extended`, место на диске есть.
Цикл `pg_switch_wal` (3.5, 8.5) к этому моменту должен быть остановлен: он
добавляет почти пустые 16-МБ сегменты, которые guard держит на диске.

### 3.11. Снятие `guard`

Когда выполнены **все** условия:

- начальная копия завершена: `pg_restore` закончен (или в варианте 8 все таблицы в статусе `r`, слотов `pg_*_sync_*` на standby нет);
- standby догнал архив: `now() - pg_last_xact_replay_timestamp()` порядка `archive_timeout`;
- подписка догнала standby: `confirmed_flush_lsn` слота `sub_slot` близок к `pg_last_wal_replay_lsn()` и держится так несколько минут под обычной нагрузкой;
- `catalog_xmin` слота `sub_slot` ушёл вперёд от `guard.catalog_xmin` и близок к `xmin` из `pg_current_snapshot()` на `wal-src` (разница — порядка транзакций за `archive_timeout`),

#### Проверки перед снятием guard

Выполнить подряд, затем повторить через 5–10 минут: значения должны держаться.

**1. `wal-src`: текущая позиция, граница xmin и guard.**

```bash
docker exec -u postgres wal-src psql -X -d appdb -c "
SELECT pg_current_wal_lsn()                       AS src_lsn,
       pg_snapshot_xmin(pg_current_snapshot())    AS primary_xmin,
       s.catalog_xmin                             AS guard_catalog_xmin,
       s.wal_status                               AS guard_wal_status
FROM pg_replication_slots s WHERE s.slot_name = 'guard'"
```

**2. `wal-standby`: replay, слот и остатки начальной копии.**

```bash
docker exec -u postgres wal-standby psql -X -c "
SELECT pg_last_wal_replay_lsn()                AS replay_lsn,
       now() - pg_last_xact_replay_timestamp() AS replay_delay,
       s.slot_name, s.active, s.conflicting, s.catalog_xmin AS slot_catalog_xmin,
       pg_size_pretty(pg_wal_lsn_diff(pg_last_wal_replay_lsn(), s.confirmed_flush_lsn)) AS decode_lag
FROM pg_replication_slots s ORDER BY s.slot_name"
```

В варианте 8 дополнительно на `wal-final`:

```bash
docker exec -u postgres wal-final psql -XAt -d appdb -c "
SELECT count(*) FILTER (WHERE srsubstate <> 'r') AS not_ready FROM pg_subscription_rel"
```

**3. Сводка.** Подставить значения из 1 и 2 (на любом узле):

```sql
SELECT pg_size_pretty(pg_wal_lsn_diff('<src_lsn>', '<replay_lsn>'))   AS standby_lag,
       '<slot_catalog_xmin>'::text::bigint - '<guard_catalog_xmin>'::text::bigint AS slot_ahead_of_guard,
       '<primary_xmin>'::text::bigint      - '<slot_catalog_xmin>'::text::bigint  AS slot_behind_primary;
```

Снимать guard можно, только если выполнены **все** условия:

| Проверка | Условие |
|---|---|
| Начальная копия | `pg_restore` завершён; в варианте 8 `not_ready = 0` и нет слотов `pg_*_sync_*` |
| `standby_lag` | 1–2 сегмента (≤ 32–48 МБ) |
| `replay_delay` | порядка `archive_timeout` (при низкой нагрузке может быть больше: это время последней транзакции) |
| `decode_lag` | порядка одного сегмента или меньше, не растёт |
| `conflicting` | `f` у всех слотов |
| `slot_ahead_of_guard` | заметно > 0 и растёт между замерами: слот сам двигает `catalog_xmin` |
| `slot_behind_primary` | небольшое и не растёт: число транзакций на `wal-src` примерно за `archive_timeout` |
| guard `wal_status` | не `lost` (если `lost`, защиты уже нет, снимать всё равно) |

Если хоть одно условие не выполнено, ждать и повторять проверки. Снятие
guard раньше времени (1.5) может инвалидировать слот, и тогда начальную копию
придётся делать заново.

После снятия первые час-два следить за `conflicting` на standby (проверка 2
после запуска подписки): в это время autovacuum на `wal-src` дочищает
каталог, накопленный за окно.

Затем выберите один из двух вариантов:

- **Снять `guard`.** После этого остаётся фоновый риск из 1.4: если подписка
  надолго отстанет от replay (авария на `wal-final`, долгая блокировка), слот
  может инвалидироваться.
  ```bash
  docker exec -u postgres wal-src psql -X -d appdb -c "SELECT pg_drop_replication_slot('guard')"
  docker exec -u postgres wal-src psql -X -c "CHECKPOINT"     # удержанный WAL освободится
  docker exec wal-src df -h /var/lib/postgresql
  ```
- **Оставить `guard` скользящим** (рекомендуется для постоянной работы): п.5.

---

## 4. Мониторинг

`wal-standby`: слот жив и не отстаёт от replay.

```sql
SELECT slot_name, active, conflicting, wal_status, catalog_xmin, confirmed_flush_lsn,
       pg_last_wal_replay_lsn() AS replay_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_last_wal_replay_lsn(), confirmed_flush_lsn)) AS decode_lag,
       now() - pg_last_xact_replay_timestamp() AS replay_delay
FROM pg_replication_slots;
```

`wal-src`: что держит `guard`.

```sql
SELECT slot_name, catalog_xmin, wal_status, pg_size_pretty(safe_wal_size) AS safe_wal_size,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots WHERE slot_name = 'guard';
```

`wal-final`: подписка.

```sql
SELECT subname, pid, received_lsn, latest_end_lsn, latest_end_time FROM pg_stat_subscription;
SELECT * FROM pg_stat_subscription_stats;      -- apply_error_count
```

Инварианты, за которыми нужно следить, пока действует защита:

| Проверка | Норма | Если нарушена |
|---|---|---|
| `sub_slot.conflicting` | `f` | Слот мёртв, начинать с шага 3.3 |
| `guard.wal_status` | `reserved` / `extended` | `unreserved` — близко к `max_slot_wal_keep_size`; `lost` — защиты больше нет |
| `guard.catalog_xmin <= sub_slot.catalog_xmin` (сравнивать как числа) | да | Нарушен порядок 1.6 (или guard ушёл вперёд при скольжении, п.5) |
| `retained` на `wal-src` | в пределах запаса из 2.1 | Сокращать окно или снимать `guard` с пониманием риска |

---

## 5. Постоянная защита: скользящий guard

После начальной загрузки `guard` можно не удалять, а держать отстающим от
текущего WAL на фиксированное время N. Тогда он продолжает защищать `sub_slot`
и при эксплуатации.

**Условие защиты:** суммарное отставание (доставка WAL через архив + replay на
standby + декодирование и применение подпиской) меньше N. Тогда к моменту,
когда standby проигрывает запись очистки, `sub_slot.catalog_xmin` всё ещё не
старше `guard.catalog_xmin` на момент её записи, и конфликта нет.

**Цена:** на `wal-src` постоянно хранится ≈ N часов WAL.

Журнал LSN храним в БД `postgres`, а **не** в `appdb`: таблица в `appdb`
попала бы в `FOR ALL TABLES` и в репликацию.

```bash
docker exec -u postgres wal-src psql -X -d postgres -c "
CREATE TABLE guard_lsn_log (ts timestamptz PRIMARY KEY DEFAULT now(), lsn pg_lsn NOT NULL)"
```

Скрипт для cron на `wal-src` (раз в 5 минут), N = 6 часов:

```bash
#!/bin/bash
set -euo pipefail
psql -XAtq -d postgres -c "INSERT INTO guard_lsn_log(lsn) VALUES (pg_current_wal_lsn());
                           DELETE FROM guard_lsn_log WHERE ts < now() - interval '2 days'"
LSN=$(psql -XAt -d postgres -c "SELECT max(lsn) FROM guard_lsn_log WHERE ts < now() - interval '6 hours'")
[ -n "$LSN" ] || exit 0
# advance слота назад запрещён — двигаем только вперёд
psql -XAtq -d appdb -c "SELECT pg_replication_slot_advance('guard', '$LSN')
                        FROM pg_replication_slots
                        WHERE slot_name = 'guard' AND confirmed_flush_lsn < '$LSN'"
```

`pg_replication_slot_advance` для логического слота вызывается из той же БД, в
которой создан слот (`appdb`). Продвижение прочитает WAL за 5 минут без
вызова output-плагина, нагрузка небольшая.

N выбирайте с запасом относительно худшего ожидаемого отставания: обслуживание
`wal-final`, сбои S3, долгие транзакции на приёмнике. Если отставание
подписки приближается к N, это повод для алерта.

---

## 6. Проверка на стенде

Перед продом стоит проверить само обоснование, без `pg_dump`. Достаточно
слота без потребителя, паузы и генерации мусора в каталоге. Ниже сценарий с
ожидаемыми результатами.

Генератор мусора в каталоге `appdb` на `wal-src`:

```bash
docker exec -u postgres wal-src bash -c '
for i in $(seq 1 200); do psql -XAtq -d appdb -c "CREATE TEMP TABLE t(x int); DROP TABLE t;"; done
psql -Xq -d appdb -c "ANALYZE" -c "VACUUM pg_class, pg_attribute, pg_type, pg_depend, pg_statistic"
psql -Xq -c "SELECT pg_switch_wal()"'
```

**Тест A: без `guard`.**

1. Шаги 3.1–3.2, `guard` не создаём.
2. На standby: `SELECT pg_create_logical_replication_slot('test_slot', 'pgoutput');` (с подталкиванием из 3.5).
3. `SELECT pg_wal_replay_pause();` на standby.
4. Генератор мусора на `wal-src`, подождать `archive_timeout`.
5. `SELECT pg_wal_replay_resume();` на standby, подождать догона.

**Ожидание:** `test_slot` получил `conflicting = t`, в логе standby
`invalidating obsolete replication slot "test_slot"`.

**Тест B: с `guard`.** То же, но перед шагом 2 выполнить шаг 3.3 и проверку
`guard_replayed` из 3.4.

**Ожидание:** `test_slot.conflicting = f`. На `wal-src` `VACUUM VERBOSE pg_class`
показывает, что мёртвые версии не удаляются (`... dead row versions cannot be removed yet`).

Затем: `pg_drop_replication_slot('test_slot')` на standby,
`pg_drop_replication_slot('guard')` на `wal-src`.

---

## 7. Траблшутинг

| Симптом | Причина / что делать |
|---|---|
| `logical decoding on standby requires wal_level >= logical on the primary` | На `wal-src` `wal_level` не `logical` или после рестарта ещё не пришёл WAL с новым значением: `pg_switch_wal()` на `wal-src` (3.1) |
| `logical decoding requires wal_level >= logical` (на standby) | Локальный `wal_level` standby (3.4) |
| `CREATE_REPLICATION_SLOT` висит | Ждёт `running_xacts`: `pg_log_standby_snapshot()` + `pg_switch_wal()` на `wal-src` (3.5) |
| Создание слота на standby: `canceling statement due to conflict with recovery` / `User query might have needed to see row versions that must be removed` | Пока слот ждёт `running_xacts`, сессия держит снимок, и replay записей очистки (любых таблиц) отменяет её через `max_standby_archive_delay` (по умолчанию 30 с). Выставить `max_standby_archive_delay = -1` (3.4) и подталкивать `wal-src` (3.5) |
| `pg_dump`: `invalid snapshot identifier` | Файла `pg_snapshots/<имя>` нет в каталоге данных того экземпляра, куда подключился `pg_dump`. Причины: сессия A закрыта или в ней выполнена ещё команда (в том числе Tab-автодополнение psql или GUI-клиент); сессию A молча убил конфликт восстановления (нет `max_standby_archive_delay = -1`, в логе standby `terminating connection due to conflict with recovery`); `pg_dump` подключён не к `wal-standby` (VIP, балансировщик, другой порт); в имени снимка лишние символы или имя от прошлой попытки. Диагностика — 3.5. Снимок не восстановить: удалить `sub_slot` и повторить с 3.5 |
| `cannot import a snapshot from a different database` | `pg_dump -d` не совпадает с `dbname` в сессии A |
| `pg_dump`: `canceling statement due to conflict with recovery` | Пауза не активна (был рестарт?), а `max_standby_archive_delay` не `-1` (3.4, 3.6) |
| Replay стоит часами, `replay_delay` растёт, у startup `wait_event = RecoveryConflictSnapshot`; в `pg_stat_activity` walsender `idle in transaction` с `backend_xmin` и запросом `CREATE_REPLICATION_SLOT ...` | Не закрыта сессия A (3.5): она держит экспортированный снимок, а с `max_standby_archive_delay = -1` replay ждёт её бесконечно. Проверить, что слот `temporary = f`, затем `\q` в сессии A или `pg_terminate_backend(<pid>)`. Слот останется. Вернуть `max_standby_archive_delay` (3.10) |
| `pg_get_wal_replay_pause_state()` долго `pause requested` | Standby ждёт следующий сегмент из архива; встанет на паузу, как только его получит |
| Подписка: `publication "pub" does not exist` | Публикация создана после слота (3.2). Пересоздать `sub_slot` и начальную копию |
| Подписка: `can no longer get changes from replication slot "sub_slot"` / `conflicting = t` | Слот инвалидирован (1.4). Проверить `guard` (`wal_status`, порядок из 1.6). Начинать с 3.3 |
| На `wal-src` растёт `pg_wal`, `guard.wal_status = unreserved` | Окно дольше расчётного. Ускорить, расширить диск или осознанно снять `guard` (1.7) |
| `guard.wal_status = lost` | Сработал `max_slot_wal_keep_size`, защиты больше нет. Если replay ещё на паузе, держите его на паузе до подключения подписки и после resume следите за `conflicting` |
| На `wal-src`: `cannot update table ... does not have a replica identity` | Таблица без PK в `FOR ALL TABLES` (2.2) |
| `no pg_hba.conf entry for host "172.31.0.30", user "repl", database "appdb"` | Строка в `pg_hba.conf` standby (3.4), там указывается имя БД, а не `replication` |
| `replication slot "sub_slot" is active for PID ...` | Слот уже читает другой процесс (вторая подписка, забытый `pg_recvlogical`) |
| `cannot advance replication slot to ..., minimum is ...` | Скрипт п.5 пытается сдвинуть `guard` назад; условие `confirmed_flush_lsn < LSN` в скрипте |
| `copy_data`: `permission denied for table ...` в логе `wal-final` | `COPY` на standby выполняется под `repl`: нужен `pg_read_all_data` (8.3) |
| `copy_data`: `all replication slots are in use` / `number of requested standby connections exceeds max_wal_senders` (на standby) | Каждый tablesync-воркер занимает слот и walsender: `max_replication_slots`, `max_wal_senders` на standby ≥ W + 1 + запас (8.3) |
| `copy_data`: таблица долго в статусе `d`, в `pg_stat_progress_copy` на standby нет её `COPY` | Воркер ждёт создания слота (`running_xacts`): не запущен цикл подталкивания (8.5) |
| `copy_data`: `can no longer get changes from replication slot "pg_..._sync_..."` | Слот таблицы инвалидирован: guard не создан, создан позже слотов или `lost` (8.2). Если таблица застряла в `f`/`s`, проще пересоздать подписку |
| `copy_data`: `logical replication target relation "..." does not exist` | Таблица или партиция не создана на `wal-final` (8.4, 8.10) |

---

## 8. Вариант: начальная копия через `copy_data = true`

Подписка сама копирует таблицы со standby: снимок, сессия экспорта, пауза
replay, `pg_dump` и место под дамп не нужны. Цена: дольше окно, много слотов
на standby, replay стоит, пока идут долгие `COPY`.

### 8.1. Как это работает и сколько займёт

`CREATE SUBSCRIPTION ... WITH (copy_data = true)` создаёт основной слот на
standby, а затем до `max_sync_workers_per_subscription` (W, по умолчанию 2)
tablesync-воркеров копируют таблицы. Каждый воркер для каждой таблицы:

1. создаёт на standby свой слот `pg_<subid>_sync_<relid>_<sysid>` с
   использованием снимка (ждёт `running_xacts`, см. 8.5);
2. копирует таблицу одним `COPY` в этом снимке, без распараллеливания внутри таблицы;
3. догоняет изменения по своему слоту до позиции основного apply-воркера и
   передаёт таблицу ему (статус `r`).

Партиции синхронизируются как отдельные таблицы, если у публикации
`publish_via_partition_root = false` (по умолчанию). С `true` весь корень
копируется одним `COPY` в один поток, для больших секционированных таблиц
этого лучше избегать.

Оценка длительности:

```
T ≈ T_слоты + max(D_данных / (W × v), D_макс_таблицы / v) + T_индексы + T_догон
```

| Слагаемое | Что это |
|---|---|
| `T_слоты` | `N_таблиц / W × t_slot`; `t_slot` ≈ 1 мин без подталкивания, 10–15 с с циклом из 8.5 |
| `v` | скорость одного `COPY` на приёмнике: 10–25 МБ/с со всеми индексами, 30–60 только с PK, 60–120 без индексов |
| `D_макс_таблицы / v` | нижняя граница: самая большая таблица или партиция копируется одним потоком |
| `T_индексы` | вторичные индексы через `CREATE INDEX CONCURRENTLY` после синхронизации (8.8) |
| `T_догон` | `WAL_в_час × T / (apply_в_час − WAL_в_час)`: WAL, накопленный за окно, применяет один apply-воркер |

Для порядка величин: данные 0.7 ТБ, индексы 0.4 ТБ, самая большая таблица
200 ГБ, 300 таблиц, WAL 20 ГБ/ч. Получается ≈ 18 ч с настройками по умолчанию
и ≈ 12–14 ч с W = 6, `binary = true`, отложенными индексами и подталкиванием.
Это допущения, а не замер: скорость `v` лучше снять пробной подпиской на одну
таблицу в 5–10 ГБ.

Объёмы для своей БД (на `wal-standby`):

```sql
SELECT count(*)                                    AS tables,
       pg_size_pretty(sum(pg_table_size(c.oid)))   AS data_with_toast,
       pg_size_pretty(sum(pg_indexes_size(c.oid))) AS indexes,
       pg_size_pretty(max(pg_table_size(c.oid)))   AS largest
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind = 'r' AND n.nspname NOT IN ('pg_catalog','information_schema');
```

### 8.2. Зачем здесь guard

Механизм из раздела 1 действует на **каждый** слот на standby, и при
`copy_data = true` их много:

- **Слот таблицы не читается всё время её `COPY`.** Его `catalog_xmin`
  остаётся на моменте создания. Для таблицы на сотни гигабайт это часы, за
  которые `wal-src` наверняка почистит каталог (1.4).
- **`max_standby_archive_delay = -1` слот не спасает.** Без `-1` долгий
  `COPY` отменит конфликт восстановления. С `-1` replay ждёт окончания
  `COPY`, но затем всё равно проигрывает запись очистки и инвалидирует
  слоты: в PG 16 standby сначала разбирается с конфликтующими запросами, а
  потом инвалидирует слоты, без учёта задержки.
- **Итог без guard:** `COPY` большой таблицы закончился, replay проиграл
  накопленную очистку каталога, слот таблицы мёртв. Воркер на догоне получает
  `can no longer get changes from replication slot "pg_..._sync_..."`.
  В зависимости от стадии таблица либо копируется заново (часы, и снова тот
  же риск), либо застревает, и подписку приходится пересоздавать.
- **Отставание standby.** Пока replay ждёт долгие `COPY`, standby отстаёт на
  часы. После синхронизации он догоняет backlog быстрее, чем основной слот
  декодирует его, то есть повторяется ситуация из 1.5.

Guard на `wal-src` защищает все слоты, созданные на standby после
проигрывания его создания. Это и основной слот, и все слоты таблиц: они
появляются позже автоматически. Неравенство из 1.6 выполняется для каждого из
них.

Guard **не** убирает конфликты `COPY` с очисткой обычных таблиц: они остаются,
поэтому `max_standby_archive_delay = -1` нужен.

**Цена:** guard держит WAL на `wal-src` всё окно (синхронизация, индексы,
догон). При оценке из 8.1 и 20 ГБ/ч WAL это 250–360 ГБ в `pg_wal` на primary.
Запас диска и `max_slot_wal_keep_size` — см. 2.1.

### 8.3. Подготовка

Выполнить шаги **3.1–3.4** без изменений: `wal_level`, роли, публикация,
guard, параметры и `pg_hba` на standby, проверка `guard_replayed`. Шаги 3.5–3.8
(ручной слот, пауза, `pg_dump`, `pg_restore`) в этом варианте не нужны.

Дополнительно:

**`repl` должен читать таблицы.** При `copy_data = true` `COPY` на standby
выполняется под ролью подписки (на `wal-src`):

```bash
docker exec -u postgres wal-src psql -X -c "GRANT pg_read_all_data TO repl"
```

**Слоты и walsender'ы на standby.** Каждый tablesync-воркер занимает
слот и walsender, плюс основной слот и apply-воркер:

| Узел          | Параметр                            | Значение                      | Применение |
|---------------|-------------------------------------|-------------------------------|------------|
| `wal-standby` | `max_replication_slots`             | ≥ W + 1 + запас               | restart    |
| `wal-standby` | `max_wal_senders`                   | ≥ W + 1 + запас (и не меньше, чем на `wal-src`) | restart |
| `wal-final`   | `max_sync_workers_per_subscription` | W (напр. 6)                   | reload     |
| `wal-final`   | `max_logical_replication_workers`   | ≥ W + 1 + другие подписки     | restart    |
| `wal-final`   | `max_worker_processes`              | ≥ `max_logical_replication_workers` + прочие фоновые | restart |

Больше W — больше параллельных `COPY`, но и больше одновременных снимков на
standby, которые задерживают replay, и больше нагрузки на диск и сеть.

### 8.4. Схема на `wal-final`

Логическая репликация не переносит DDL: таблицы, **все** партиции, типы и
расширения должны существовать на `wal-final` до подписки.

- Таблицы сопоставляются по имени со схемой, колонки по имени. На приёмнике
  колонок может быть больше, но не меньше. При `binary = true` типы должны
  совпадать точно.
- `pg_dump --schema-only` выгружает партиционированные таблицы и все
  партиции, отдельных параметров не нужно. Ограничения появляются только
  при `-t` (только родитель; в PG 16 для таблицы с партициями есть
  `--table-and-children`) и `-n` (партиции в других схемах не попадут).

Чтобы не тормозить `COPY`, вторичные индексы откладываем до конца
синхронизации. PK, уникальные индексы и replica identity создаём сразу: по ним
apply ищет строки для UPDATE/DELETE. FK и триггеры тоже создаём сразу:
воркеры подписки работают с `session_replication_role = replica`, поэтому FK-проверки
и обычные триггеры при `COPY` и apply не срабатывают.

Скрипт выполняется на `wal-final`. Предварительно настройте `~/.pgpass` для
`dumper` и `repl`, как в 3.7 (только блок с `.pgpass`, сам `pg_dump` из 3.7 не нужен).

```bash
docker exec -i -u postgres wal-final bash -s <<'EOF'
set -euo pipefail
cd /var/tmp

pg_dump -h 172.31.0.20 -U dumper -d appdb --schema-only \
        --no-publications --no-subscriptions -Fc -f appdb_schema.dump

# неуникальные индексы, не являющиеся replica identity (включая индексы партиций)
psql -h 172.31.0.20 -U dumper -d appdb -XAt -c "
SELECT n.nspname || '.' || ic.relname
FROM pg_index i
JOIN pg_class ic ON ic.oid = i.indexrelid
JOIN pg_namespace n ON n.oid = ic.relnamespace
WHERE NOT i.indisunique AND NOT i.indisreplident
  AND n.nspname NOT IN ('pg_catalog','information_schema')
  AND n.nspname NOT LIKE 'pg_toast%'" > deferred.txt

# TOC: "id; oid oid INDEX schema name owner" / "id; 0 0 INDEX ATTACH schema name owner"
pg_restore -l appdb_schema.dump > full.list
awk 'NR==FNR { d[$1]; next }
     !( ($4=="INDEX" && $5!="ATTACH" && ($5"."$6) in d) ||
        ($4=="INDEX" && $5=="ATTACH" && ($6"."$7) in d) )' deferred.txt full.list > now.list
awk 'NR==FNR { n[$0]; next } !($0 in n)' now.list full.list > later.list

wc -l deferred.txt
awk '$4=="INDEX" && $5!="ATTACH"' later.list | wc -l
EOF
```

**Ожидание:** число строк `INDEX` (без `ATTACH`) в `later.list` равно числу
строк в `deferred.txt`.

Роли-владельцы должны существовать на `wal-final`, иначе восстанавливайте с
`--no-owner --no-privileges`.

```bash
docker exec -u postgres wal-final createdb appdb
docker exec -u postgres wal-final pg_restore -d appdb -L /var/tmp/now.list /var/tmp/appdb_schema.dump
```

### 8.5. Подталкивание `running_xacts`

Каждый слот на standby (основной и по одному на таблицу) ждёт записи
`running_xacts` от primary, а через архив она приходит не чаще
`archive_timeout`. Без подталкивания каждая таблица теряет около минуты на
старте. На время синхронизации запустите цикл на `wal-src`, в `tmux` на хосте:

```bash
while true; do
  docker exec -u postgres wal-src psql -XAtq -c "SELECT pg_log_standby_snapshot()" -c "SELECT pg_switch_wal()"
  sleep 15
done
```

Каждый `pg_switch_wal()` закрывает сегмент WAL, и он уходит в архив почти
пустым (pgBackRest его хорошо сжимает). За 15 часов при интервале 15 с это
около 3600 лишних сегментов в S3 и столько же `archive-get` на standby.
Интервал 15–30 с — разумный компромисс.

### 8.6. Подписка

```bash
docker exec -u postgres wal-final psql -X -d appdb -c "
CREATE SUBSCRIPTION sub
  CONNECTION 'host=172.31.0.20 port=5432 dbname=appdb user=repl'
  PUBLICATION pub
  WITH (copy_data = true, binary = true)"
```

- Основной слот подписка создаёт сама. Это происходит после guard, поэтому
  порядок из 1.6 соблюдён, если пройдена проверка `guard_replayed` (3.4).
- `binary = true` ускоряет и `COPY`, и apply, но требует точного совпадения
  типов колонок. Если типы отличаются, используйте `false`.
- Пароль берётся из `~/.pgpass` (8.4).
- Основной слот на standby будет называться по имени подписки: `sub`.

`CREATE SUBSCRIPTION` может висеть, пока создаётся основной слот (8.5).

### 8.7. Контроль синхронизации

`wal-final`: статусы таблиц (`i` — init, `d` — копируется, `f` — `COPY`
закончен, `s` — догоняет, `r` — готово).

```sql
SELECT srsubstate, count(*) FROM pg_subscription_rel GROUP BY 1 ORDER BY 1;
SELECT srrelid::regclass, srsubstate FROM pg_subscription_rel WHERE srsubstate <> 'r';
SELECT pid, relid::regclass, received_lsn, latest_end_time FROM pg_stat_subscription;
```

`wal-standby`: прогресс `COPY` и состояние **всех** слотов (не только основного).

```sql
SELECT relid::regclass, pg_size_pretty(bytes_processed) AS done, tuples_processed
FROM pg_stat_progress_copy;

SELECT slot_name, temporary, active, conflicting, catalog_xmin,
       pg_last_wal_replay_lsn() AS replay_lsn
FROM pg_replication_slots ORDER BY slot_name;

SELECT now() - pg_last_xact_replay_timestamp() AS replay_delay;
```

`wal-src`: что держит guard — запрос из п.4.

`conflicting = t` у любого слота значит, что защита не сработала (guard не
создан, создан позже или `lost`). Это нужно разбирать сразу, см. 7.

### 8.8. Вторичные индексы

Когда все таблицы в статусе `r`:

```bash
docker exec -i -u postgres wal-final bash -s <<'EOF'
set -euo pipefail
cd /var/tmp
pg_restore -L later.list -f later.sql appdb_schema.dump
# CONCURRENTLY не блокирует apply. Для ON ONLY (родитель партиционированной таблицы)
# CONCURRENTLY запрещён: такой индекс создаётся мгновенно и становится валидным
# после ATTACH индексов всех партиций (они тоже в later.sql)
sed -E '/ ON ONLY /! s/^CREATE INDEX /CREATE INDEX CONCURRENTLY /' later.sql > later_cic.sql
psql -X -d appdb -v ON_ERROR_STOP=1 -f later_cic.sql
EOF
```

- `psql` запускается без `-1`: `CONCURRENTLY` не работает внутри транзакции.
- Обычный `CREATE INDEX` взял бы блокировку `SHARE` и остановил бы apply на
  всё время построения.
- Упавший `CONCURRENTLY` оставляет индекс `INVALID`. Найти такие индексы:
  `select indexrelid::regclass from pg_index where not indisvalid`. Их нужно
  удалить (`DROP INDEX CONCURRENTLY`) и создать заново.
- Для ускорения: `maintenance_work_mem`, `max_parallel_maintenance_workers`
  на `wal-final`. Можно разбить `later_cic.sql` на несколько потоков по
  таблицам, но `INDEX ATTACH` должен выполняться после индексов всех партиций
  своей таблицы.

### 8.9. Завершение

1. Остановить цикл подталкивания (8.5).
2. Дождаться, пока standby догонит архив, а подписка догонит standby
   (условия из 3.11).
3. Вернуть `max_standby_archive_delay` на standby:
   ```bash
   docker exec -u postgres wal-standby psql -c "ALTER SYSTEM RESET max_standby_archive_delay"
   docker exec -u postgres wal-standby psql -c "SELECT pg_reload_conf()"
   ```
4. Снять guard или перевести его в скользящий режим (3.11, раздел 5).
5. Если `pg_read_all_data` у `repl` больше не нужен (новые таблицы не будут
   добавляться с `copy_data = true`), отозвать его на `wal-src`:
   `REVOKE pg_read_all_data FROM repl`.

### 8.10. Новые таблицы и партиции

С `FOR ALL TABLES` новая таблица на `wal-src` сразу попадает в публикацию, но
подписка о ней не знает до `REFRESH`:

- если таблицы нет на `wal-final`, apply падает с
  `logical replication target relation "..." does not exist` и перезапускается
  по кругу, репликация стоит;
- если таблица есть, но `REFRESH` не сделан, изменения по ней **молча
  пропускаются**.

Порядок:

1. Создать таблицу или партицию на `wal-final`.
2. Создать её на `wal-src`.
3. Дождаться её появления на `wal-standby`.
4. ```sql
   ALTER SUBSCRIPTION sub REFRESH PUBLICATION WITH (copy_data = true);
   ```
   Строки, попавшие в таблицу до `REFRESH`, будут скопированы. Для слота
   этой таблицы нужен `running_xacts`: подтолкнуть `wal-src` (8.5) или
   подождать `archive_timeout`. Слот новой таблицы защищён, только пока жив
   guard (скользящий, раздел 5).

Партиции по времени удобнее создавать заранее, на несколько периодов вперёд,
на обеих сторонах, а `REFRESH` делать плановой операцией.

---

## 9. Очистка

```bash
# wal-final: DROP SUBSCRIPTION подключится к standby и удалит основной слот
# (sub_slot, а в варианте 8 — sub) и оставшиеся слоты таблиц pg_<subid>_sync_*
docker exec -u postgres wal-final psql -X -d appdb -c "DROP SUBSCRIPTION sub"

# если standby недоступен: отвязать слот и удалить его на standby вручную
docker exec -u postgres wal-final psql -X -d appdb -c "ALTER SUBSCRIPTION sub DISABLE" \
                                               -c "ALTER SUBSCRIPTION sub SET (slot_name = NONE)" \
                                               -c "DROP SUBSCRIPTION sub"
docker exec -u postgres wal-standby psql -X -c "SELECT pg_drop_replication_slot('sub_slot')"

# wal-src
docker exec -u postgres wal-src psql -X -d appdb    -c "SELECT pg_drop_replication_slot('guard')" -c "DROP PUBLICATION pub"
docker exec -u postgres wal-src psql -X -d postgres -c "DROP TABLE IF EXISTS guard_lsn_log"
```

Если подписку удаляли с `slot_name = NONE` посреди синхронизации (вариант 8),
на standby могут остаться слоты таблиц: `select slot_name from pg_replication_slots
where slot_name like 'pg\_%\_sync\_%'`. Их нужно удалить вручную через
`pg_drop_replication_slot`.

Слоты, оставленные без присмотра, держат WAL: `sub_slot`/`sub` на standby, `guard`
на primary. После очистки проверьте `pg_replication_slots` на обоих узлах.
