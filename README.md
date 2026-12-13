### Hi, I'm Rito 👋

Staff Database Reliability Engineer who builds platforms. I keep databases fast, boring and recoverable, and I turn the work around them into self-service.

- **Deep:** PostgreSQL and MySQL (RDS, Aurora), DynamoDB
- **Daily:** MongoDB and Amazon DocumentDB
- **Platform:** Apache Airflow as the engine, Backstage as the front door, Python in between
- **Also:** Prometheus monitoring, partitioning, migrations, AI agents for database maintenance
- **Certified:** AWS Solutions Architect Professional, Astronomer DAG Authoring for Apache Airflow 3, AWS Database Specialty (2023-2026), MongoDB skill badges in indexing design and CRUD ([Credly](https://www.credly.com/users/joao-victor-carvalho-rito/badges))

#### Things I've shipped

- Migrated 280+ production MySQL databases from RDS to Aurora: cutover under 5 minutes, rollback via reverse replication, about 40% lower cost ([AWS blog](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/)).
- Fixed DynamoDB throttling on a hot path by splitting reads and writes (CQRS) ([TDC talk](https://thedevconf.com/tdc/2024/sao-paulo/trilha-microservices)).
- Built a hot/warm/cold data lifecycle so large tables stay small and cheap.
- Led an internal developer portal with 40+ self-service capabilities used by 4 teams, cutting database provisioning from days to minutes.
- Run database maintenance as Airflow DAGs with AI agents in the loop ([TDC talk](https://thedevconf.com/tdc/2026/sao-paulo/trilha-ai-code-e-automacao)).

#### Writing and talks

- **AWS Blog:** [Nuvemshop com Amazon Aurora: migração com rollback e menor custo](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/) (Nov 2025, co-author)
- **TDC São Paulo 2026:** [AI-Driven DBRE Platform: Automação Inteligente com KIRO, CrewAI e Airflow](https://thedevconf.com/tdc/2026/sao-paulo/trilha-ai-code-e-automacao) · [video](https://apps.thedevconf.com/portal/videos/tdc-2026-saopaulo/trilha-ai-code-e-automacao/ai-driven-dbre-platform-automacao-inteligente-com-kiro-crewai-e-airflow) · [slides](https://cdn.thedevconf.com.br/presentations/TDC2026SP/aicodeautomacao/BEC-9155_2026-08-03T020800_dbre-nuvemshop-agentic-db-maintenance-final.pptx)
- **TDC São Paulo 2024:** [CQRS: Como reduzir custos e aumentar performance na cloud](https://thedevconf.com/tdc/2024/sao-paulo/trilha-microservices) · [slides](https://docs.google.com/presentation/d/1MUddJ2Zkv_d1oMYYrhSGPrCq2gbA401d/edit)
- [All my TDC talks](https://thedevconf.com/palestrante/joaorito)
- [Answers on AWS re:Post](https://repost.aws/community/users/USAU0lQ_HCTcWesyNlS-K8Ag)

#### Open source

<img src="https://img.shields.io/badge/upstream%20PRs-122-1F6FEB?style=flat-square" alt="122 upstream PRs"> <img src="https://img.shields.io/badge/merged-42-2EA44F?style=flat-square" alt="42 merged"> <img src="https://img.shields.io/badge/projects-59-8250DF?style=flat-square" alt="59 projects"> <img src="https://img.shields.io/badge/PostgreSQL%20commitfest-10%20patches-336791?style=flat-square" alt="10 patches in the PostgreSQL commitfest">

Contributing upstream to the tools I run in production:
[pg_partman](https://github.com/pgpartman/pg_partman) ·
[postgres_exporter](https://github.com/prometheus-community/postgres_exporter) ·
[dynamodump](https://github.com/bchew/dynamodump)

<details open>
<summary><b>Critical database infrastructure</b></summary>

| Project | Pull request | Merged by | Kind words |
|---|---|---|---|
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Keep the source schema collation when myloader -B renames the database](https://github.com/mydumper/mydumper/pull/2407) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/pev2-database-1F6FEB?style=flat-square" alt="pev2"><br>[dalibo/pev2](https://github.com/dalibo/pev2) | [feat: parse and show the "Single Copy" field of Gather nodes](https://github.com/dalibo/pev2/pull/979) | [@pgiraud](https://github.com/pgiraud) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix I/O statistics with NULL counters (follow-up to #96)](https://github.com/call518/MCP-PostgreSQL-Ops/pull/106) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/106#issuecomment-7604678061) <i>"Thanks for turning this around so quickly."</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [tests: allow integration tests against existing servers without Docker](https://github.com/call518/MCP-PostgreSQL-Ops/pull/100) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [docs: document PGSSLMODE and PGSSLROOTCERT for TLS connections](https://github.com/call518/MCP-PostgreSQL-Ops/pull/99) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Set package description and keep pre-commit out of runtime dependencies](https://github.com/call518/MCP-PostgreSQL-Ops/pull/98) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix hours_since_* values ignoring days](https://github.com/call518/MCP-PostgreSQL-Ops/pull/97) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix get_io_stats ordering when pg_stat_io counters are NULL](https://github.com/call518/MCP-PostgreSQL-Ops/pull/96) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Show pg_stat_statements millisecond columns as milliseconds](https://github.com/call518/MCP-PostgreSQL-Ops/pull/95) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix per-backend WAL query on PostgreSQL 18](https://github.com/call518/MCP-PostgreSQL-Ops/pull/94) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Make get_wal_status work on a standby](https://github.com/call518/MCP-PostgreSQL-Ops/pull/93) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Quote schema and table names passed to size functions and regclass](https://github.com/call518/MCP-PostgreSQL-Ops/pull/92) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/92#issuecomment-7541525783) <i>"Spotting those takes real PostgreSQL operations experience, and your reproductions made every one of them quick to verify."</i> |
| <img src="https://img.shields.io/badge/agenda-database-1F6FEB?style=flat-square" alt="agenda"><br>[agenda/agenda](https://github.com/agenda/agenda) | [fix(agenda): release prefetched jobs when drain() finishes](https://github.com/agenda/agenda/pull/1819) | [@simllll](https://github.com/simllll) | 🙏 [@simllll](https://github.com/agenda/agenda/pull/1819#issuecomment-6850586896) <i>"Thanks for the fix."</i> |
| <img src="https://img.shields.io/badge/pg__repack-database-1F6FEB?style=flat-square" alt="pg_repack"><br>[reorg/pg_repack](https://github.com/reorg/pg_repack) | [Use format() and pg_catalog-qualified catalog tables in pg_repack.sql.in](https://github.com/reorg/pg_repack/pull/493) | [@za-arthur](https://github.com/za-arthur) |  |
| <img src="https://img.shields.io/badge/pgAdmin%204-database-1F6FEB?style=flat-square" alt="pgAdmin 4"><br>[pgadmin-org/pgadmin4](https://github.com/pgadmin-org/pgadmin4) | [docs: split Dashboard out of Tabbed Browser into its own page](https://github.com/pgadmin-org/pgadmin4/pull/10769) | [@dpage](https://github.com/dpage) |  |
| <img src="https://img.shields.io/badge/Patroni-database-1F6FEB?style=flat-square" alt="Patroni"><br>[patroni/patroni](https://github.com/patroni/patroni) | [Skip ensure_unique_name() with the Kubernetes DCS](https://github.com/patroni/patroni/pull/3770) | [@hughcapet](https://github.com/hughcapet) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Skip index checksum verification when --skip-indexes is used](https://github.com/mydumper/mydumper/pull/2394) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Honor --ignore-set when --optimize-keys=SKIP is used](https://github.com/mydumper/mydumper/pull/2392) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Handle SIGTERM and non-interactive SIGINT without holding locks or reporting success](https://github.com/mydumper/mydumper/pull/2391) | [@davidducos](https://github.com/davidducos) | 🙏 [@frankii91](https://github.com/mydumper/mydumper/pull/2391#issuecomment-6806876453) <i>"Thanks @ritojoao."</i> |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Fix table-level trigger checksum options](https://github.com/mydumper/mydumper/pull/2390) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/python--mysql--replication-database-1F6FEB?style=flat-square" alt="python-mysql-replication"><br>[julien-duponchelle/python-mysql-replication](https://github.com/julien-duponchelle/python-mysql-replication) | [fix: parse MariaDB 11.7 Q_GTID_FLAGS3 and Q_CHARACTER_SET_COLLATIONS status variables](https://github.com/julien-duponchelle/python-mysql-replication/pull/650) | [@dongwook-chan](https://github.com/dongwook-chan) | 🙏 [@dongwook-chan](https://github.com/julien-duponchelle/python-mysql-replication/pull/650#issuecomment-6793818463) <i>"Thanks for the focused fix and regression test."</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [fix: scope pg_class joins by schema in get_table_schema_info](https://github.com/call518/MCP-PostgreSQL-Ops/pull/82) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/82#issuecomment-6831483641) <i>"Thanks @ritojoao for the fix and the clear reproduction!"</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [fix: scope constraint lookups in get_table_schema_info to the table](https://github.com/call518/MCP-PostgreSQL-Ops/pull/83) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/83#issuecomment-6831484378) <i>"Nice work tracking this one down."</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Apply wait_event_type filter to get_wait_events session summary on PG 17+](https://github.com/call518/MCP-PostgreSQL-Ops/pull/84) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/84#issuecomment-6831485042) <i>"Good catch on the PG 17+ path drifting from the older one."</i> |
| <img src="https://img.shields.io/badge/pg__repack-database-1F6FEB?style=flat-square" alt="pg_repack"><br>[reorg/pg_repack](https://github.com/reorg/pg_repack) | [Cancel in-progress index builds on SIGINT with --jobs](https://github.com/reorg/pg_repack/pull/489) | [@za-arthur](https://github.com/za-arthur) | |
| <img src="https://img.shields.io/badge/ProxySQL-database-1F6FEB?style=flat-square" alt="ProxySQL"><br>[sysown/proxysql](https://github.com/sysown/proxysql) | [deps: remove stale pcre2 dir before re-extracting on rebuild](https://github.com/sysown/proxysql/pull/6622) | [@renecannao](https://github.com/renecannao) | 🙏 [@renecannao](https://github.com/sysown/proxysql/pull/6622#issuecomment-6861391153) <i>"Thank you for the PR !"</i> |
| <img src="https://img.shields.io/badge/community.postgresql-database-1F6FEB?style=flat-square" alt="community.postgresql"><br>[ansible-collections/community.postgresql](https://github.com/ansible-collections/community.postgresql) | [fix(postgresql_alter_system): compare with the pending value when a restart is required](https://github.com/ansible-collections/community.postgresql/pull/977) | [@hunleyd](https://github.com/hunleyd) | |
| <img src="https://img.shields.io/badge/Postgres%20Operator-database-1F6FEB?style=flat-square" alt="Postgres Operator"><br>[zalando/postgres-operator](https://github.com/zalando/postgres-operator) | [Fix logging and flag statements in the command line docs](https://github.com/zalando/postgres-operator/pull/3232) | [@FxKu](https://github.com/FxKu) | |
| <img src="https://img.shields.io/badge/Amazon%20DocumentDB%20tools-database-1F6FEB?style=flat-square" alt="Amazon DocumentDB tools"><br>[awslabs/amazon-documentdb-tools](https://github.com/awslabs/amazon-documentdb-tools) | [metrics-collector v2.5.2: report the observed data window, not only the requested period (#209)](https://github.com/awslabs/amazon-documentdb-tools/pull/232) | [@tmcallaghan](https://github.com/tmcallaghan) | |
| <img src="https://img.shields.io/badge/ProxySQL-database-1F6FEB?style=flat-square" alt="ProxySQL"><br>[sysown/proxysql](https://github.com/sysown/proxysql) | [fix(pgsql): accept application_name in startup options without locking the hostgroup](https://github.com/sysown/proxysql/pull/6608) | [@renecannao](https://github.com/renecannao) | |
| <img src="https://img.shields.io/badge/pg__partman-database-1F6FEB?style=flat-square" alt="pg_partman"><br>[pgpartman/pg_partman](https://github.com/pgpartman/pg_partman) | [Add test for monthly boundary with non-UTC timezone (#868)](https://github.com/pgpartman/pg_partman/pull/889) | [@keithf4](https://github.com/keithf4) | |
| <img src="https://img.shields.io/badge/pg__timetable-database-1F6FEB?style=flat-square" alt="pg_timetable"><br>[cybertec-postgresql/pg_timetable](https://github.com/cybertec-postgresql/pg_timetable) | [[*] reject unknown `BUILTIN` commands for tasks, fixes #868](https://github.com/cybertec-postgresql/pg_timetable/pull/876) | [@pashagolub](https://github.com/pashagolub) | |
| <img src="https://img.shields.io/badge/python--mysql--replication-database-1F6FEB?style=flat-square" alt="python-mysql-replication"><br>[julien-duponchelle/python-mysql-replication](https://github.com/julien-duponchelle/python-mysql-replication) | [Resume from the last committed GTID when the stream reconnects with auto_position](https://github.com/julien-duponchelle/python-mysql-replication/pull/652) | [@dongwook-chan](https://github.com/dongwook-chan) | |
| <img src="https://img.shields.io/badge/go--mysql-database-1F6FEB?style=flat-square" alt="go-mysql"><br>[go-mysql-org/go-mysql](https://github.com/go-mysql-org/go-mysql) | [replication: fix sign of legacy MYSQL_TYPE_TIME values](https://github.com/go-mysql-org/go-mysql/pull/1239) | [@lance6716](https://github.com/lance6716) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Fix #2366: concurrent --exec workers could abort with "pid not found"](https://github.com/mydumper/mydumper/pull/2401) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Remove ENCRYPTION='N' from CREATE TABLE when restoring into MariaDB](https://github.com/mydumper/mydumper/pull/2399) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Fix --hex-blob encoding non-binary TEXT columns](https://github.com/mydumper/mydumper/pull/2398) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/pev2-database-1F6FEB?style=flat-square" alt="pev2"><br>[dalibo/pev2](https://github.com/dalibo/pev2) | [feat(ui): hint when execution time exceeds the root node time](https://github.com/dalibo/pev2/pull/978) | [@pgiraud](https://github.com/pgiraud) | |
| <img src="https://img.shields.io/badge/pgbadger-database-1F6FEB?style=flat-square" alt="pgbadger"><br>[darold/pgbadger](https://github.com/darold/pgbadger) | [Add permalink anchors to query and error entries in HTML report](https://github.com/darold/pgbadger/pull/891) | [@darold](https://github.com/darold) | |
| <img src="https://img.shields.io/badge/Postgres%20Operator-database-1F6FEB?style=flat-square" alt="Postgres Operator"><br>[zalando/postgres-operator](https://github.com/zalando/postgres-operator) | [Retry deprecation of removed team members on the next sync](https://github.com/zalando/postgres-operator/pull/3231) | [@FxKu](https://github.com/FxKu) | |
| <img src="https://img.shields.io/badge/Patroni-database-1F6FEB?style=flat-square" alt="Patroni"><br>[patroni/patroni](https://github.com/patroni/patroni) | [Document why --generate-config keeps pg_hba in the local config](https://github.com/patroni/patroni/pull/3777) | [@hughcapet](https://github.com/hughcapet) | |
| <img src="https://img.shields.io/badge/redis--operator-database-1F6FEB?style=flat-square" alt="redis-operator"><br>[OT-CONTAINER-KIT/redis-operator](https://github.com/OT-CONTAINER-KIT/redis-operator) | [fix(sentinel): apply updateStrategy and service annotations to the embedded Sentinel](https://github.com/OT-CONTAINER-KIT/redis-operator/pull/1974) | [@drivebyer](https://github.com/drivebyer) | |

</details>

**In review** · 73 open pull requests in 44 projects · [All my PRs](https://github.com/search?q=author%3Aritojoao+is%3Apr+-user%3Aritojoao&type=pullrequests)

A selection of open pull requests, grouped by area:

**PostgreSQL and ecosystem**

- [WAL-G](https://github.com/wal-g/wal-g/pull/2796): keep all timeline switches that fall into one WAL segment
- [pgBouncer](https://github.com/pgbouncer/pgbouncer/pull/1700): retry queued peer cancel requests
- [pgBouncer](https://github.com/pgbouncer/pgbouncer/pull/1710): send cancel requests to the host of the cancelled backend
- [pg_ivm](https://github.com/sraoss/pg_ivm/pull/189): fix error in `recalc_and_set_values()` for self-join IMMV with min/max
- [postgres_exporter](https://github.com/prometheus-community/postgres_exporter/pull/1456): stop waiting for stuck legacy queries at collection timeout
- [pg_partman](https://github.com/pgpartman/pg_partman/pull/886): copy exclusion constraints from the template table to child tables
- [pgroll](https://github.com/xataio/pgroll/pull/1057): fail `migrate` when a migration is already active
- [pg_cron](https://github.com/citusdata/pg_cron/pull/446): keep failed status when a worker job emits a warning after its error
- [pgBouncer](https://github.com/pgbouncer/pgbouncer/pull/1734): show `unix_socket_mode` in octal in `SHOW CONFIG`
- [pg_partman](https://github.com/pgpartman/pg_partman/pull/894): check for SIGTERM before the master BGW sleeps for its interval
- [libpg_query](https://github.com/pganalyze/libpg_query/pull/424): deparser: fix crash on empty enum labels in `ALTER TYPE ... ADD/RENAME VALUE`
- [pg_auto_failover](https://github.com/hapostgres/pg_auto_failover/pull/1202): fix PGconn leak in `pgsql_retry_open_connection`

**MySQL**

- [gh-ost](https://github.com/github/gh-ost/pull/1805): drop ghost table after successful instant DDL
- [WAL-G](https://github.com/wal-g/wal-g/pull/2777): skip binlogs covered by the backup on MySQL replay
- [ProxySQL](https://github.com/sysown/proxysql/pull/6781): round up `free_connections_pct` and keep at least one free connection

**Drivers**

- [psycopg](https://github.com/psycopg/psycopg/pull/1496): read special connection params from the pg_service file
- [asyncpg](https://github.com/MagicStack/asyncpg/pull/1407): fix COPY OUT losing data when a notice arrives between CopyData messages
- [node-postgres](https://github.com/brianc/node-postgres/pull/3860): pg-cursor: report an error that arrives after CommandComplete
- [PyMySQL](https://github.com/PyMySQL/PyMySQL/pull/1295): add timeout argument to `Connection.ping()`
- [aiomysql](https://github.com/aio-libs/aiomysql/pull/1102): add `binary_prefix` option to control the `_binary` prefix on bytes parameters

**Operators and Kubernetes**

- [Postgres Operator](https://github.com/zalando/postgres-operator/pull/3236): sync connection pooler deployment when pod affinity changes
- [Percona XtraDB Cluster Operator](https://github.com/percona/percona-xtradb-cluster-operator/pull/2621): honor `s3.prefix` for PITR binlog collector and restore
- [Percona XtraDB Cluster Operator](https://github.com/percona/percona-xtradb-cluster-operator/pull/2680): keep user-defined handler in PXC and HAProxy probes
- [mariadb-operator](https://github.com/mariadb-operator/mariadb-operator/pull/2027): set S3 multipart part size to stay within 1000 parts
- [CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg/pull/11895): keep error messages in the JSON output of `status`

**Tools**

- [pg_repack](https://github.com/reorg/pg_repack/pull/491): terminate pg_repack's own old backends in the cleanup callback
- [pgcopydb](https://github.com/dimitri/pgcopydb/pull/1082): fix `stream sentinel get --json` reporting startpos as endpos
- [awslabs/mcp](https://github.com/awslabs/mcp/pull/5092): resolve RDS MySQL/MariaDB instance by identifier alone
- [dynamodump](https://github.com/bchew/dynamodump/pull/373): decode nested binary values on restore
- [Liquibase](https://github.com/liquibase/liquibase/pull/8087): PostgreSQL: keep IDENTITY generation mode (ALWAYS / BY DEFAULT) in snapshot
- [pgcli](https://github.com/dbcli/pgcli/pull/1663): pass pg_service.conf SSL options to the connection

#### PostgreSQL core

- Co-author, with Yushi Ogiwara, of [xid_wraparound: Fix XID consumption accounting](https://github.com/postgres/postgres/commit/1b4abc23f), committed by Fujii Masao to master and backpatched to 19, 18 and 17.
- Author of ten bug fixes in the [PG20-4 commitfest](https://commitfest.postgresql.org/63/):
  - [7812](https://commitfest.postgresql.org/patch/7812/): consider weight and prefix flag when comparing tsquery operands (BUG #19959)
  - [7813](https://commitfest.postgresql.org/patch/7813/): reject WAL summary files with too many chunks per relation fork (BUG #19865)
  - [7814](https://commitfest.postgresql.org/patch/7814/): fix gap in WAL summaries at a timeline switch on a page boundary (BUG #19979), ready for committer
  - [7815](https://commitfest.postgresql.org/patch/7815/): keep SET CONSTRAINTS rollback state across RELEASE SAVEPOINT (BUG #19782)
  - [7816](https://commitfest.postgresql.org/patch/7816/): don't attach a partition index whose deferrability differs from the parent (BUG #19818)
  - [7817](https://commitfest.postgresql.org/patch/7817/): don't treat a DISTINCT/GROUP BY key as unique below an SRF (BUG #19696)
  - [7818](https://commitfest.postgresql.org/patch/7818/): fix int32 truncation of interval time zone offset in AT TIME ZONE (BUG #19677)
  - [7820](https://commitfest.postgresql.org/patch/7820/): fix int16 overflow of summed phrase distance when removing tsquery stopwords (BUG #19678)
  - [7825](https://commitfest.postgresql.org/patch/7825/): prevent query cancel from leaving an ON COMMIT DELETE ROWS temp table unreadable
  - [7829](https://commitfest.postgresql.org/patch/7829/): pg_dump: do not re-attach a partition that is pending detach
- I also review patches in the commitfest and discuss them on pgsql-hackers.

#### My own projects

- [elasticache-ops-mcp](https://github.com/ritojoao/elasticache-ops-mcp): a read-only MCP server for Amazon ElastiCache (Valkey, Redis OSS, Memcached). It lets an AI assistant look at a cluster's health, memory, slow commands and AWS events without being able to change anything. On [PyPI](https://pypi.org/project/elasticache-ops-mcp/). MIT license.
- [mcp-mysql-ops](https://github.com/ritojoao/mcp-mysql-ops): a read-only MCP server for MySQL and MariaDB operations and monitoring: sessions, locks, slow statements, replication, backups and upgrades. On [PyPI](https://pypi.org/project/mysql-ops-mcp/). MIT license.
- [mysql_partman](https://github.com/ritojoao/mysql_partman): a partition manager for MySQL in pure SQL, modelled on pg_partman: premake, retention and online adoption of existing tables. Apache-2.0 license.


---

<details>
<summary>🇧🇷 Em português</summary>

### Oi, sou o Rito 👋

Staff Database Reliability Engineer que constrói plataforma. Mantenho bancos de dados rápidos, previsíveis e recuperáveis, e transformo o trabalho em volta deles em self-service.

- **Fundo:** PostgreSQL e MySQL (RDS, Aurora), DynamoDB
- **Dia a dia:** MongoDB e Amazon DocumentDB
- **Plataforma:** Apache Airflow como motor, Backstage como porta de entrada, Python no meio
- **Também:** monitoração com Prometheus, particionamento, migrações, agentes de IA para manutenção de banco
- **Certificações:** AWS Solutions Architect Professional, Astronomer DAG Authoring for Apache Airflow 3, AWS Database Specialty (2023-2026), badges de MongoDB em design de índices e CRUD ([Credly](https://www.credly.com/users/joao-victor-carvalho-rito/badges))

#### O que já entreguei

- Migrei mais de 280 bancos MySQL de produção do RDS para o Aurora: cutover abaixo de 5 minutos, rollback por replicação reversa, custo cerca de 40% menor ([blog da AWS](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/)).
- Resolvi throttling do DynamoDB num caminho crítico separando leitura e escrita (CQRS) ([palestra no TDC](https://thedevconf.com/tdc/2024/sao-paulo/trilha-microservices)).
- Montei um ciclo de vida de dados quente/morno/frio para tabelas grandes ficarem pequenas e baratas.
- Liderei um portal interno com mais de 40 capacidades self-service usado por 4 times, levando o provisionamento de banco de dias para minutos.
- Rodo manutenção de banco como DAGs do Airflow, com agentes de IA no meio do fluxo ([palestra no TDC](https://thedevconf.com/tdc/2026/sao-paulo/trilha-ai-code-e-automacao)).

#### Textos e palestras

- **Blog da AWS:** [Nuvemshop com Amazon Aurora: migração com rollback e menor custo](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/) (nov/2025, coautor)
- **TDC São Paulo 2026:** [AI-Driven DBRE Platform: Automação Inteligente com KIRO, CrewAI e Airflow](https://thedevconf.com/tdc/2026/sao-paulo/trilha-ai-code-e-automacao) · [vídeo](https://apps.thedevconf.com/portal/videos/tdc-2026-saopaulo/trilha-ai-code-e-automacao/ai-driven-dbre-platform-automacao-inteligente-com-kiro-crewai-e-airflow) · [slides](https://cdn.thedevconf.com.br/presentations/TDC2026SP/aicodeautomacao/BEC-9155_2026-08-03T020800_dbre-nuvemshop-agentic-db-maintenance-final.pptx)
- **TDC São Paulo 2024:** [CQRS: Como reduzir custos e aumentar performance na cloud](https://thedevconf.com/tdc/2024/sao-paulo/trilha-microservices) · [slides](https://docs.google.com/presentation/d/1MUddJ2Zkv_d1oMYYrhSGPrCq2gbA401d/edit)
- [Todas as palestras no TDC](https://thedevconf.com/palestrante/joaorito)
- [Respostas no AWS re:Post](https://repost.aws/community/users/USAU0lQ_HCTcWesyNlS-K8Ag)

#### Open source

<img src="https://img.shields.io/badge/PRs%20upstream-122-1F6FEB?style=flat-square" alt="122 PRs upstream"> <img src="https://img.shields.io/badge/merged-42-2EA44F?style=flat-square" alt="42 merged"> <img src="https://img.shields.io/badge/projetos-59-8250DF?style=flat-square" alt="59 projetos"> <img src="https://img.shields.io/badge/commitfest%20PostgreSQL-10%20patches-336791?style=flat-square" alt="10 patches no commitfest do PostgreSQL">

<details open>
<summary><b>Infraestrutura crítica de banco de dados</b></summary>

| Projeto | Pull request | Merged por | Palavras gentis |
|---|---|---|---|
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Keep the source schema collation when myloader -B renames the database](https://github.com/mydumper/mydumper/pull/2407) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/pev2-database-1F6FEB?style=flat-square" alt="pev2"><br>[dalibo/pev2](https://github.com/dalibo/pev2) | [feat: parse and show the "Single Copy" field of Gather nodes](https://github.com/dalibo/pev2/pull/979) | [@pgiraud](https://github.com/pgiraud) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix I/O statistics with NULL counters (follow-up to #96)](https://github.com/call518/MCP-PostgreSQL-Ops/pull/106) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/106#issuecomment-7604678061) <i>"Thanks for turning this around so quickly."</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [tests: allow integration tests against existing servers without Docker](https://github.com/call518/MCP-PostgreSQL-Ops/pull/100) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [docs: document PGSSLMODE and PGSSLROOTCERT for TLS connections](https://github.com/call518/MCP-PostgreSQL-Ops/pull/99) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Set package description and keep pre-commit out of runtime dependencies](https://github.com/call518/MCP-PostgreSQL-Ops/pull/98) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix hours_since_* values ignoring days](https://github.com/call518/MCP-PostgreSQL-Ops/pull/97) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix get_io_stats ordering when pg_stat_io counters are NULL](https://github.com/call518/MCP-PostgreSQL-Ops/pull/96) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Show pg_stat_statements millisecond columns as milliseconds](https://github.com/call518/MCP-PostgreSQL-Ops/pull/95) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Fix per-backend WAL query on PostgreSQL 18](https://github.com/call518/MCP-PostgreSQL-Ops/pull/94) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Make get_wal_status work on a standby](https://github.com/call518/MCP-PostgreSQL-Ops/pull/93) | [@call518](https://github.com/call518) | |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Quote schema and table names passed to size functions and regclass](https://github.com/call518/MCP-PostgreSQL-Ops/pull/92) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/92#issuecomment-7541525783) <i>"Spotting those takes real PostgreSQL operations experience, and your reproductions made every one of them quick to verify."</i> |
| <img src="https://img.shields.io/badge/agenda-database-1F6FEB?style=flat-square" alt="agenda"><br>[agenda/agenda](https://github.com/agenda/agenda) | [fix(agenda): release prefetched jobs when drain() finishes](https://github.com/agenda/agenda/pull/1819) | [@simllll](https://github.com/simllll) | 🙏 [@simllll](https://github.com/agenda/agenda/pull/1819#issuecomment-6850586896) <i>"Thanks for the fix."</i> |
| <img src="https://img.shields.io/badge/pg__repack-database-1F6FEB?style=flat-square" alt="pg_repack"><br>[reorg/pg_repack](https://github.com/reorg/pg_repack) | [Use format() and pg_catalog-qualified catalog tables in pg_repack.sql.in](https://github.com/reorg/pg_repack/pull/493) | [@za-arthur](https://github.com/za-arthur) |  |
| <img src="https://img.shields.io/badge/pgAdmin%204-database-1F6FEB?style=flat-square" alt="pgAdmin 4"><br>[pgadmin-org/pgadmin4](https://github.com/pgadmin-org/pgadmin4) | [docs: split Dashboard out of Tabbed Browser into its own page](https://github.com/pgadmin-org/pgadmin4/pull/10769) | [@dpage](https://github.com/dpage) |  |
| <img src="https://img.shields.io/badge/Patroni-database-1F6FEB?style=flat-square" alt="Patroni"><br>[patroni/patroni](https://github.com/patroni/patroni) | [Skip ensure_unique_name() with the Kubernetes DCS](https://github.com/patroni/patroni/pull/3770) | [@hughcapet](https://github.com/hughcapet) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Skip index checksum verification when --skip-indexes is used](https://github.com/mydumper/mydumper/pull/2394) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Honor --ignore-set when --optimize-keys=SKIP is used](https://github.com/mydumper/mydumper/pull/2392) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Handle SIGTERM and non-interactive SIGINT without holding locks or reporting success](https://github.com/mydumper/mydumper/pull/2391) | [@davidducos](https://github.com/davidducos) | 🙏 [@frankii91](https://github.com/mydumper/mydumper/pull/2391#issuecomment-6806876453) <i>"Thanks @ritojoao."</i> |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Fix table-level trigger checksum options](https://github.com/mydumper/mydumper/pull/2390) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/python--mysql--replication-database-1F6FEB?style=flat-square" alt="python-mysql-replication"><br>[julien-duponchelle/python-mysql-replication](https://github.com/julien-duponchelle/python-mysql-replication) | [fix: parse MariaDB 11.7 Q_GTID_FLAGS3 and Q_CHARACTER_SET_COLLATIONS status variables](https://github.com/julien-duponchelle/python-mysql-replication/pull/650) | [@dongwook-chan](https://github.com/dongwook-chan) | 🙏 [@dongwook-chan](https://github.com/julien-duponchelle/python-mysql-replication/pull/650#issuecomment-6793818463) <i>"Thanks for the focused fix and regression test."</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [fix: scope pg_class joins by schema in get_table_schema_info](https://github.com/call518/MCP-PostgreSQL-Ops/pull/82) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/82#issuecomment-6831483641) <i>"Thanks @ritojoao for the fix and the clear reproduction!"</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [fix: scope constraint lookups in get_table_schema_info to the table](https://github.com/call518/MCP-PostgreSQL-Ops/pull/83) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/83#issuecomment-6831484378) <i>"Nice work tracking this one down."</i> |
| <img src="https://img.shields.io/badge/MCP--PostgreSQL--Ops-database-1F6FEB?style=flat-square" alt="MCP-PostgreSQL-Ops"><br>[call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) | [Apply wait_event_type filter to get_wait_events session summary on PG 17+](https://github.com/call518/MCP-PostgreSQL-Ops/pull/84) | [@call518](https://github.com/call518) | 🙏 [@call518](https://github.com/call518/MCP-PostgreSQL-Ops/pull/84#issuecomment-6831485042) <i>"Good catch on the PG 17+ path drifting from the older one."</i> |
| <img src="https://img.shields.io/badge/pg__repack-database-1F6FEB?style=flat-square" alt="pg_repack"><br>[reorg/pg_repack](https://github.com/reorg/pg_repack) | [Cancel in-progress index builds on SIGINT with --jobs](https://github.com/reorg/pg_repack/pull/489) | [@za-arthur](https://github.com/za-arthur) | |
| <img src="https://img.shields.io/badge/ProxySQL-database-1F6FEB?style=flat-square" alt="ProxySQL"><br>[sysown/proxysql](https://github.com/sysown/proxysql) | [deps: remove stale pcre2 dir before re-extracting on rebuild](https://github.com/sysown/proxysql/pull/6622) | [@renecannao](https://github.com/renecannao) | 🙏 [@renecannao](https://github.com/sysown/proxysql/pull/6622#issuecomment-6861391153) <i>"Thank you for the PR !"</i> |
| <img src="https://img.shields.io/badge/community.postgresql-database-1F6FEB?style=flat-square" alt="community.postgresql"><br>[ansible-collections/community.postgresql](https://github.com/ansible-collections/community.postgresql) | [fix(postgresql_alter_system): compare with the pending value when a restart is required](https://github.com/ansible-collections/community.postgresql/pull/977) | [@hunleyd](https://github.com/hunleyd) | |
| <img src="https://img.shields.io/badge/Postgres%20Operator-database-1F6FEB?style=flat-square" alt="Postgres Operator"><br>[zalando/postgres-operator](https://github.com/zalando/postgres-operator) | [Fix logging and flag statements in the command line docs](https://github.com/zalando/postgres-operator/pull/3232) | [@FxKu](https://github.com/FxKu) | |
| <img src="https://img.shields.io/badge/Amazon%20DocumentDB%20tools-database-1F6FEB?style=flat-square" alt="Amazon DocumentDB tools"><br>[awslabs/amazon-documentdb-tools](https://github.com/awslabs/amazon-documentdb-tools) | [metrics-collector v2.5.2: report the observed data window, not only the requested period (#209)](https://github.com/awslabs/amazon-documentdb-tools/pull/232) | [@tmcallaghan](https://github.com/tmcallaghan) | |
| <img src="https://img.shields.io/badge/ProxySQL-database-1F6FEB?style=flat-square" alt="ProxySQL"><br>[sysown/proxysql](https://github.com/sysown/proxysql) | [fix(pgsql): accept application_name in startup options without locking the hostgroup](https://github.com/sysown/proxysql/pull/6608) | [@renecannao](https://github.com/renecannao) | |
| <img src="https://img.shields.io/badge/pg__partman-database-1F6FEB?style=flat-square" alt="pg_partman"><br>[pgpartman/pg_partman](https://github.com/pgpartman/pg_partman) | [Add test for monthly boundary with non-UTC timezone (#868)](https://github.com/pgpartman/pg_partman/pull/889) | [@keithf4](https://github.com/keithf4) | |
| <img src="https://img.shields.io/badge/pg__timetable-database-1F6FEB?style=flat-square" alt="pg_timetable"><br>[cybertec-postgresql/pg_timetable](https://github.com/cybertec-postgresql/pg_timetable) | [[*] reject unknown `BUILTIN` commands for tasks, fixes #868](https://github.com/cybertec-postgresql/pg_timetable/pull/876) | [@pashagolub](https://github.com/pashagolub) | |
| <img src="https://img.shields.io/badge/python--mysql--replication-database-1F6FEB?style=flat-square" alt="python-mysql-replication"><br>[julien-duponchelle/python-mysql-replication](https://github.com/julien-duponchelle/python-mysql-replication) | [Resume from the last committed GTID when the stream reconnects with auto_position](https://github.com/julien-duponchelle/python-mysql-replication/pull/652) | [@dongwook-chan](https://github.com/dongwook-chan) | |
| <img src="https://img.shields.io/badge/go--mysql-database-1F6FEB?style=flat-square" alt="go-mysql"><br>[go-mysql-org/go-mysql](https://github.com/go-mysql-org/go-mysql) | [replication: fix sign of legacy MYSQL_TYPE_TIME values](https://github.com/go-mysql-org/go-mysql/pull/1239) | [@lance6716](https://github.com/lance6716) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Fix #2366: concurrent --exec workers could abort with "pid not found"](https://github.com/mydumper/mydumper/pull/2401) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Remove ENCRYPTION='N' from CREATE TABLE when restoring into MariaDB](https://github.com/mydumper/mydumper/pull/2399) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/mydumper-database-1F6FEB?style=flat-square" alt="mydumper"><br>[mydumper/mydumper](https://github.com/mydumper/mydumper) | [Fix --hex-blob encoding non-binary TEXT columns](https://github.com/mydumper/mydumper/pull/2398) | [@davidducos](https://github.com/davidducos) | |
| <img src="https://img.shields.io/badge/pev2-database-1F6FEB?style=flat-square" alt="pev2"><br>[dalibo/pev2](https://github.com/dalibo/pev2) | [feat(ui): hint when execution time exceeds the root node time](https://github.com/dalibo/pev2/pull/978) | [@pgiraud](https://github.com/pgiraud) | |
| <img src="https://img.shields.io/badge/pgbadger-database-1F6FEB?style=flat-square" alt="pgbadger"><br>[darold/pgbadger](https://github.com/darold/pgbadger) | [Add permalink anchors to query and error entries in HTML report](https://github.com/darold/pgbadger/pull/891) | [@darold](https://github.com/darold) | |
| <img src="https://img.shields.io/badge/Postgres%20Operator-database-1F6FEB?style=flat-square" alt="Postgres Operator"><br>[zalando/postgres-operator](https://github.com/zalando/postgres-operator) | [Retry deprecation of removed team members on the next sync](https://github.com/zalando/postgres-operator/pull/3231) | [@FxKu](https://github.com/FxKu) | |
| <img src="https://img.shields.io/badge/Patroni-database-1F6FEB?style=flat-square" alt="Patroni"><br>[patroni/patroni](https://github.com/patroni/patroni) | [Document why --generate-config keeps pg_hba in the local config](https://github.com/patroni/patroni/pull/3777) | [@hughcapet](https://github.com/hughcapet) | |
| <img src="https://img.shields.io/badge/redis--operator-database-1F6FEB?style=flat-square" alt="redis-operator"><br>[OT-CONTAINER-KIT/redis-operator](https://github.com/OT-CONTAINER-KIT/redis-operator) | [fix(sentinel): apply updateStrategy and service annotations to the embedded Sentinel](https://github.com/OT-CONTAINER-KIT/redis-operator/pull/1974) | [@drivebyer](https://github.com/drivebyer) | |

</details>

**Em revisão** · 73 pull requests abertos em 44 projetos · [Todos os meus PRs](https://github.com/search?q=author%3Aritojoao+is%3Apr+-user%3Aritojoao&type=pullrequests)

Seleção de pull requests abertos, por área:

**PostgreSQL e ecossistema**

- [WAL-G](https://github.com/wal-g/wal-g/pull/2796): keep all timeline switches that fall into one WAL segment
- [pgBouncer](https://github.com/pgbouncer/pgbouncer/pull/1700): retry queued peer cancel requests
- [pgBouncer](https://github.com/pgbouncer/pgbouncer/pull/1710): send cancel requests to the host of the cancelled backend
- [pg_ivm](https://github.com/sraoss/pg_ivm/pull/189): fix error in `recalc_and_set_values()` for self-join IMMV with min/max
- [postgres_exporter](https://github.com/prometheus-community/postgres_exporter/pull/1456): stop waiting for stuck legacy queries at collection timeout
- [pg_partman](https://github.com/pgpartman/pg_partman/pull/886): copy exclusion constraints from the template table to child tables
- [pgroll](https://github.com/xataio/pgroll/pull/1057): fail `migrate` when a migration is already active
- [pg_cron](https://github.com/citusdata/pg_cron/pull/446): keep failed status when a worker job emits a warning after its error
- [pgBouncer](https://github.com/pgbouncer/pgbouncer/pull/1734): show `unix_socket_mode` in octal in `SHOW CONFIG`
- [pg_partman](https://github.com/pgpartman/pg_partman/pull/894): check for SIGTERM before the master BGW sleeps for its interval
- [libpg_query](https://github.com/pganalyze/libpg_query/pull/424): deparser: fix crash on empty enum labels in `ALTER TYPE ... ADD/RENAME VALUE`
- [pg_auto_failover](https://github.com/hapostgres/pg_auto_failover/pull/1202): fix PGconn leak in `pgsql_retry_open_connection`

**MySQL**

- [gh-ost](https://github.com/github/gh-ost/pull/1805): drop ghost table after successful instant DDL
- [WAL-G](https://github.com/wal-g/wal-g/pull/2777): skip binlogs covered by the backup on MySQL replay
- [ProxySQL](https://github.com/sysown/proxysql/pull/6781): round up `free_connections_pct` and keep at least one free connection

**Drivers**

- [psycopg](https://github.com/psycopg/psycopg/pull/1496): read special connection params from the pg_service file
- [asyncpg](https://github.com/MagicStack/asyncpg/pull/1407): fix COPY OUT losing data when a notice arrives between CopyData messages
- [node-postgres](https://github.com/brianc/node-postgres/pull/3860): pg-cursor: report an error that arrives after CommandComplete
- [PyMySQL](https://github.com/PyMySQL/PyMySQL/pull/1295): add timeout argument to `Connection.ping()`
- [aiomysql](https://github.com/aio-libs/aiomysql/pull/1102): add `binary_prefix` option to control the `_binary` prefix on bytes parameters

**Operadores e Kubernetes**

- [Postgres Operator](https://github.com/zalando/postgres-operator/pull/3236): sync connection pooler deployment when pod affinity changes
- [Percona XtraDB Cluster Operator](https://github.com/percona/percona-xtradb-cluster-operator/pull/2621): honor `s3.prefix` for PITR binlog collector and restore
- [Percona XtraDB Cluster Operator](https://github.com/percona/percona-xtradb-cluster-operator/pull/2680): keep user-defined handler in PXC and HAProxy probes
- [mariadb-operator](https://github.com/mariadb-operator/mariadb-operator/pull/2027): set S3 multipart part size to stay within 1000 parts
- [CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg/pull/11895): keep error messages in the JSON output of `status`

**Ferramentas**

- [pg_repack](https://github.com/reorg/pg_repack/pull/491): terminate pg_repack's own old backends in the cleanup callback
- [pgcopydb](https://github.com/dimitri/pgcopydb/pull/1082): fix `stream sentinel get --json` reporting startpos as endpos
- [awslabs/mcp](https://github.com/awslabs/mcp/pull/5092): resolve RDS MySQL/MariaDB instance by identifier alone
- [dynamodump](https://github.com/bchew/dynamodump/pull/373): decode nested binary values on restore
- [Liquibase](https://github.com/liquibase/liquibase/pull/8087): PostgreSQL: keep IDENTITY generation mode (ALWAYS / BY DEFAULT) in snapshot
- [pgcli](https://github.com/dbcli/pgcli/pull/1663): pass pg_service.conf SSL options to the connection

#### PostgreSQL core

- Coautor, com Yushi Ogiwara, de [xid_wraparound: Fix XID consumption accounting](https://github.com/postgres/postgres/commit/1b4abc23f), commit de Fujii Masao no master com backpatch para 19, 18 e 17.
- Autor de dez correções de bug no [commitfest PG20-4](https://commitfest.postgresql.org/63/):
  - [7812](https://commitfest.postgresql.org/patch/7812/): considera peso e prefixo ao comparar operandos de tsquery (BUG #19959)
  - [7813](https://commitfest.postgresql.org/patch/7813/): rejeita arquivos de WAL summary com chunks demais por fork de relação (BUG #19865)
  - [7814](https://commitfest.postgresql.org/patch/7814/): corrige lacuna nos WAL summaries numa troca de timeline em limite de página (BUG #19979), pronto para o committer
  - [7815](https://commitfest.postgresql.org/patch/7815/): mantém o estado de rollback de SET CONSTRAINTS após RELEASE SAVEPOINT (BUG #19782)
  - [7816](https://commitfest.postgresql.org/patch/7816/): não anexa índice de partição cuja deferrability difere da do pai (BUG #19818)
  - [7817](https://commitfest.postgresql.org/patch/7817/): não trata chave de DISTINCT/GROUP BY como única abaixo de um SRF (BUG #19696)
  - [7818](https://commitfest.postgresql.org/patch/7818/): corrige truncamento int32 do offset de fuso em interval no AT TIME ZONE (BUG #19677)
  - [7820](https://commitfest.postgresql.org/patch/7820/): corrige overflow int16 da distância de frase somada ao remover stopwords de tsquery (BUG #19678)
  - [7825](https://commitfest.postgresql.org/patch/7825/): evita que o cancelamento de query deixe ilegível uma tabela temporária ON COMMIT DELETE ROWS
  - [7829](https://commitfest.postgresql.org/patch/7829/): pg_dump: não reanexa uma partição com detach pendente
- Também reviso patches no commitfest e discuto na pgsql-hackers.

#### Projetos próprios

- [elasticache-ops-mcp](https://github.com/ritojoao/elasticache-ops-mcp): servidor MCP somente leitura para Amazon ElastiCache (Valkey, Redis OSS, Memcached). Deixa um assistente de IA olhar saúde, memória, comandos lentos e eventos da AWS de um cluster sem poder alterar nada. No [PyPI](https://pypi.org/project/elasticache-ops-mcp/). Licença MIT.
- [mcp-mysql-ops](https://github.com/ritojoao/mcp-mysql-ops): servidor MCP somente leitura para operação e monitoração de MySQL e MariaDB: sessões, locks, statements lentos, replicação, backups e upgrades. No [PyPI](https://pypi.org/project/mysql-ops-mcp/). Licença MIT.
- [mysql_partman](https://github.com/ritojoao/mysql_partman): gerenciador de partições para MySQL em SQL puro, no modelo do pg_partman: premake, retenção e adoção online de tabelas existentes. Licença Apache-2.0.


Sempre topo uma boa conversa sobre banco de dados em produção.

</details>
