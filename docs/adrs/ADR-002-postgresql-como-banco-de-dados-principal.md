# ADR-002: PostgreSQL como banco de dados relacional principal

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO) — **Needs Input** para confirmar se houve deliberação prévia com Juliana Prado ou Helena Duarte antes da reunião de kickoff de 2019-04-02.
- **Relates to:** [ADR-003](ADR-003-multitenancy-schema-por-clinica.md), [ADR-014](ADR-014-rejeicao-busca-pacientes-scout-meilisearch.md)

## Contexto

Para o lançamento do MVP da Horalis em 2019, a aplicação necessitava de um banco de dados relacional para persistir informações de clínicas, usuários, profissionais, serviços, disponibilidades, bloqueios, pacientes e agendamentos.

Na ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`), a escolha do banco de dados aparece apenas como item já previamente definido por Rafael Lima: *"Banco: Postgres (o Rafael já deixou configurado)"*. No dia anterior à reunião, o commit inicial `c5c258b` (`2019-04-01`) já incluía o serviço `postgres:11` em `docker-compose.yml` e a configuração `DB_CONNECTION=pgsql` em `.env.example`.

**Needs Input:** As fontes do repositório (atas, Slack, e-mails, documentação e histórico do git) não registram os motivos técnicos ou operacionais que levaram à escolha do PostgreSQL em vez de outro SGBD relacional (por exemplo, experiência prévia da equipe, requisitos de recursos do banco ou custo na hospedagem inicial).

## Opções consideradas

1. **PostgreSQL**
   - Já provisionado por Rafael Lima antes da reunião de kickoff e adotado como SGBD principal.

2. **Needs Input:** As fontes não informam quais alternativas de banco de dados (como MySQL, MariaDB ou outro SGBD) foram avaliadas nem quais critérios teriam levado ao seu descarte.

## Decisão

Adotar o **PostgreSQL** como banco de dados relacional principal da Horalis, configurado pela conexão `pgsql` em `config/database.php` e `.env.example`, e provisionado no ambiente de desenvolvimento em `docker-compose.yml`.

Ao longo do histórico do projeto, o PostgreSQL permaneceu como banco de dados principal: começou na versão 11 no ambiente local (`c5c258b`), foi migrado em produção da VPS única para instância gerenciada Amazon RDS em junho de 2021 (`contexto/slack/arquitetura.md`), e evoluiu em versões principais até o PostgreSQL 16 (`c83bd4a`).

## Consequências

### Positivas

- Viabilizou o modelo inicial de multi-tenancy por schemas separados (`clinica_<slug>` com troca de `search_path`, registrado na [ADR-003](ADR-003-multitenancy-schema-por-clinica.md)).
- Permaneceu como único motor de consulta e busca de pacientes após o descarte do experimento com Laravel Scout e Meilisearch em junho de 2023 ([ADR-014](ADR-014-rejeicao-busca-pacientes-scout-meilisearch.md)), evitando a manutenção de um serviço adicional de busca.
- Suportou a evolução do ambiente da VPS inicial para RDS gerenciado na AWS e atualizações até a versão 16 (`c83bd4a`) sem troca de tecnologia de banco de dados.

### Negativas

- Quando combinado com o modelo de um schema por clínica (380 schemas em 2022), gerou crescimento no volume de metadados, pressão sobre limites de conexões no RDS e longas janelas de migration (`docs/postmortems/2022-04-12-deploy-travado.md` e `contexto/atas/2022-05-20-reuniao-tenancy.md`), fatores que motivaram a mudança do modelo de multi-tenancy (e não do SGBD).
- A execução do servidor PostgreSQL em UTC (`now()`) combinada com agendamentos armazenados no horário de Brasília causou o incidente de novembro de 2022 em que lembretes foram enfileirados 3 horas adiantados (`contexto/slack/geral.md`).
- **Needs Input:** Não há registro nas fontes de desvantagens ou trade-offs ponderados no momento da escolha inicial em abril de 2019.

## Evidências

### Commits

- `c5c258b` (`2019-04-01`) — configuração inicial do PostgreSQL 11 em `docker-compose.yml`, `.env.example` (`DB_CONNECTION=pgsql`) e `config/database.php`.
- `c83bd4a` (`2024-05-14`) — atualização do serviço `postgres` para `postgres:16-alpine` em `docker-compose.yml`.

### Arquivos do repositório

- `docker-compose.yml`
- `config/database.php`
- `.env.example`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção "2. Stack e forma de construir o sistema" (*"Banco: Postgres (o Rafael já deixou configurado)"*).
- `docs/ARQUITETURA.md` — seção "Banco de dados e clínicas" (confirmação do uso de PostgreSQL).
- `contexto/slack/arquitetura.md` — registro da migração para Amazon RDS em 2021-06-07 e manutenção do RDS em 2024-02-07.
- `contexto/slack/geral.md` — incidente de fuso horário (`now()` do Postgres em UTC) em 2022-11-08 e confirmação da permanência da busca no banco em 2023-06-06.
- `docs/postmortems/2022-04-12-deploy-travado.md` — contexto de infraestrutura com PostgreSQL gerenciado na AWS (RDS).
- `contexto/atas/2022-05-20-reuniao-tenancy.md` — menção ao limite de conexões e metadados no RDS com 380 schemas.
