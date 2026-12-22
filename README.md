### Hi, I'm Rito 👋

**Staff Database Reliability Engineer.** I keep databases fast, boring and recoverable, and turn the work around them into self-service.

PostgreSQL · MySQL/Aurora · DynamoDB · MongoDB/DocumentDB · Airflow · Backstage · Python

[Português](https://github.com/ritojoao/ritojoao/blob/main/README.pt-BR.md)

#### PostgreSQL core

- Co-author, with Yushi Ogiwara, of [xid_wraparound: Fix XID consumption accounting](https://github.com/postgres/postgres/commit/1b4abc23f), committed by Fujii Masao and backpatched to 19, 18 and 17.
- Author of ten bug fixes in the [PG20-4 commitfest](https://commitfest.postgresql.org/63/): tsquery, WAL summaries, partitioned indexes, the planner and `pg_dump`.
- I also review patches and discuss them on pgsql-hackers.

#### Open source

**43 pull requests merged in other people's projects**

| Project | Merged | What |
|---|---|---|
| [mydumper/mydumper](https://github.com/mydumper/mydumper/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 8 | signal handling without held locks or false success, `--hex-blob`, collation on rename, trigger checksums |
| [sysown/proxysql](https://github.com/sysown/proxysql/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 3 | `application_name` no longer locks the hostgroup, free connection pool sizing, rebuild fix |
| [reorg/pg_repack](https://github.com/reorg/pg_repack/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | cancel parallel index builds on SIGINT, qualified catalog names |
| [patroni/patroni](https://github.com/patroni/patroni/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | Kubernetes DCS fix, `pg_hba` documentation |
| [zalando/postgres-operator](https://github.com/zalando/postgres-operator/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | retry member deprecation, docs |
| [julien-duponchelle/python-mysql-replication](https://github.com/julien-duponchelle/python-mysql-replication/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | GTID resume on reconnect, MariaDB 11.7 events |
| [dalibo/pev2](https://github.com/dalibo/pev2/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | Gather "Single Copy" field, execution time hint |
| [call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 13 | PostgreSQL 17/18 fixes, standby support, schema scoping |

Also merged in [pgAdmin 4](https://github.com/pgadmin-org/pgadmin4/pull/10769) · [pg_partman](https://github.com/pgpartman/pg_partman/pull/889) · [go-mysql](https://github.com/go-mysql-org/go-mysql/pull/1239) · [pgBadger](https://github.com/darold/pgbadger/pull/891) · [pg_timetable](https://github.com/cybertec-postgresql/pg_timetable/pull/876) · [redis-operator](https://github.com/OT-CONTAINER-KIT/redis-operator/pull/1974) · [community.postgresql](https://github.com/ansible-collections/community.postgresql/pull/977) · [amazon-documentdb-tools](https://github.com/awslabs/amazon-documentdb-tools/pull/232) · [agenda](https://github.com/agenda/agenda/pull/1819).

[All my upstream PRs, including the ones in review](https://github.com/search?q=author%3Aritojoao+is%3Apr+-user%3Aritojoao&type=pullrequests)

#### At work

- Migrated 280+ production MySQL databases from RDS to Aurora: cutover under 5 minutes, rollback by reverse replication, about 40% lower cost ([AWS blog](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/)).
- Led an internal developer portal with 40+ self-service capabilities used by 4 teams, cutting database provisioning from days to minutes.
- Run database maintenance as Airflow DAGs with AI agents in the loop.
- Fixed DynamoDB throttling on a hot path by splitting reads and writes (CQRS).

#### My tools

- [elasticache-ops-mcp](https://github.com/ritojoao/elasticache-ops-mcp): read-only MCP server for Amazon ElastiCache
- [mysql-ops-mcp](https://github.com/ritojoao/mysql-ops-mcp): read-only MCP server for MySQL and MariaDB operations ([PyPI](https://pypi.org/project/mysql-ops-mcp/))
- [mysql_partman](https://github.com/ritojoao/mysql_partman): partition manager for MySQL in pure SQL, modelled on pg_partman

#### Writing and talks

- [Nuvemshop with Amazon Aurora: migration with rollback and lower cost](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/) · AWS Blog, Nov 2025, co-author (in Portuguese)
- TDC São Paulo 2026: [AI-Driven DBRE Platform](https://thedevconf.com/tdc/2026/sao-paulo/trilha-ai-code-e-automacao)
- TDC São Paulo 2024: [CQRS: lower cost and better performance in the cloud](https://thedevconf.com/tdc/2024/sao-paulo/trilha-microservices)
- [All TDC talks](https://thedevconf.com/palestrante/joaorito) · [Answers on AWS re:Post](https://repost.aws/community/users/USAU0lQ_HCTcWesyNlS-K8Ag)

#### Certifications

AWS Solutions Architect Professional · Astronomer DAG Authoring for Apache Airflow 3 · AWS Database Specialty (2023-2026) · MongoDB skill badges ([Credly](https://www.credly.com/users/joao-victor-carvalho-rito/badges))
