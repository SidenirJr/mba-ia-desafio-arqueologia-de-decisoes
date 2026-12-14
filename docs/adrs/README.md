# Registro de Decisões Arquiteturais (ADRs) — Horalis

Este diretório reúne as **Architecture Decision Records (ADRs)** reconstruídas da plataforma **Horalis** no período de **2019 a 2025**, a partir do código-fonte, do histórico completo do Git e dos rastros documentais preservados (`docs/ARQUITETURA.md`, `docs/postmortems/` e `contexto/`).

### Convenções adotadas

- **Status:**
  - `Accepted` — decisão vigente no estado atual (`HEAD`) do sistema.
  - `Superseded` — decisão que entrou em vigor no passado e foi formalmente substituída por outra ADR.
- **`Needs Input`:** marcação explícita utilizada sempre que o código, o histórico do Git e os rastros não respondem ao porquê, às alternativas avaliadas ou a algum detalhe de governança de uma decisão — evitando suposições não comprovadas.

## Linha do tempo das ADRs

| Nº | Título | Status | Data | Relações |
|----|--------|--------|------|----------|
| ADR-001 | [Monólito Laravel com Blade](ADR-001-monolito-laravel-com-blade.md) | `Accepted` | 2019-04-01 | `Relates to` [ADR-006](ADR-006-api-rest-versionada-no-monolito.md), [ADR-013](ADR-013-eventos-de-dominio-para-mudanca-de-status.md) |
| ADR-002 | [PostgreSQL como banco de dados principal](ADR-002-postgresql-como-banco-de-dados-principal.md) | `Accepted` | 2019-04-01 | `Relates to` [ADR-003](ADR-003-multitenancy-schema-por-clinica.md) |
| ADR-003 | [Multi-tenancy com schema por clínica](ADR-003-multitenancy-schema-por-clinica.md) | `Superseded` | 2019-04-02 | `Relates to` [ADR-002](ADR-002-postgresql-como-banco-de-dados-principal.md); `Superseded by` [ADR-012](ADR-012-multitenancy-schema-unico-com-tenant-id.md) |
| ADR-004 | [Fila assíncrona com Redis para lembretes](ADR-004-fila-assincrona-redis-para-lembretes.md) | `Accepted` | 2020-02-12 | — |
| ADR-005 | [Abstração `CanalLembrete` e envio de SMS via Twilio](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md) | `Accepted` | 2020-03-10 | `Depends on` [ADR-004](ADR-004-fila-assincrona-redis-para-lembretes.md); `Amended by` [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md) |
| ADR-006 | [API REST versionada no monólito (`/api/v1`)](ADR-006-api-rest-versionada-no-monolito.md) | `Accepted` | 2021-02-17 | `Relates to` [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| ADR-007 | [Autenticação da API com Laravel Sanctum](ADR-007-autenticacao-api-com-laravel-sanctum.md) | `Accepted` | 2021-02-18 | `Depends on` [ADR-006](ADR-006-api-rest-versionada-no-monolito.md); `Relates to` [ADR-012](ADR-012-multitenancy-schema-unico-com-tenant-id.md) |
| ADR-008 | [Migração da VPS única para infraestrutura gerenciada na AWS](ADR-008-migracao-vps-para-aws-stateless.md) | `Accepted` | 2021-06-07 | — |
| ADR-009 | [Anexos no Amazon S3 com URLs pré-assinadas](ADR-009-anexos-no-s3-com-urls-pre-assinadas.md) | `Accepted` | 2021-08-10 | `Depends on` [ADR-008](ADR-008-migracao-vps-para-aws-stateless.md) |
| ADR-010 | [Sessões e cache no Redis](ADR-010-sessoes-e-cache-no-redis.md) | `Accepted` | 2021-08-10 | `Depends on` [ADR-004](ADR-004-fila-assincrona-redis-para-lembretes.md), [ADR-008](ADR-008-migracao-vps-para-aws-stateless.md) |
| ADR-011 | [Criptografia em nível de campo para CPF e notas clínicas com `cpf_hash`](ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md) | `Accepted` | 2022-05-04 | — |
| ADR-012 | [Multi-tenancy em schema único com `tenant_id`](ADR-012-multitenancy-schema-unico-com-tenant-id.md) | `Accepted` | 2022-05-20 | `Supersedes` [ADR-003](ADR-003-multitenancy-schema-por-clinica.md); `Depends on` [ADR-011](ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md); `Relates to` [ADR-007](ADR-007-autenticacao-api-com-laravel-sanctum.md) |
| ADR-013 | [Eventos de domínio internos para mudança de status de agendamento](ADR-013-eventos-de-dominio-para-mudanca-de-status.md) | `Accepted` | 2022-10-04 | `Relates to` [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| ADR-014 | [WhatsApp Cloud API como canal principal com fallback para SMS](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md) | `Accepted` | 2023-09-12 | `Amends` [ADR-005](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md) |

## Grafo de relações

```mermaid
flowchart LR
    ADR001["ADR-001: Monólito Laravel com Blade"]
    ADR002["ADR-002: PostgreSQL principal"]
    ADR003["ADR-003: Schema por clínica (Superseded)"]
    ADR004["ADR-004: Fila assíncrona Redis"]
    ADR005["ADR-005: CanalLembrete e SMS Twilio"]
    ADR006["ADR-006: API REST /api/v1"]
    ADR007["ADR-007: Autenticação Sanctum"]
    ADR008["ADR-008: Migração VPS para AWS"]
    ADR009["ADR-009: Anexos no S3 pré-assinados"]
    ADR010["ADR-010: Sessões e cache no Redis"]
    ADR011["ADR-011: Criptografia de campos e cpf_hash"]
    ADR012["ADR-012: Schema único com tenant_id"]
    ADR013["ADR-013: Eventos de domínio de status"]
    ADR014["ADR-014: WhatsApp Cloud API + fallback SMS"]

    ADR006 -->|relates to| ADR001
    ADR013 -->|relates to| ADR001
    ADR003 -->|relates to| ADR002
    ADR012 -->|supersedes| ADR003
    ADR005 -->|depends on| ADR004
    ADR010 -->|depends on| ADR004
    ADR014 -->|amends| ADR005
    ADR007 -->|depends on| ADR006
    ADR009 -->|depends on| ADR008
    ADR010 -->|depends on| ADR008
    ADR012 -->|depends on| ADR011
    ADR012 -->|relates to| ADR007
```

## Candidatos avaliados que não viraram ADR

Para separar decisões arquiteturais de mudanças rotineiras, cada candidato abaixo foi avaliado segundo a **regra dos 3 Es** — uma decisão pede ADR apenas quando é simultaneamente **Estrutural** (afeta fronteiras, topologia, contratos ou atributos de qualidade de forma significativa), **Evidente** (tem consequências e trade-offs claros que um novo integrante precisa entender) e **Estável** (não é ajuste tático, pontual ou de reversão trivial):

1. **Troca de `php-cs-fixer` por Laravel Pint**
   - **Evidências:** commits `d179407` e `97ab0bf` (`2023-01-10`); `contexto/slack/geral.md` (`2023-01-10`).
   - **Por que não virou ADR (3 Es):** Não é **Estrutural** nem **Estável** — trata-se de ferramenta de formatação de código em tempo de desenvolvimento, sem impacto na arquitetura em produção e facilmente reversível.

2. **Upgrades rotineiros de framework, linguagem e runtime (Laravel 5.8 → 10, PHP 7.3 → 8.2, PostgreSQL 11 → 16, Redis 5 → 7)**
   - **Evidências:** commits `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `3962b4f`, `c83bd4a`; `contexto/slack/arquitetura.md` (`2023-07-05`, onde Rafael Lima confirma: *"nada, só dependência"*).
   - **Por que não virou ADR (3 Es):** Não são **Estruturais** — mantêm intactos a stack, os contratos e a topologia decididos nas ADRs de fundação, constituindo manutenção evolutiva esperada do ciclo de vida das dependências.

3. **Hotfix de fuso horário nos lembretes (envio 3h adiantado)**
   - **Evidências:** commit `81c9949` (`2022-11-08`); `contexto/slack/geral.md` (`2022-11-08`).
   - **Por que não virou ADR (3 Es):** Não é **Estrutural** nem representa escolha entre alternativas arquiteturais — foi a correção de um bug introduzido na reescrita de `lembretes:enfileirar` ao comparar `now()` em UTC do PostgreSQL com horários salvos em horário de Brasília.

4. **Ajuste de timeout, tentativas (`tries`) e `backoff` dos jobs e do worker de lembretes**
   - **Evidências:** commit `83763e2` (`2024-03-12`); `contexto/slack/arquitetura.md` (`2024-03-12`).
   - **Por que não virou ADR (3 Es):** Não é **Estrutural** nem **Estável** — é sintonia fina operacional de parâmetros de resiliência (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`, `--timeout=60`) dentro da arquitetura de fila já decidida na [ADR-004](ADR-004-fila-assincrona-redis-para-lembretes.md).

5. **Refatoração interna do serviço `App\Agenda\Disponibilidade`**
   - **Evidências:** commits `e3b2252`, `a09664a` (`2025-01-21` e `2025-01-23`) e `8cd4f7d` (`2025-02-18`).
   - **Por que não virou ADR (3 Es):** Não é **Estrutural** — reorganiza código duplicado de cálculo de horários livres entre painel web e API v1 em uma classe interna do monólito, sem mudar fronteiras de sistema, persistência ou contratos públicos.

6. **Evoluções funcionais incrementais de domínio (`faltou`/`realizado`, `convenio`, `link_teleconsulta`)**
   - **Evidências:** commits `fc66a73` (`2020-10-07`), `bc6e413` (`2022-04-11`) e `e28ebbc` (`2020-03-24`).
   - **Por que não virou ADR (3 Es):** Não são **Estruturais** — são acréscimos de atributos e estados de negócio dentro do modelo de dados já estabelecido, sem implicar trade-off arquitetural (mesmo tendo sido `convenio` o gatilho acidental do incidente de `2022-04-12`).

7. **Melhorias de experiência de desenvolvimento (DX) e ambiente local Docker**
   - **Evidências:** commits `eff7ee9` (entrypoint com espera ao Postgres e auto-migrate/seed), `23ac85a` (substituição de MinIO por S3Mock local com criação automática de bucket), `5bedfc9` (banco separado `horalis_test`) e `989d7cc` (pinagem de tags das imagens); `contexto/slack/arquitetura.md` (`2025-03-11`).
   - **Por que não virou ADR (3 Es):** Não são **Estruturais** nem **Estáveis** — restringem-se à conveniência do ambiente local de desenvolvimento e testes, sem impacto na arquitetura de produção e facilmente ajustáveis.

8. **Ajustes visuais de layout/CSS no painel e ativação de compressão gzip no Nginx**
   - **Evidências:** commits `6bf72e2` (`2020-11-04`), `034da54` (`2025-08-12`) e `239b90b` (`2024-11-12`).
   - **Por que não virou ADR (3 Es):** Não são **Estruturais** nem **Evidentes** em termos de trade-off arquitetural — representam ajustes cosméticos de interface e configuração padrão de servidor web trivialmente reversíveis.

9. **Prova de conceito de busca de pacientes com Laravel Scout + Meilisearch (revertida)**
   - **Evidências:** commits `a08461f`, `0494bd3` e `8629f57` (`2023-05-16` a `2023-05-18`, introdução da prova de conceito) e `a9de541`, `307e564` e `c99efbb` (`2023-06-06`, reversão integral na `main`); `contexto/slack/geral.md` (proposta em `2023-05-09`, incidente de índice desatualizado na clínica Serra Azul em `2023-05-24`, reversão em `2023-06-06` e desligamento do container em `2023-06-07`).
   - **Por que não virou ADR (3 Es):** Não é **Estrutural** nem **Estável** — foi um experimento temporário, autorizado com prazo de duas semanas para avaliação, que nunca permaneceu no código: `laravel/scout`, `meilisearch/meilisearch-php`, `config/scout.php`, a trait `Searchable` e o serviço `meilisearch` do `docker-compose.yml` foram removidos, e a busca de pacientes seguiu no PostgreSQL ([ADR-002](ADR-002-postgresql-como-banco-de-dados-principal.md)) via `ilike` por nome (`PacienteController::index`) e `cpf_hash` por CPF (`PacienteController::busca`). O motivo da reversão (custo operacional de um serviço stateful adicional sem ganho prático para ~30 mil pacientes na maior clínica) é registrado aqui apenas como contexto, não como decisão arquitetural vigente.
