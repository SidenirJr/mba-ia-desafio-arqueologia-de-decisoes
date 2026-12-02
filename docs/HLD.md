# HLD — Arquitetura Atual do Horalis

> **Escopo:** Este documento de *High-Level Design* (HLD) retrata fielmente a arquitetura do sistema **Horalis** no estado atual (`HEAD`) do repositório. Para o histórico cronológico das decisões que levaram a este desenho — incluindo abordagens substituídas ou rejeitadas — consulte o índice de ADRs em [adrs/README.md](adrs/README.md).
>
> **Diagramas C4 complementares:**
> - Contexto do Sistema (C1): [c4/horalis-c1.puml](c4/horalis-c1.puml)
> - Contêineres (C2): [c4/horalis-c2.puml](c4/horalis-c2.puml)
> - Componentes (C3): [c4/horalis-c3.puml](c4/horalis-c3.puml)

---

## 1. Objetivo técnico

O **Horalis** é uma plataforma SaaS multi-tenant para gestão de agendamentos clínicos, atendendo simultaneamente:

- **Equipes das clínicas** (administradores, recepção e profissionais de saúde), via painel web renderizado no servidor em Blade ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), para operar agenda diária, cadastro e busca de pacientes, prontuário resumido (notas clínicas e anexos), grade de profissionais e lista de espera.
- **Pacientes**, via aplicativo móvel consumidor de uma API REST JSON versionada (`/api/v1`) servida pelo próprio monólito ([ADR-006](adrs/ADR-006-api-rest-versionada-no-monolito.md)), autenticada com tokens Bearer via Laravel Sanctum ([ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md)), permitindo consultar horários livres, agendar, reagendar e cancelar consultas.
- **Comunicação assíncrona com pacientes**, disparando lembretes de consultas próximas (janela padrão de 24 horas) por WhatsApp Cloud API (Meta) com fallback automático para SMS via Twilio ([ADR-004](adrs/ADR-004-fila-assincrona-redis-para-lembretes.md), [ADR-005](adrs/ADR-005-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)).

Do ponto de vista de engenharia, o sistema adota uma arquitetura **monolítica modular stateless** em **PHP 8.2 / Laravel 10**, preparada para execução em contêineres na AWS atrás de um balanceador de carga ([ADR-008](adrs/ADR-008-migracao-vps-para-aws-stateless.md)), com estado externalizado em PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados-principal.md)), Redis ([ADR-010](adrs/ADR-010-sessoes-e-cache-no-redis.md)) e Amazon S3 ([ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md)), isolamento multi-tenant lógico em schema único `public` com coluna `tenant_id` ([ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md)) e proteção de dados sensíveis LGPD via criptografia por campo e *blind index* ([ADR-011](adrs/ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md)).

---

## 2. Arquitetura geral

A aplicação segue o estilo de **monólito stateless com processamento assíncrono em fila**. A mesma imagem Docker (`php:8.2.34-fpm-bookworm`) executa três papéis operacionais distintos definidos por comando de inicialização:

1. **Aplicação Web/API (`app`)** — PHP-FPM atrás do proxy reverso **Nginx (`nginx`)**.
2. **Processador de Filas (`worker`)** — consome jobs das filas Redis (`notificacoes,default`).
3. **Agendador (`scheduler`)** — executa o cron interno do Laravel (`schedule:work`), enfileirando lembretes a cada 10 minutos.

Todos os dados persistentes, sessões, cache, locks de deduplicação, filas e arquivos binários residem em serviços de apoio externos (`postgres`, `redis` e `s3`), eliminando estado em disco local nos contêineres da aplicação ([ADR-008](adrs/ADR-008-migracao-vps-para-aws-stateless.md), [ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md), [ADR-010](adrs/ADR-010-sessoes-e-cache-no-redis.md)).

```mermaid
flowchart TB
    subgraph Clientes
        browser["Navegador (Equipe da Clínica)"]
        mobile["App Mobile (Paciente)"]
    end

    subgraph Runtime["Runtime da Aplicação (Docker / AWS)"]
        nginx["nginx (1.27.5-alpine :8080->80)"]
        app["app (PHP-FPM 8.2 / Laravel 10)"]
        worker["worker (queue:work redis)"]
        scheduler["scheduler (schedule:work)"]
    end

    subgraph Dados["Serviços de Dados e Armazenamento"]
        postgres[("postgres (PostgreSQL 16.15 - schema public)")]
        redis[("redis (Redis 7.2.16 - filas, sessões, cache)")]
        s3[("s3 (Amazon S3 / S3Mock 4.7.0 em dev)")]
    end

    subgraph Externos["Serviços Externos"]
        whatsapp["Meta WhatsApp Cloud API"]
        twilio["Twilio SMS API"]
        sentry["Sentry (Monitoramento de Erros)"]
    end

    browser -- "HTTPS/HTTP (Blade + Cookie Sessão)" --> nginx
    mobile -- "HTTPS/HTTP (REST /api/v1 + Bearer Token)" --> nginx
    browser -. "Download direto via URL Pré-Assinada (302)" .-> s3

    nginx -- "FastCGI (:9000)" --> app
    app --> postgres
    app --> redis
    app -- "Upload / Assinatura URL" --> s3

    scheduler -- "Enfileira jobs (10 em 10 min)" --> redis
    scheduler -- "Consulta agendamentos" --> postgres

    worker -- "Consome fila notificacoes,default" --> redis
    worker -- "Lê agendamento / grava lembrete_enviado_em / failed_jobs" --> postgres
    worker -- "1º canal (se aceita_whatsapp)" --> whatsapp
    worker -- "Fallback SMS" --> twilio

    app -. "Exceções não tratadas" .-> sentry
    worker -. "Exceções não tratadas" .-> sentry
    scheduler -. "Exceções não tratadas" .-> sentry
```

### Stack tecnológica principal (`composer.json` e `docker/`)

| Camada | Tecnologia no HEAD | Referência |
|---|---|---|
| Linguagem & Runtime | PHP `^8.2` (`php:8.2.34-fpm-bookworm`) | `docker/Dockerfile`, `composer.json` |
| Framework Web/API | Laravel Framework `^10.10` + Blade SSR | [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md), [ADR-006](adrs/ADR-006-api-rest-versionada-no-monolito.md) |
| Autenticação API | Laravel Sanctum `^3.3` | [ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md) |
| Proxy Reverso / HTTP | Nginx `1.27.5-alpine` | `docker-compose.yml`, `docker/nginx/default.conf` |
| Banco Relacional | PostgreSQL `16.15-alpine` (`pdo_pgsql`) | [ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados-principal.md), [ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md) |
| Fila, Sessão e Cache | Redis `7.2.16-alpine` via cliente `predis/predis ^2.2` | [ADR-004](adrs/ADR-004-fila-assincrona-redis-para-lembretes.md), [ADR-010](adrs/ADR-010-sessoes-e-cache-no-redis.md) |
| Armazenamento de Objetos | Amazon S3 (`league/flysystem-aws-s3-v3 ^3.0`); `adobe/s3mock:4.7.0` em dev | [ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md) |
| Cliente HTTP Externo | `guzzlehttp/guzzle ^7.2` (via `Illuminate\Support\Facades\Http`) | [ADR-005](adrs/ADR-005-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md) |
| Monitoramento de Erros | `sentry/sentry-laravel ^4.1` | `config/sentry.php`, `app/Exceptions/Handler.php` |
| Qualidade & Testes (dev) | PHPUnit `^10.1`, Mockery `^1.4.4`, Laravel Pint `^1.0` | `composer.json` |

---

## 3. Componentes

### 3.1 Contêineres de infraestrutura (`docker-compose.yml`)

Todos os 7 serviços definidos no `docker-compose.yml` compõem a topologia executável do sistema (e refletem os papéis da topologia de produção em AWS segundo [ADR-008](adrs/ADR-008-migracao-vps-para-aws-stateless.md)):

| Contêiner | Imagem / Build | Comando / Porta | Responsabilidade |
|---|---|---|---|
| `nginx` | `nginx:1.27.5-alpine` | Porta `8080:80` | Terminação HTTP local, serve arquivos estáticos de `public/` (ex.: `css/painel.css`), compressão `gzip` (`text/css`, `application/json`, `text/plain`), limite `client_max_body_size 20M`, encaminha requisições PHP via FastCGI para `app:9000` e bloqueia arquivos ocultos (`/\.`). |
| `app` | Build de `docker/Dockerfile` (`php:8.2.34-fpm-bookworm`) | `php-fpm` (porta interna `9000`) | Executa o núcleo Laravel (Painel Web Blade e API REST `/api/v1`). No `docker/entrypoint.sh`, aguarda o PostgreSQL (`docker/aguardar-banco.php`), roda `migrate --force` e `db:seed --force`, e cria `/tmp/horalis-pronto` para sinalizar prontidão no healthcheck Docker. |
| `worker` | Mesma imagem `horalis-app:dev` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Processa jobs assíncronos da fila Redis, priorizando `notificacoes` sobre `default`, disparando lembretes via WhatsApp/SMS e registrando falhas esgotadas em `failed_jobs` ([ADR-004](adrs/ADR-004-fila-assincrona-redis-para-lembretes.md)). |
| `scheduler` | Mesma imagem `horalis-app:dev` | `php artisan schedule:work` | Executa o agendador de tarefas do Laravel (`app/Console/Kernel.php`), disparando `lembretes:enfileirar` a cada 10 minutos com proteção `withoutOverlapping()`. |
| `postgres` | `postgres:16.15-alpine` | Porta interna `5432`, volume `postgres-data` | Banco de dados relacional principal no schema único `public`, contendo todas as 13 tabelas da aplicação ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados-principal.md), [ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md)). Em dev, inicializa também o banco de testes via `docker/postgres/criar-banco-testes.sql`. |
| `redis` | `redis:7.2.16-alpine` | Porta interna `6379` | Armazena filas (`DB 0`, conexão `default`), cache e chaves de deduplicação de lembretes (`DB 1`, conexão `cache`), locks (`lock_connection = default`) e sessões web (`SESSION_DRIVER=redis`) ([ADR-004](adrs/ADR-004-fila-assincrona-redis-para-lembretes.md), [ADR-010](adrs/ADR-010-sessoes-e-cache-no-redis.md)). Em produção, corresponde ao Amazon ElastiCache ([ADR-008](adrs/ADR-008-migracao-vps-para-aws-stateless.md)). |
| `s3` | `adobe/s3mock:4.7.0` (dev) / Amazon S3 (prod) | Porta `9090:9090`, bucket inicial `horalis-anexos` | Armazenamento de objetos para exames e documentos anexados aos agendamentos, com download por URL pré-assinada ([ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md)). Em dev, `AWS_ENDPOINT=http://s3:9090` (interno) e `AWS_PUBLIC_ENDPOINT=http://localhost:9090` (externo para o navegador). |

### 3.2 Componentes internos do monólito Laravel (`app/`)

- **Camada HTTP — Painel Web (`app/Http/Controllers/` + `resources/views/`):**
  - `Auth\LoginController`: autenticação por sessão (`web` guard) e logout.
  - `AgendaController`: visualização da agenda diária filtrável por data e profissional, com contagem resumida por status.
  - `AgendamentoController`: formulário de criação, criação de agendamentos com validação de bloqueio/conflito e atualização de status (`PATCH`).
  - `AnexoController`: upload de exames/documentos para o S3 e redirecionamento para download via URL pré-assinada.
  - `PacienteController`: listagem paginada (20/página) com filtro por nome (`ILIKE`), busca exata por CPF via `cpf_hash`, ficha do paciente com histórico e cadastro de novos pacientes. A busca permanece diretamente no PostgreSQL após rejeição de motor externo ([ADR-014 — *Rejected*](adrs/ADR-014-rejeicao-busca-pacientes-scout-meilisearch.md)).
  - `ProfissionalController` e `ListaEsperaController`: listagens somente leitura dos profissionais (com disponibilidades) e da fila de espera.
- **Camada HTTP — API REST v1 (`app/Http/Controllers/Api/V1/` + `app/Http/Resources/`):**
  - `AuthController`: emissão de token pessoal Sanctum para pacientes autenticados por `clinica` (slug), `email` e `senha` ([ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md)).
  - `HorarioController`: cálculo e retorno de horários disponíveis (`HH:MM`) para um profissional, serviço e data futura/atual.
  - `AgendamentoController` + `AgendamentoResource`: listagem paginada das consultas do paciente autenticado, agendamento/reagendamento atômico com lock pessimista (`lockForUpdate()`) e cancelamento (`DELETE`).
- **Multi-tenancy (`app/Tenancy/` + `app/Http/Middleware/IdentificarTenant.php`):**
  - `TenantContext` (singleton no container de DI): mantém a instância do `Tenant` corrente da requisição.
  - `IdentificarTenant` (alias de middleware `tenant`): lê `$request->user()->tenant_id`, carrega `Tenant::find(...)` (retornando `401` se não autenticado ou `403` se tenant inexistente) e popula `TenantContext`.
  - `BelongsToTenant` + `TenantScope`: trait e *Global Scope* Eloquent aplicados a todos os 9 modelos da clínica (`User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo`, `ListaEspera`), injetando automaticamente `WHERE <tabela>.tenant_id = ?` nas consultas e preenchendo `tenant_id` no evento `creating` quando o contexto está ativo ([ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md)).
- **Domínio de Agenda (`app/Agenda/Disponibilidade.php` + `config/feriados.php`):**
  - Calcula slots livres (`horariosLivres`), detecta sobreposição de horários (`conflita`) e verifica dias bloqueados (`diaBloqueado`) cruzando feriados fixos/móveis de `config/feriados.php` e registros da tabela `bloqueios` (individuais ou globais da clínica).
- **Anexos (`app/Anexos/ArmazenamentoAnexos.php`):**
  - Encapsula gravação no disco `s3` sob o prefixo `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}` e emissão de URLs temporárias pré-assinadas com validade de **10 minutos**, suportando `endpoint_publico` (`AWS_PUBLIC_ENDPOINT`) para ambientes em que o endpoint interno difere do público ([ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md)).
- **Criptografia e Validação (`app/Criptografia/HashCpf.php` + `app/Rules/Cpf.php`):**
  - `HashCpf::gerar()`: normaliza o CPF (apenas dígitos) e gera HMAC-SHA256 com `config('app.cpf_hash_key')` para o *blind index* `cpf_hash` ([ADR-011](adrs/ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md)).
  - `Rules\Cpf`: valida dígitos verificadores do CPF no cadastro web.
- **Eventos de Domínio (`app/Events/` + `app/Listeners/`):**
  - `Agendamento::alterarStatus()` persiste o novo status e dispara `AgendamentoStatusAlterado` ([ADR-013](adrs/ADR-013-eventos-de-dominio-para-mudanca-de-status.md)).
  - `RegistrarMudancaDeStatus`: grava trilha em log (`Log::info`) com `agendamento_id`, `tenant_id`, `de`, `para` e `usuario_id`.
  - `AvisarListaEspera`: quando o novo status é `cancelado`, localiza entradas pendentes (`avisado_em IS NULL`) em `lista_espera` para o mesmo `tenant_id`, mesma `data_desejada` e profissional correspondente (ou sem preferência), marca `avisado_em = now()` e registra `Log::info`.
- **Motor de Lembretes (`app/Lembretes/` + `app/Jobs/EnviarLembreteAgendamento.php`):**
  - Interface `CanalLembrete`, composta por `FabricaDeCanais` em `CanalComFallback` segundo `config/lembretes.php` (`['whatsapp', 'sms']`) ([ADR-005](adrs/ADR-005-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)).
  - Implementações concretas: `WhatsAppCloud` (Meta Graph API `v18.0`, exige `aceita_whatsapp = true` e `telefone`), `SmsTwilio` (Twilio REST API, exige `telefone`) e o decorator `LogCanal` (ativo quando `driver = log` em dev/testes). `Telefone::e164()` normaliza números para E.164 (DDI padrão `55`, DDD padrão `11`).
- **Comandos Artisan (`app/Console/Commands/`):**
  - `lembretes:enfileirar` (`EnfileirarLembretes`): agendado a cada 10 minutos; varre todos os tenants respeitando o timezone de cada clínica (`$tenant->agora()`), enfileira `EnviarLembreteAgendamento` com deduplicação via `Cache::add("lembretes:enfileirado:{$id}", true, now()->addHour())`.
  - `pacientes:criptografar` (`CriptografarDadosPacientes`): comando idempotente de migração/backfill para criptografar `pacientes.cpf`, popular `cpf_hash` e criptografar `agendamentos.notas_clinicas` gravados em texto plano ([ADR-011](adrs/ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md)).
  - `relatorios:faltas` (`RelatorioFaltas`): gera em CLI tabela de atendimentos, faltas e taxa de absenteísmo por profissional para uma clínica (`{clinica}`) e mês (`--mes=AAAA-MM`).

---

## 4. Fluxo de requisição

### 4.1 Painel Web (Equipe da Clínica)

1. O navegador envia requisição HTTP ao `nginx`, que repassa via FastCGI ao `app` (PHP-FPM).
2. A pilha global de middlewares executa (`TrustProxies`, `HandleCors`, `PreventRequestsDuringMaintenance`, `ValidatePostSize`, `TrimStrings`, `ConvertEmptyStringsToNull`), seguida pelo grupo `web` (`EncryptCookies`, `AddQueuedCookiesToResponse`, `StartSession` lendo/gravando no **Redis**, `ShareErrorsFromSession`, `VerifyCsrfToken`, `SubstituteBindings`).
3. Nas rotas protegidas, o middleware `auth` autentica o `User` via sessão Redis e o middleware `tenant` (`IdentificarTenant`) resolve `Tenant::find($user->tenant_id)` e grava a clínica no singleton `TenantContext`.
4. O controller executa consultas Eloquent automaticamente filtradas por `TenantScope` (`WHERE tenant_id = ?`) contra o PostgreSQL (`public`). Quando um agendamento tem seu status alterado via `PATCH /agendamentos/{id}/status`, `Agendamento::alterarStatus()` dispara sincronamente o evento `AgendamentoStatusAlterado`, acionando `RegistrarMudancaDeStatus` e `AvisarListaEspera` ainda dentro da mesma requisição HTTP ([ADR-013](adrs/ADR-013-eventos-de-dominio-para-mudanca-de-status.md)).
5. O servidor renderiza a view Blade e devolve HTML (ou redirecionamento PRG `302` com mensagens *flash* na sessão Redis).

### 4.2 Upload e Download de Anexos

- **Upload (`POST /agendamentos/{id}/anexos`):**
  1. `AnexoController::store()` carrega o `Agendamento` (restrito ao tenant corrente via `TenantScope`) e valida o arquivo (`file`, `max:10240` KB = 10 MB, `mimes:pdf,jpg,jpeg,png,txt`).
  2. `ArmazenamentoAnexos::guardar()` monta a chave `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}`, lê o conteúdo do arquivo e faz `PUT` no bucket S3 configurado (`horalis-anexos`).
  3. Em seguida, grava os metadados (`tenant_id`, `agendamento_id`, `caminho`, `nome_original`, `tipo`, `tamanho`) na tabela `anexos` do PostgreSQL e redireciona de volta (`302`).
- **Download (`GET /anexos/{id}`):**
  1. `AnexoController::show()` valida autenticação e isolamento do tenant ao localizar o `Anexo` via `TenantScope`.
  2. `ArmazenamentoAnexos::urlTemporaria()` gera localmente uma URL pré-assinada S3 (SigV4) válida por **10 minutos** (usando `AWS_PUBLIC_ENDPOINT` quando definido).
  3. O Laravel responde `302 Found` redirecionando o navegador diretamente ao S3, sem trafegar os bytes do arquivo pelo PHP-FPM nem pelo Nginx ([ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md)).

### 4.3 API do Paciente (`/api/v1`)

1. Toda requisição `/api/v1/*` passa pelo grupo `api`: `ThrottleRequests:api` (60 req/min por `user()->id` ou IP, com estado no Redis) e `SubstituteBindings`.
2. **Emissão de token (`POST /api/v1/auth/token`):** o app envia `clinica` (slug), `email`, `senha` e `dispositivo` (opcional). O controller resolve o `Tenant` pelo slug, define `TenantContext`, busca o `Paciente` por `email`, valida o hash da senha (`Hash::check`) e retorna `201` com `plainTextToken` Sanctum (armazenado como hash SHA-256 em `personal_access_tokens`).
3. **Endpoints autenticados (`auth:sanctum` + `tenant`):** o Sanctum valida o header `Authorization: Bearer <token>` e resolve o `Paciente` autenticado; em seguida `IdentificarTenant` define `TenantContext` a partir de `$paciente->tenant_id`.
4. **Agendamento/reagendamento (`POST /api/v1/agendamentos`):** abre transação (`DB::transaction`) no PostgreSQL, aplica **lock pessimista** na linha do profissional (`Profissional::where('ativo', true)->lockForUpdate()->findOrFail(...)`), verifica conflito (`409 Conflict`) e disponibilidade na grade do profissional (`422 Unprocessable Entity`), cria o novo `Agendamento` e, se `reagendar_de` foi informado, cancela o agendamento anterior via `alterarStatus('cancelado')` (disparando `AgendamentoStatusAlterado` dentro da transação).

### 4.4 Processamento Assíncrono de Lembretes

```mermaid
sequenceDiagram
    participant Sched as scheduler (schedule:work)
    participant PG as PostgreSQL (public)
    participant Redis as Redis (Cache + Queue)
    participant Work as worker (queue:work)
    participant WA as Meta WhatsApp Cloud API
    participant SMS as Twilio SMS API

    loop A cada 10 minutos (withoutOverlapping)
        Sched->>PG: Lista tenants e busca agendamentos ativos (próximas 24h, lembrete_enviado_em IS NULL)
        loop Para cada agendamento encontrado
            Sched->>Redis: Cache::add("lembretes:enfileirado:{id}", true, 1h)
            alt Chave nova (não enfileirado na última hora)
                Sched->>Redis: Dispatch EnviarLembreteAgendamento(id) na fila "notificacoes"
            end
        end
    end

    Work->>Redis: Pop job da fila "notificacoes"
    Work->>PG: Carrega Agendamento + Paciente + Profissional + Servico + Tenant
    alt Agendamento ativo e lembrete_enviado_em IS NULL
        alt paciente.aceita_whatsapp && telefone
            Work->>WA: POST /v18.0/{phone_number_id}/messages (timeout 10s)
            alt Sucesso WhatsApp
                Work->>PG: UPDATE agendamentos SET lembrete_enviado_em = now()
            else Falha WhatsApp
                Work->>SMS: Fallback POST Twilio /Messages.json (timeout 10s)
                alt Sucesso SMS
                    Work->>PG: UPDATE agendamentos SET lembrete_enviado_em = now()
                else Falha SMS
                    Work->>Redis: Reenfileira com backoff [30s, 120s, 300s] (até 3 tentativas)
                    Note over Work,PG: Após 3 falhas, grava em failed_jobs e reporta ao Sentry
                end
            end
        else Não aceita WhatsApp (fallback direto)
            Work->>SMS: POST Twilio /Messages.json (timeout 10s)
            Work->>PG: UPDATE agendamentos SET lembrete_enviado_em = now()
        end
    end
```

---

## 5. Modelo de dados

O banco de dados PostgreSQL (`config/database.php`, `search_path = public`) contém **13 tabelas de aplicação** (além da tabela interna `migrations` do Laravel), todas co-localizadas no schema único `public` ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados-principal.md), [ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md)).

> **Característica importante:** **Nenhuma tabela utiliza *soft delete* (`deleted_at`).** O ciclo de vida de agendamentos é controlado pela coluna `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`); não há rotas de exclusão física de registros clínicos.

### 5.1 Resumo das 13 tabelas no schema `public`

| # | Tabela | Finalidade | Colunas-chave | Chaves Estrangeiras (`ON DELETE`) | Índices e Constraints `UNIQUE` | Observações |
|---|---|---|---|---|---|---|
| 1 | `tenants` | Cadastro das clínicas (tenants) | `id` (PK), `nome`, `slug`, `timezone` (default `America/Sao_Paulo`), `timestamps` | — | `UNIQUE(slug)` | Coluna legada `schema` removida na migration `2022_06_28_113000` ([ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md)). |
| 2 | `users` | Equipe da clínica (login no painel web) | `id` (PK), `tenant_id` (NOT NULL), `name`, `email`, `email_verified_at`, `password` (hashed), `papel` (default `recepcao`: `admin` \| `recepcao` \| `profissional`), `remember_token`, `timestamps` | **Sem FK formal** para `tenants(id)` | `INDEX(tenant_id)`, `UNIQUE(email)` | `email` é único globalmente (não por tenant). |
| 3 | `password_resets` | Tokens de redefinição de senha (legado Laravel) | `email`, `token`, `created_at` | — | `INDEX(email)` | Não há rotas ativas de reset; `config/auth.php` aponta para `password_reset_tokens` (ver Riscos). |
| 4 | `profissionais` | Profissionais de saúde da clínica | `id` (PK), `tenant_id` (nullable), `nome`, `especialidade`, `registro`, `email`, `ativo` (bool, default `true`), `timestamps` | `tenant_id -> tenants(id)` | `INDEX(tenant_id)` | Alvo de `lockForUpdate()` no agendamento via API. |
| 5 | `servicos` | Procedimentos / tipos de consulta | `id` (PK), `tenant_id` (nullable), `nome`, `duracao_minutos` (smallint, default `30`), `timestamps` | `tenant_id -> tenants(id)` | `INDEX(tenant_id)` | `duracao_minutos` define o cálculo de `agendamentos.fim` e slots livres. |
| 6 | `disponibilidades` | Grade semanal recorrente de cada profissional | `id` (PK), `tenant_id` (nullable), `profissional_id`, `dia_semana` (tinyint `0..6`), `hora_inicio` (time), `hora_fim` (time), `timestamps` | `tenant_id -> tenants(id)`, `profissional_id -> profissionais(id) ON DELETE CASCADE` | `INDEX(tenant_id)` | Sem índice em `profissional_id`. |
| 7 | `bloqueios` | Dias ou períodos sem atendimento (clínica ou profissional) | `id` (PK), `tenant_id` (nullable), `profissional_id` (nullable), `data` (date), `data_fim` (date, nullable), `motivo`, `timestamps` | `tenant_id -> tenants(id)`, `profissional_id -> profissionais(id) ON DELETE CASCADE` | `INDEX(tenant_id)` | `profissional_id = NULL` bloqueia toda a clínica; `data_fim` permite bloqueios multi-dia. |
| 8 | `pacientes` | Cadastro e credenciais de pacientes (autenticável via Sanctum) | `id` (PK), `tenant_id` (nullable), `nome`, `cpf` (`text`, **criptografado**), `cpf_hash` (`varchar(64)`, **blind index**), `telefone` (`varchar(20)`), `email`, `data_nascimento` (date), `senha` (hashed, nullable), `remember_token`, `aceita_whatsapp` (bool, default `false`), `timestamps` | `tenant_id -> tenants(id)` | `INDEX(tenant_id)`, `INDEX(cpf_hash)`, `UNIQUE(tenant_id, email)` | `cpf`, `cpf_hash`, `senha` e `remember_token` em `$hidden`. Sem `UNIQUE(tenant_id, cpf_hash)` no banco. |
| 9 | `agendamentos` | Consultas marcadas | `id` (PK), `tenant_id` (nullable), `paciente_id`, `profissional_id`, `servico_id`, `inicio` (timestamp), `fim` (timestamp), `status` (default `agendado`), `notas_clinicas` (`text`, **criptografado**), `lembrete_enviado_em` (timestamp, nullable), `link_teleconsulta` (nullable), `convenio` (`varchar(100)`, nullable), `timestamps` | `tenant_id -> tenants(id)`, `paciente_id -> pacientes(id)`, `profissional_id -> profissionais(id)`, `servico_id -> servicos(id)` | `INDEX(tenant_id)`, `INDEX(profissional_id, inicio)`, `INDEX(convenio)` | Sem constraint de banco contra sobreposição de horários; sem índices compostos iniciando por `tenant_id`. |
| 10 | `anexos` | Metadados dos arquivos clínicos armazenados no S3 | `id` (PK), `tenant_id` (nullable), `agendamento_id`, `caminho`, `nome_original`, `tipo` (MIME), `tamanho` (uint, default `0`), `timestamps` | `tenant_id -> tenants(id)`, `agendamento_id -> agendamentos(id) ON DELETE CASCADE` | `INDEX(tenant_id)` | Binário reside no S3 (`caminho` = chave do objeto) ([ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md)). |
| 11 | `lista_espera` | Fila de espera por vaga em data desejada | `id` (PK), `tenant_id` (NOT NULL), `paciente_id`, `profissional_id` (nullable), `servico_id` (nullable), `data_desejada` (date), `observacao`, `avisado_em` (timestamp, nullable), `timestamps` | `tenant_id -> tenants(id)`, `paciente_id -> pacientes(id)`, `profissional_id -> profissionais(id)`, `servico_id -> servicos(id)` | `INDEX(tenant_id, data_desejada)` | `avisado_em` preenchido sincronamente por `AvisarListaEspera` ao cancelar um agendamento. |
| 12 | `personal_access_tokens` | Tokens de acesso pessoal do Laravel Sanctum | `id` (PK), `tokenable_type`, `tokenable_id`, `name`, `token` (`varchar(64)`), `abilities`, `last_used_at`, `expires_at` (nullable), `timestamps` | Relação polimórfica (`Paciente`) | `UNIQUE(token)`, `INDEX(tokenable_type, tokenable_id)` | `token` armazena o hash SHA-256 do Bearer token ([ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md)). |
| 13 | `failed_jobs` | Registro de jobs de fila que falharam definitivamente | `id` (PK), `uuid` (nullable), `connection`, `queue`, `payload`, `exception`, `failed_at` | — | `UNIQUE(uuid)` | Driver `database-uuids` em `config/queue.php` ([ADR-004](adrs/ADR-004-fila-assincrona-redis-para-lembretes.md)). |

### 5.2 Criptografia em camada de aplicação e *blind index* ([ADR-011](adrs/ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md))

- **Criptografia simétrica (AES-256-CBC + MAC com `APP_KEY`):** aplicada automaticamente via cast Eloquent `'encrypted'` em `Paciente::$casts['cpf']` (coluna alterada para `text`) e `Agendamento::$casts['notas_clinicas']`.
- **Blind index (`pacientes.cpf_hash`):** calculado automaticamente no hook `Paciente::saving` via `HashCpf::gerar($cpf)` (`hash_hmac('sha256', apenas_digitos, config('app.cpf_hash_key'))`), permitindo busca exata (`WHERE cpf_hash = ?`) e verificação de duplicidade sem descriptografar a tabela inteira.

---

## 6. Interfaces públicas

### 6.1 Rotas Web (`routes/web.php`)

Todas as rotas passam pelo grupo de middleware `web` (sessão Redis, cookies criptografados, proteção CSRF em métodos mutáveis).

| Método | URI | Middlewares | Descrição | Entrada principal | Resposta |
|---|---|---|---|---|---|
| `GET` | `/health` | `web` | Healthcheck HTTP para balanceador de carga | — | `200 OK` JSON `{"status":"ok"}` |
| `GET` | `/login` | `guest` | Exibe tela de login do painel | — | `200 OK` HTML (`auth.login`) |
| `POST` | `/login` | `guest` | Autentica usuário da clínica | `email`, `password`, `lembrar` (bool opcional) | `302` para `/agenda` (ou volta com erros) |
| `POST` | `/logout` | `auth` | Encerra sessão e regenera token CSRF | — | `302` para `/login` |
| `GET` | `/` | `auth`, `tenant` | Redireciona para a agenda | — | `302` para `/agenda` |
| `GET` | `/agenda` | `auth`, `tenant` | Agenda diária da clínica | Query: `data` (`Y-m-d`, opcional), `profissional_id` (int, opcional) | `200 OK` HTML (`agenda.index`) |
| `GET` | `/agendamentos/novo` | `auth`, `tenant` | Formulário de novo agendamento | Query: `data`, `paciente_id` (opcionais) | `200 OK` HTML (`agendamentos.create`) |
| `POST` | `/agendamentos` | `auth`, `tenant` | Cria novo agendamento | `paciente_id`, `profissional_id`, `servico_id`, `data` (`Y-m-d`), `hora` (`H:i`), `link_teleconsulta` (URL), `convenio`, `notas_clinicas` | `302` para `/agenda?data=...` com flash `sucesso` |
| `PATCH` | `/agendamentos/{id}/status` | `auth`, `tenant` | Altera status de agendamento (`id` numérico) | `status` (`agendado` \| `confirmado` \| `cancelado` \| `faltou` \| `realizado`) | `302` *back* com flash `sucesso`; dispara `AgendamentoStatusAlterado` |
| `POST` | `/agendamentos/{id}/anexos` | `auth`, `tenant` | Envia anexo clínico para o S3 (`id` numérico) | `multipart/form-data`: `arquivo` (`pdf,jpg,jpeg,png,txt`, máx. 10 MB) | `302` *back* com flash `sucesso` |
| `GET` | `/anexos/{id}` | `auth`, `tenant` | Gera URL pré-assinada S3 (10 min) (`id` numérico) | — | `302 Found` externo para URL S3 |
| `GET` | `/pacientes` | `auth`, `tenant` | Lista paginada (20/página) e filtro por nome | Query: `q` (string opcional), `page` | `200 OK` HTML (`pacientes.index`) |
| `GET` | `/pacientes/busca` | `auth`, `tenant` | Busca exata de paciente por CPF (`cpf_hash`) | Query: `cpf` (obrigatório) | `302` para `/pacientes/{id}` ou `/pacientes` com `aviso` |
| `GET` | `/pacientes/{id}` | `auth`, `tenant` | Ficha do paciente e histórico completo (`id` numérico) | — | `200 OK` HTML (`pacientes.show`) |
| `POST` | `/pacientes` | `auth`, `tenant` | Cadastra novo paciente | `nome`, `cpf` (validado), `telefone`, `email` (opcional, único por tenant), `data_nascimento`, `senha` (`min:6`, opcional), `aceita_whatsapp` (bool) | `302` para `/pacientes/{id}` |
| `GET` | `/profissionais` | `auth`, `tenant` | Lista profissionais e disponibilidades | — | `200 OK` HTML (`profissionais.index`) |
| `GET` | `/lista-espera` | `auth`, `tenant` | Lista pacientes na fila de espera | — | `200 OK` HTML (`lista-espera.index`) |

### 6.2 API REST v1 (`routes/api.php` — prefixo `/api/v1`)

Todas as rotas passam pelo grupo `api` (`throttle:api` = 60 req/min por `user_id` ou IP) ([ADR-006](adrs/ADR-006-api-rest-versionada-no-monolito.md), [ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md)).

| Método | URI | Autenticação / Middlewares | Payload / Query | Respostas |
|---|---|---|---|---|
| `POST` | `/api/v1/auth/token` | Pública (`throttle:api`) | JSON: `clinica` (slug, req), `email` (req), `senha` (req), `dispositivo` (string máx. 100, opcional) | `201 Created`: `{ "token": "...", "tipo": "Bearer", "paciente": { "id", "nome" } }` · `422`: credenciais inválidas |
| `GET` | `/api/v1/horarios` | `auth:sanctum`, `tenant` | Query: `profissional_id` (int, req), `servico_id` (int, req), `data` (`Y-m-d`, `>= hoje` no fuso da clínica, req) | `200 OK`: `{ "data", "profissional_id", "servico_id", "horarios": ["08:00", ...] }` · `404` se profissional inativo/inexistente ou serviço inexistente |
| `GET` | `/api/v1/agendamentos` | `auth:sanctum`, `tenant` | Query: `page` (paginação de 20 itens, ordem decrescente de `inicio`) | `200 OK`: coleção paginada `AgendamentoResource` (`data`, `links`, `meta`) com `id`, `inicio`, `fim`, `status`, `link_teleconsulta`, `convenio`, `profissional {id, nome, especialidade}`, `servico {id, nome, duracao_minutos}` |
| `POST` | `/api/v1/agendamentos` | `auth:sanctum`, `tenant` | JSON: `profissional_id` (int, req), `servico_id` (int, req), `inicio` (`Y-m-d H:i`, req), `convenio` (string máx. 100, opcional), `reagendar_de` (int, opcional) | `201 Created`: `AgendamentoResource` · `409 Conflict`: horário ocupado · `422`: horário fora da agenda/bloqueado ou erro de validação · `404`: recurso não encontrado |
| `DELETE` | `/api/v1/agendamentos/{id}` | `auth:sanctum`, `tenant` | Path: `id` (numérico, pertence ao paciente autenticado) | `204 No Content` (altera status para `cancelado` e dispara `AgendamentoStatusAlterado`) · `404`: não encontrado |

### 6.3 Interface CLI operacional (Artisan)

| Comando | Uso |
|---|---|
| `php artisan lembretes:enfileirar` | Enfileira lembretes das próximas 24h (executado automaticamente a cada 10 min pelo `scheduler`). |
| `php artisan pacientes:criptografar` | Criptografa `cpf`/`notas_clinicas` em texto plano e gera `cpf_hash` ausentes (idempotente). |
| `php artisan relatorios:faltas {clinica} {--mes=AAAA-MM}` | Exibe taxa de faltas por profissional no mês para o slug da clínica informada. |

---

## 7. Escalabilidade

### 7.1 O que viabiliza escala horizontal hoje

- **Camada web/API stateless ([ADR-008](adrs/ADR-008-migracao-vps-para-aws-stateless.md), [ADR-010](adrs/ADR-010-sessoes-e-cache-no-redis.md)):** sessões HTTP, cache, rate limiting e filas residem no Redis; nenhuma requisição depende de afinidade de sessão (*sticky sessions*) ou disco local para operar atrás de um balanceador de carga.
- **Offload de tráfego binário para o S3 ([ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md)):** downloads de anexos são servidos diretamente pelo S3 por URLs pré-assinadas, liberando workers PHP-FPM de streaming de arquivos de até 10 MB.
- **Schema único multi-tenant ([ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md)):** migrations executam uma única vez no schema `public` em vez de iterar centenas de schemas, eliminando o crescimento linear do tempo de deploy com o número de clínicas (incidente documentado em [postmortems/2022-04-12-deploy-travado.md](postmortems/2022-04-12-deploy-travado.md)).
- **Desacoplamento de notificações externas ([ADR-004](adrs/ADR-004-fila-assincrona-redis-para-lembretes.md)):** chamadas HTTP para WhatsApp Cloud API e Twilio executam fora do caminho crítico web/API, em contêineres `worker` escaláveis de forma independente da camada HTTP.
- **Controle de concorrência no agendamento via API:** `Api\V1\AgendamentoController::store` serializa marcações concorrentes para o mesmo profissional com `SELECT ... FOR UPDATE` (`lockForUpdate()`) dentro de `DB::transaction()`.

### 7.2 Gargalos reais observados no código atual

1. **Carga total de pacientes sem paginação no formulário web (`AgendamentoController::create`):** executa `Paciente::orderBy('nome')->get()` carregando todos os pacientes da clínica na memória PHP e renderizando todos em um `<select>` HTML. Em clínicas com milhares de pacientes, degrada latência, memória e usabilidade.
2. **Busca de pacientes por nome sem índice adequado (`PacienteController::index`):** usa `WHERE nome ILIKE '%termo%'` sem índice trigrama (`pg_trgm` / GIN), forçando *sequential scan* (ou *bitmap scan* apenas por `tenant_id`) à medida que a tabela `pacientes` cresce.
3. **Ausência de índices compostos iniciados por `tenant_id`:** quase todas as tabelas clínicas possuem apenas `INDEX(tenant_id)` isolado. Em `agendamentos`, consultas críticas — agenda diária (`tenant_id + inicio`), enfileiramento de lembretes (`tenant_id + status + lembrete_enviado_em + inicio`), histórico do paciente (`tenant_id + paciente_id + inicio`) e lista de disponibilidade (`tenant_id + profissional_id + status + inicio`) — não dispõem de índices compostos ótimos.
4. **Varredura sequencial de todos os tenants em `EnfileirarLembretes`:** o comando itera `Tenant::query()->orderBy('id')->each(...)` fazendo uma consulta ao PostgreSQL por clínica e uma chamada `Cache::add()` no Redis por agendamento elegível (N+1 de banco e Redis a cada 10 minutos).
5. **Upload de anexos carregado integralmente em memória (`ArmazenamentoAnexos::guardar`):** usa `$arquivo->get()` (até 10 MB por arquivo) em vez de streaming (`putFileAs` / `fopen`), elevando o pico de consumo de RAM por worker PHP-FPM sob uploads simultâneos (limite configurado em `docker/php/horalis.ini`: `memory_limit = 256M`).
6. **Listeners síncronos em `AgendamentoStatusAlterado`:** `AvisarListaEspera` e `RegistrarMudancaDeStatus` não implementam `ShouldQueue`; um cancelamento executa consultas e múltiplos `UPDATE`s na `lista_espera` de forma síncrona (e dentro da transação com lock de profissional no caso de reagendamento via API).
7. **Scheduler acoplado a instância única:** `app/Console/Kernel.php` usa `->withoutOverlapping()` mas **não** usa `->onOneServer()`. Executar múltiplas réplicas do contêiner `scheduler` causaria execuções concorrentes/duplicadas de `lembretes:enfileirar` (mitigado apenas parcialmente pelo lock de 1h no Redis).
8. **Modo de manutenção em disco local (`config/app.php`):** `'maintenance' => ['driver' => 'file']`, incompatível com múltiplas instâncias stateless.
9. **Inicialização destrutiva/concorrente em `docker/entrypoint.sh`:** cada instância `app` executa `php artisan migrate --force` e `php artisan db:seed --force` ao iniciar `php-fpm`. Em escalonamento automático horizontal, múltiplas instâncias disparando migrations simultaneamente geram contenção de locks no PostgreSQL.

---

## 8. Segurança

### 8.1 Controles implementados no HEAD

- **Autenticação Web:** sessão server-side no Redis (`SESSION_LIFETIME=120` min), cookie assinado/criptografado (`EncryptCookies`), `HttpOnly = true`, `SameSite = lax`, regeneração de ID de sessão no login (`session()->regenerate()`), invalidação e rotação de token CSRF no logout (`VerifyCsrfToken`) e hashes de senha via Cast `'hashed'` (bcrypt).
- **Autenticação API ([ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md)):** tokens pessoais opacos via Laravel Sanctum (`Authorization: Bearer`), armazenados em `personal_access_tokens` como hash SHA-256. A emissão de token (`Api\V1\AuthController`) retorna resposta genérica `422 Credenciais inválidas.` tanto para clínica inexistente quanto para e-mail ou senha incorretos.
- **Isolamento multi-tenant lógico ([ADR-012](adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md)):**
  - `IdentificarTenant` deriva o tenant exclusivamente do usuário/paciente autenticado (`$request->user()->tenant_id`), nunca de parâmetros manipuláveis pelo cliente após o login.
  - `TenantScope` restringe automaticamente consultas Eloquent ao `tenant_id` ativo.
  - `AgendamentoController::store` e `PacienteController::store` reforçam validação `Rule::exists(...)->where('tenant_id', $tenantId)` e `Rule::unique(...)->where('tenant_id', $tenantId)`.
  - Na API, todas as operações de `Agendamento` são encadeadas a `$request->user()->agendamentos()`, impedindo acesso a agendamentos de outros pacientes do mesmo tenant (IDOR horizontal entre pacientes).
- **Proteção de dados pessoais e sensíveis (LGPD — [ADR-011](adrs/ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md)):**
  - `pacientes.cpf` e `agendamentos.notas_clinicas` criptografados em repouso na camada de aplicação (AES-256-CBC via `APP_KEY`).
  - `pacientes.cpf_hash` via HMAC-SHA256 com chave dedicada (`CPF_HASH_KEY`).
  - Campos `cpf`, `cpf_hash`, `senha` e `remember_token` ocultos na serialização (`Paciente::$hidden`); `AgendamentoResource` não expõe `notas_clinicas` na API.
  - `config/sentry.php` configurado com `send_default_pii = false` e `sql_bindings = false`.
- **Segurança de anexos ([ADR-009](adrs/ADR-009-anexos-no-s3-com-urls-pre-assinadas.md)):** validação de tipo MIME (`pdf,jpg,jpeg,png,txt`) e tamanho (máx. 10 MB), nomes de objeto randomizados com UUID sob prefixo `tenants/{tenant_id}/...`, acesso ao bucket privado mediado por URLs pré-assinadas com expiração de **10 minutos**.
- **Rate limiting e superfície HTTP:** grupo `api` protegido por `ThrottleRequests:api` (60 req/min); Nginx bloqueia dotfiles (`location ~ /\.(?!well-known).*`).

### 8.2 Lacunas de segurança reais observadas no código

1. **Regressão crítica em `TrustProxies` (`app/Http/Middleware/TrustProxies.php`):** `protected $proxies;` está definido como `null` (sobrescrito durante o upgrade para Laravel 10 no commit `40d1dc9`). Atrás de um ALB/proxy reverso:
   - `$request->ip()` retorna o IP interno do proxy/ALB em vez do IP real do cliente, fazendo com que **todos os usuários não autenticados da API compartilhem o mesmo balde de rate limit (`60 req/min`)**;
   - `X-Forwarded-Proto` é ignorado, podendo gerar URLs `http://` em redirecionamentos/assets e quebrar validação de cookies `Secure`.
2. **Ausência total de autorização por papel (RBAC):** `User` define `PAPEL_ADMIN`, `PAPEL_RECEPCAO`, `PAPEL_PROFISSIONAL` e `ehAdmin()`, mas `AuthServiceProvider` não registra nenhuma `Policy` ou `Gate` e **nenhum controller verifica `$user->papel`**. Consequentemente, usuários de `recepcao` conseguem visualizar `notas_clinicas` e baixar exames/anexos médicos em `/pacientes/{id}` e `/anexos/{id}`, violando o princípio do menor privilégio para dados sensíveis de saúde (LGPD).
3. **Isolamento multi-tenant *fail-open* e sem RLS no banco:** `TenantScope::apply()` só aplica `WHERE tenant_id = ?` quando `$contexto->ativo()` é verdadeiro. Qualquer query Eloquent em comandos CLI, jobs ou futuras rotas que esqueça de inicializar `TenantContext` consulta dados de **todos os tenants** silenciosamente. Não há *Row-Level Security* (RLS) no PostgreSQL como segunda camada de defesa.
4. **Tokens Sanctum sem expiração e sem endpoint de revogação:** `config/sanctum.php` mantém `'expiration' => null` e não existe rota de logout/revogação na API (`/api/v1`), tornando tokens vazados válidos indefinidamente.
5. **CORS totalmente aberto (`config/cors.php`):** `'allowed_origins' => ['*']`, `'allowed_methods' => ['*']`, `'allowed_headers' => ['*']` para `api/*` e `sanctum/csrf-cookie`.
6. **Ausência de proteção contra força bruta em autenticação:** `POST /login` (web) não tem middleware `throttle`; `POST /api/v1/auth/token` depende apenas do limite genérico `throttle:api` (60/min), ainda comprometido pela regressão de `TrustProxies`.
7. **Exposição de CPF em URL (`GET /pacientes/busca?cpf=...`):** o CPF do paciente trafega em texto plano na *query string*, ficando registrado em logs de acesso do Nginx/ALB, histórico do navegador e cabeçalhos `Referer`.
8. **Vazamento de senha de paciente na sessão em erro de validação (`app/Exceptions/Handler.php`):** `$dontFlash` contém apenas `current_password`, `password` e `password_confirmation`, mas o formulário `POST /pacientes` usa o campo `senha`. Em caso de erro de validação ou CPF duplicado (`return back()->withInput()`), a senha em texto plano do paciente é gravada em sessão flash no Redis.
9. **Cookies de sessão sem `Secure` explícito por padrão (`config/session.php`):** `'secure' => env('SESSION_SECURE_COOKIE')` (nulo por padrão se não configurado em produção) e `'encrypt' => false` para o payload armazenado no Redis.
10. **Exposição de PII em logs no driver `log` (`app/Lembretes/Canais/LogCanal.php`):** registra `telefone` e `mensagem` (incluindo primeiro nome, clínica, horário e `link_teleconsulta`) em texto plano no `stderr`.

---

## 9. Observabilidade

### 9.1 Mecanismos ativos no HEAD

- **Logs centralizáveis em `stderr`:** `.env.example` configura `LOG_CHANNEL=stderr` (`Monolog\Handler\StreamHandler` para `php://stderr`), permitindo coleta nativa por Docker/ECS/CloudWatch Logs sem escrita em arquivos locais.
- **Trilha de eventos de negócio em log:**
  - `RegistrarMudancaDeStatus` registra `Log::info('Status do agendamento alterado', ...)` com `agendamento_id`, `tenant_id`, `de`, `para`, `usuario_id`.
  - `AvisarListaEspera` registra `Log::info('Horário liberado avisado para a lista de espera', ...)` com `lista_espera_id`, `agendamento_id`.
  - `CanalComFallback` registra `Log::warning("Falha ao enviar lembrete por {$canal->nome()}", ...)` com `paciente_id` e mensagem de erro antes de acionar o fallback.
- **Rastreamento de erros (Sentry):** pacote `sentry/sentry-laravel ^4.1` integrado em `App\Exceptions\Handler::register()` via `Integration::captureUnhandledException($e)`. Ativado via `SENTRY_LARAVEL_DSN`, com `sample_rate = 1.0`, breadcrumbs de logs/SQL/cache/fila/HTTP habilitados e `send_default_pii = false` / `sql_bindings = false`.
- **Healthchecks:**
  - HTTP: `GET /health` retorna `200 OK` com `{"status":"ok"}`.
  - Docker (`docker-compose.yml`): `app` verifica `/tmp/horalis-pronto`, `postgres` executa `pg_isready -U horalis -d horalis`, `redis` executa `redis-cli ping`.
- **Auditoria de falhas assíncronas:** jobs esgotados após 3 tentativas são persistidos em `failed_jobs` (`driver: database-uuids`), consultáveis e reprocessáveis via `php artisan queue:failed` / `queue:retry`.

### 9.2 Ausências e limitações observadas

- **Healthcheck superficial (`GET /health`):** verifica apenas se Nginx + PHP-FPM respondem, sem testar conectividade com PostgreSQL, Redis ou S3. Além disso, `config/sentry.php` lista apenas `'/up'` em `ignore_transactions`, não `'/health'`, podendo gerar ruído caso o tracing seja ativado.
- **Sem logs estruturados em JSON nem correlação:** `LOG_STDERR_FORMATTER` não está configurado (saída em texto padrão do Monolog), e não há middleware injetando `request_id`/`trace_id`, `tenant_id` ou `user_id` no contexto global de logs (`Log::withContext`) nem nas tags do Sentry.
- **Sem métricas nem APM ativos:** `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`; não há instrumentação Prometheus/OpenTelemetry, métricas de latência p95/p99, profundidade da fila Redis (`notificacoes`), taxa de fallback WhatsApp → SMS ou crescimento de `failed_jobs`.
- **Sem visibilidade de entrega final de lembretes:** não existem webhooks da Meta (WhatsApp) nem da Twilio (SMS) para confirmar entrega/leitura/bounce; o sistema considera o lembrete entregue assim que a API externa responde HTTP `2xx`.
- **Contêineres sem healthcheck no `docker-compose.yml`:** `nginx`, `worker`, `scheduler` e `s3` não possuem `healthcheck` declarado.

---

## 10. Riscos

A tabela abaixo consolida os **riscos reais identificados diretamente no código do `HEAD`**, classificados por severidade (combinando probabilidade e impacto):

| ID | Severidade | Categoria | Descrição e Evidência no Código (`HEAD`) | Impacto | Mitigação Recomendada |
|---|---|---|---|---|---|
| **R-01** | **Crítica** | Segurança / Rede | **`TrustProxies::$proxies` zerado (`null`)** em `app/Http/Middleware/TrustProxies.php` (regressão introduzida no upgrade para Laravel 10). | Atrás de ALB/proxy, `throttle:api` bloqueia todos os clientes anônimos no mesmo IP do ALB; quebra detecção de HTTPS (`X-Forwarded-Proto`), URLs geradas e cookies `Secure`. | Restaurar `$proxies = '*'` (ou lista de CIDRs da VPC/ALB) e cobrir com teste automatizado de headers `X-Forwarded-*`. |
| **R-02** | **Crítica** | Segurança / LGPD | **Ausência de RBAC / controle de acesso por papel** (`AuthServiceProvider` vazio; `User::ehAdmin()` e `papel` não verificados em nenhum controller). | Usuários com papel `recepcao` visualizam `notas_clinicas`, `cpf` e baixam exames médicos (`/pacientes/{id}`, `/anexos/{id}`). | Implementar Laravel Policies/Gates restringindo notas clínicas, anexos e operações administrativas aos papéis adequados. |
| **R-03** | **Alta** | Isolamento Multi-Tenant | **`TenantScope` *fail-open* e sem RLS no PostgreSQL** (`app/Tenancy/TenantScope.php` omite filtro se `TenantContext::ativo()` for `false`; `tenant_id` é `nullable` em 7 tabelas e `users.tenant_id` não tem FK). | Um comando CLI, job ou rota que omita `IdentificarTenant`/`TenantContext::definir()` pode ler ou alterar dados de todas as clínicas silenciosamente. | Tornar `tenant_id NOT NULL` nas 7 tabelas, adicionar FK em `users.tenant_id`, adotar comportamento *fail-closed* (ou exigir escopo explícito `withoutGlobalScope`) e avaliar PostgreSQL RLS. |
| **R-04** | **Alta** | Consistência / Concorrência | **Condição de corrida e falta de validação de grade no agendamento Web** (`app/Http/Controllers/AgendamentoController.php` não usa `DB::transaction`, não usa `lockForUpdate()`, não valida `Profissional.ativo` nem faixas de `disponibilidades`). | *Double-booking* concorrente entre recepção e app do paciente; possibilidade de agendar com profissional inativo ou fora do horário de expediente. | Extrair caso de uso único de criação de agendamento compartilhado entre Web e API com transação + `lockForUpdate()` e avaliar constraint `EXCLUDE USING gist` no PostgreSQL. |
| **R-05** | **Alta** | Segurança / API | **Tokens Sanctum sem expiração e sem revogação** (`config/sanctum.php` tem `'expiration' => null`; `routes/api.php` não possui `DELETE /api/v1/auth/token`). | Dispositivos perdidos ou tokens vazados mantêm acesso permanente aos agendamentos do paciente. | Definir expiração razoável (`expiration`) e/ou fluxo de refresh + endpoint de logout/revogação de token. |
| **R-06** | **Alta** | Segurança / LGPD | **CPF em query string (`GET /pacientes/busca?cpf=...`) e `senha` fora de `Handler::$dontFlash`** (`routes/web.php`, `app/Exceptions/Handler.php`). | CPF registrado em logs de proxy/ALB e histórico do navegador; senha de paciente gravada em texto plano na sessão Redis em erro de validação. | Alterar busca por CPF para `POST` (ou corpo de requisição) e adicionar `'senha'` a `Handler::$dontFlash`. |
| **R-07** | **Alta** | Funcional / Domínio | **`AvisarListaEspera` não envia notificação real** (`app/Listeners/AvisarListaEspera.php` apenas marca `avisado_em = now()` e escreve `Log::info`, executando sincronamente). | Pacientes na lista de espera são marcados como "avisados" no banco/painel sem jamais receberem WhatsApp ou SMS, gerando falsa sensação operacional. | Enfileirar job assíncrono (`ShouldQueue`) utilizando `CanalLembrete` e só preencher `avisado_em` após envio efetivo. |
| **R-08** | **Alta** | Regra de Negócio | **Calendário de feriados móveis desatualizado desde 2020** (`config/feriados.php` lista apenas datas de 2019 e 2020). | Carnaval, Sexta-feira Santa e Corpus Christi não bloqueiam a agenda automaticamente desde 2021, permitindo marcações via API em feriados nacionais. | Calcular feriados móveis dinamicamente a partir do algoritmo da Páscoa e/ou permitir gestão de feriados por clínica/município no banco. |
| **R-09** | **Média** | Segurança / API | **CORS aberto (`allowed_origins = ['*']`) e ausência de rate limit em `POST /login` / limite frouxo em `POST /api/v1/auth/token`.** | Maior superfície para ataques de força bruta / *credential stuffing* e chamadas cross-origin não autorizadas. | Restringir `allowed_origins` via variável de ambiente e aplicar rate limit estrito (ex.: 5 req/min por IP+e-mail) em `/login` e `/api/v1/auth/token`. |
| **R-10** | **Média** | Integridade de Dados | **Sem `UNIQUE(tenant_id, cpf_hash)` no banco e sem validação de máquina de estados em `Agendamento::alterarStatus()`.** | Cadastros concorrentes podem criar CPFs duplicados na clínica; API `DELETE /api/v1/agendamentos/{id}` permite paciente cancelar consultas já realizadas (`realizado`) ou com falta (`faltou`), e Web permite qualquer transição arbitrária. | Criar `UNIQUE(tenant_id, cpf_hash)` (parcial `WHERE cpf_hash IS NOT NULL`) e validar transições permitidas por ator/status. |
| **R-11** | **Média** | Operação / Deploy | **`docker/entrypoint.sh` executa `migrate --force` e `db:seed --force` em todo boot de `php-fpm`** e `config/app.php` usa `maintenance.driver = file`. | Em deploy/autoscaling com múltiplas réplicas, migrations concorrentes podem travar ou falhar o boot; modo de manutenção não se propaga entre instâncias. | Executar migrations em job dedicado de pipeline/release (fora do entrypoint web) e configurar `maintenance.driver = cache` (Redis). |
| **R-12** | **Média** | Escalabilidade / Performance | **`Paciente::orderBy('nome')->get()` sem paginação em `/agendamentos/novo`, busca `ILIKE '%q%'` sem índice, ausência de índices compostos com `tenant_id`, e upload via `$arquivo->get()` em memória.** | Degradação progressiva de tempo de resposta e risco de OOM em clínicas com grande volume de pacientes/agendamentos ou uploads concorrentes. | Substituir `<select>` por busca assíncrona paginada, adicionar índices compostos `(tenant_id, ...)` + `pg_trgm` para nome, e usar streaming para o S3. |
| **R-13** | **Média** | Confiabilidade de Lembretes | **Reenfileiramento repetido após 1h em caso de falha permanente, risco de duplicidade em falha de persistência, e versão fixa `v18.0` da WhatsApp Graph API.** | Em `EnfileirarLembretes`, se um job falhar definitivamente (3 tentativas) e `lembrete_enviado_em` continuar `NULL`, após 1h de expiração do cache Redis o job voltará a ser enfileirado repetidamente por até 24h; se o `UPDATE` falhar após envio externo, o paciente recebe lembretes duplicados; `v18.0` pode ser descontinuada pela Meta. | Registrar estado de falha/tentativas no banco ou TTL proporcional à janela, adotar idempotência e monitorar/atualizar `WHATSAPP_API_VERSION`. |
| **R-14** | **Média** | Criptografia / Operação | **`HashCpf::gerar()` aceita `CPF_HASH_KEY` vazio silenciosamente e não há estratégia de rotação de `APP_KEY` / `CPF_HASH_KEY`.** | Se `CPF_HASH_KEY` não estiver definida no ambiente, hashes são gerados com chave vazia (`""`), quebrando buscas e enfraquecendo o *blind index*; rotação futura de chaves exige reprocessamento offline. | Falhar no boot (`RuntimeException`) se `CPF_HASH_KEY` estiver ausente/curta e documentar runbook de rotação de chaves. |
| **R-15** | **Média** | Timezone / Dados | **Colunas `agendamentos.inicio`/`fim` sem timezone (`timestamp without time zone`) comparadas com `now()` em `America/Sao_Paulo` e `CarbonImmutable::createFromFormat()` sem `$tenant->timezone`.** | Clínicas fora do fuso `America/Sao_Paulo` (suportado em `tenants.timezone`) podem sofrer desvios em `lembrete_enviado_em`, `avisado_em` e validações de horários passados. | Padronizar timestamps em UTC (`timestamptz`) ou aplicar explicitamente `$tenant->timezone` em todas as conversões de data/hora. |
| **R-16** | **Baixa** | Observabilidade / Manutenção | **Healthcheck `/health` raso (não valida DB/Redis/S3), sem `onOneServer()` no scheduler, inconsistência `password_resets` vs `password_reset_tokens` em `config/auth.php`, e ausência de CRUD web para profissionais, serviços, disponibilidades, bloqueios, usuários e lista de espera.** | Instância sem conectividade com dependências continua recebendo tráfego do ALB; risco de duplicidade caso `scheduler` seja escalado; administração de cadastros depende de seed/banco direto; `anexos` órfãos no S3 se a gravação no banco falhar após o `PUT`. | Criar endpoint de readiness verificando Postgres/Redis, adicionar `onOneServer()` + lock Redis ao scheduler, alinhar `config/auth.php` e implementar compensação/lifecycle no S3. |
