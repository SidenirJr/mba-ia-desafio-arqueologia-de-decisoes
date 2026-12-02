# ADR-003: Multi-tenancy por schema PostgreSQL separado por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO), com orientação jurídica do advogado Dr. Otávio
- **Superseded by:** [ADR-012](ADR-012-multitenancy-schema-unico-com-tenant-id.md)
- **Relates to:** [ADR-002](ADR-002-postgresql-como-banco-de-dados-principal.md)

## Contexto

A Horalis nasceu como um SaaS para atender múltiplas clínicas (três clínicas parceiras no MVP, com perspectiva de crescimento) armazenando dados de saúde de pacientes, classificados como dados sensíveis pela LGPD.

Na reunião de kickoff de 2019-04-02 (`contexto/atas/2019-04-02-kickoff-tecnico.md`), Helena Duarte apresentou a orientação do advogado da empresa (Dr. Otávio): isolar os dados de cada clínica da forma mais forte viável para evitar que um erro de programação expusesse pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema PostgreSQL por clínica (`clinica_<slug>`) dentro do mesmo banco**
   - **Prós:** Separação estrutural das tabelas de cada clínica; uma consulta sem filtro explícito não consegue enxergar registros de outra clínica; atende diretamente à orientação jurídica ligada à LGPD sem exigir um servidor ou banco separado por cliente.
   - **Contras:** Exige mecanismos próprios para criar schemas de novas clínicas, alternar o `search_path` a cada requisição e executar migrations em todos os schemas.

2. **Banco único com tabela compartilhada e coluna `clinica_id` filtrada nas consultas**
   - **Prós:** Migrations únicas e estrutura convencional no Laravel.
   - **Contras:** Risco de vazamento de dados entre clínicas caso qualquer consulta omitisse o filtro por `clinica_id`. **Descartada.**

## Decisão

Adotar isolamento multi-tenant com **um schema PostgreSQL por clínica (`clinica_<slug>`)** dentro do mesmo banco de dados, mantendo no schema `public` apenas as tabelas compartilhadas (`tenants`, com o nome do schema de cada clínica, e `users`).

A implementação contemplou:

- tabela `tenants` e serviço `GerenciadorSchemas` (`3b304c1`, `7a4da6a`) para criação de schemas e alternância do `search_path` da conexão PostgreSQL para `[$tenant->schema, 'public']` (e retorno a `public`);
- middleware `DefinirSchemaTenant` (`app/Http/Middleware/DefinirSchemaTenant.php`, `7a4da6a`) para definir o schema da requisição conforme a clínica do usuário autenticado;
- separação das migrations específicas das clínicas em `database/migrations/tenant` (`7a4da6a`), aplicadas a todos os schemas pelo comando `php artisan tenants:migrate` (`app/Console/Commands/TenantsMigrate.php`, `797ec44`);
- comando `php artisan tenants:criar` (`app/Console/Commands/CriarTenant.php`, `47031f4`) para cadastrar uma clínica, criar e migrar seu schema e criar seu usuário administrador.

Em maio/junho de 2022, após o incidente de deploy de 2022-04-12, esta decisão foi substituída pelo modelo de schema único com `tenant_id` e escopo global ([ADR-012](ADR-012-multitenancy-schema-unico-com-tenant-id.md)), sendo a estrutura de schema por clínica removida do código no commit `827b1b7`.

## Consequências

### Positivas

- Entregou isolamento forte no nível de schema: consultas sem filtro de clínica ficavam restritas ao schema ativo no `search_path`, mitigando o risco de vazamento acidental apontado na orientação sobre LGPD.
- Operou sem atritos severos enquanto a base de clientes era pequena (em 2020, com cerca de 60 clínicas, migrations levavam cerca de 10 minutos, conforme `docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- O tempo de execução sequencial do `tenants:migrate` cresceu linearmente com o número de clínicas. Em `2022-04-12`, com 380 schemas, a release 2.14 (adição da coluna `convenio` e índice em `agendamentos`) levou aproximadamente 5h30 (das 10h12 às 15h44) para migrar todos os schemas (`docs/postmortems/2022-04-12-deploy-travado.md`, commit `a3612e0`).
- Como o código novo entrava antes do término da migration de todos os schemas, o sistema operava em estado misto: clínicas ainda não migradas receberam erro 500 no painel Blade, na API do app do paciente e na fila de lembretes (cerca de 1.900 lembretes atrasados, 300 não enviados e 112 chamados de suporte no incidente de 2022-04-12).
- Rollbacks em deploys parciais tornaram-se inviáveis na prática, pois desfazer migrations schema por schema implicaria o mesmo tempo elevado e o mesmo estado misto.
- Aumentou a complexidade de desenvolvimento e operação: necessidade de separar migrations manualmente em `database/migrations/tenant` (sob risco de criar tabelas apenas em `public`, conforme `docs/ARQUITETURA.md`), gerenciar troca de schema em comandos, jobs e requisições de API, além de elevar o volume de metadados e conexões no RDS (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

## Evidências

### Commits

- `3b304c1` (`2019-05-06`) — criação da tabela `tenants`, model `Tenant` e início de `GerenciadorSchemas`.
- `7a4da6a` (`2019-05-08`) — separação das migrations das clínicas em `database/migrations/tenant`, implementação do `search_path` em `GerenciadorSchemas` e middleware `DefinirSchemaTenant`.
- `797ec44` (`2019-05-10`) — criação do comando `tenants:migrate`.
- `47031f4` (`2019-05-17`) — criação do comando `tenants:criar`.
- `a3612e0` (`2022-04-14`) — registro do postmortem do deploy travado de 2022-04-12.
- `827b1b7` (`2022-06-28`) — remoção do modelo de schema por clínica após a unificação em schema único.

### Arquivos do repositório

- `database/migrations/2019_05_06_140000_create_tenants_table.php`
- `app/Tenancy/GerenciadorSchemas.php`
- `app/Http/Middleware/DefinirSchemaTenant.php`
- `app/Console/Commands/TenantsMigrate.php`
- `app/Console/Commands/CriarTenant.php`
- `database/migrations/tenant/2019_04_18_171000_create_agendamentos_table.php`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção "3. Dados das clínicas e LGPD" (orientação do Dr. Otávio, escolha por schema por clínica e descarte de `clinica_id`).
- `docs/ARQUITETURA.md` — seção "Banco de dados e clínicas" (funcionamento de `public`, `clinica_<slug>`, `DefinirSchemaTenant`, `tenants:migrate` e `tenants:criar`).
- `docs/postmortems/2022-04-12-deploy-travado.md` — análise detalhada do incidente de 5h30 com 380 schemas.
- `contexto/slack/arquitetura.md` — mensagens de 2019-05-14 (validação do middleware e `tenants:migrate`) e de 2022-04-12 a 2022-04-20 (incidente e acompanhamento).
- `contexto/atas/2022-05-20-reuniao-tenancy.md` — avaliação posterior que levou à substituição deste modelo.
