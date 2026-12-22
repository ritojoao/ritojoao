### Oi, sou o Rito 👋

**Staff Database Reliability Engineer.** Mantenho bancos de dados rápidos, previsíveis e recuperáveis, e transformo o trabalho em volta deles em self-service.

PostgreSQL · MySQL/Aurora · DynamoDB · MongoDB/DocumentDB · Airflow · Backstage · Python

[English](https://github.com/ritojoao/ritojoao/blob/main/README.md)

#### Core do PostgreSQL

- Coautor, com Yushi Ogiwara, de [xid_wraparound: Fix XID consumption accounting](https://github.com/postgres/postgres/commit/1b4abc23f), commitado por Fujii Masao e levado para as versões 19, 18 e 17.
- Autor de dez correções de bugs no [PG20-4 commitfest](https://commitfest.postgresql.org/63/): tsquery, WAL summaries, índices particionados, planner e `pg_dump`.
- Também reviso patches e participo das discussões na pgsql-hackers.

#### Open source

**43 pull requests aceitos em projetos de terceiros**

| Projeto | Aceitos | O quê |
|---|---|---|
| [mydumper/mydumper](https://github.com/mydumper/mydumper/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 8 | tratamento de sinal sem lock preso nem falso sucesso, `--hex-blob`, collation no rename, checksum de triggers |
| [sysown/proxysql](https://github.com/sysown/proxysql/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 3 | `application_name` não trava mais o hostgroup, tamanho do pool de conexões livres, correção de rebuild |
| [reorg/pg_repack](https://github.com/reorg/pg_repack/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | cancela índices paralelos no SIGINT, catálogos qualificados |
| [patroni/patroni](https://github.com/patroni/patroni/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | correção no DCS Kubernetes, documentação do `pg_hba` |
| [zalando/postgres-operator](https://github.com/zalando/postgres-operator/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | nova tentativa de depreciar membros, docs |
| [julien-duponchelle/python-mysql-replication](https://github.com/julien-duponchelle/python-mysql-replication/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | retomada por GTID ao reconectar, eventos do MariaDB 11.7 |
| [dalibo/pev2](https://github.com/dalibo/pev2/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 2 | campo "Single Copy" do Gather, aviso de tempo de execução |
| [call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops/pulls?q=is%3Apr+author%3Aritojoao+is%3Amerged) | 13 | correções no PostgreSQL 17/18, suporte a standby, escopo por schema |

Também aceitos em [pgAdmin 4](https://github.com/pgadmin-org/pgadmin4/pull/10769) · [pg_partman](https://github.com/pgpartman/pg_partman/pull/889) · [go-mysql](https://github.com/go-mysql-org/go-mysql/pull/1239) · [pgBadger](https://github.com/darold/pgbadger/pull/891) · [pg_timetable](https://github.com/cybertec-postgresql/pg_timetable/pull/876) · [redis-operator](https://github.com/OT-CONTAINER-KIT/redis-operator/pull/1974) · [community.postgresql](https://github.com/ansible-collections/community.postgresql/pull/977) · [amazon-documentdb-tools](https://github.com/awslabs/amazon-documentdb-tools/pull/232) · [agenda](https://github.com/agenda/agenda/pull/1819).

[Todos os meus PRs upstream, incluindo os em revisão](https://github.com/search?q=author%3Aritojoao+is%3Apr+-user%3Aritojoao&type=pullrequests)

#### No trabalho

- Migrei mais de 280 bancos MySQL de produção do RDS para o Aurora: cutover abaixo de 5 minutos, rollback por replicação reversa, custo cerca de 40% menor ([blog da AWS](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/)).
- Liderei um portal interno com mais de 40 capacidades self-service usado por 4 times, levando o provisionamento de banco de dias para minutos.
- Rodo manutenção de banco como DAGs do Airflow, com agentes de IA no fluxo.
- Resolvi throttling do DynamoDB num caminho crítico separando leitura e escrita (CQRS).

#### Minhas ferramentas

- [elasticache-ops-mcp](https://github.com/ritojoao/elasticache-ops-mcp): servidor MCP somente leitura para Amazon ElastiCache
- [mcp-mysql-ops](https://github.com/ritojoao/mcp-mysql-ops): servidor MCP somente leitura para operação de MySQL e MariaDB ([PyPI](https://pypi.org/project/mysql-ops-mcp/))
- [mysql_partman](https://github.com/ritojoao/mysql_partman): gerenciador de partições para MySQL em SQL puro, inspirado no pg_partman

#### Textos e palestras

- [Nuvemshop com Amazon Aurora: migração com rollback e menor custo](https://aws.amazon.com/pt/blogs/aws-brasil/nuvemshop-com-amazon-aurora-migracao-com-rollback-e-menor-custo/) · blog da AWS, nov/2025, coautor
- TDC São Paulo 2026: [AI-Driven DBRE Platform](https://thedevconf.com/tdc/2026/sao-paulo/trilha-ai-code-e-automacao)
- TDC São Paulo 2024: [CQRS: como reduzir custos e aumentar performance na cloud](https://thedevconf.com/tdc/2024/sao-paulo/trilha-microservices)
- [Todas as palestras no TDC](https://thedevconf.com/palestrante/joaorito) · [Respostas no AWS re:Post](https://repost.aws/community/users/USAU0lQ_HCTcWesyNlS-K8Ag)

#### Certificações

AWS Solutions Architect Professional · Astronomer DAG Authoring for Apache Airflow 3 · AWS Database Specialty (2023-2026) · MongoDB skill badges ([Credly](https://www.credly.com/users/joao-victor-carvalho-rito/badges))
