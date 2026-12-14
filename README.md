# Arqueologia de Decisões — Horalis (2019–2025)

Este repositório contém a reconstrução das decisões arquiteturais (ADRs) e o retrato da arquitetura atual (HLD e diagramas C4 níveis 1 a 3) da **Horalis**, um SaaS multi-tenant de agendamento para clínicas em PHP 8.2 / Laravel 10, reconstruídos exclusivamente a partir do código-fonte, do histórico completo do Git (161 commits, de abril de 2019 a novembro de 2025) e dos rastros preservados em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

> O enunciado original do desafio está disponível no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

---

## 1. Ferramentas de IA usadas e o papel de cada uma

Todo o trabalho foi conduzido com **Antigravity CLI** (modelo Gemini em modo de raciocínio avançado) atuando como coordenador, apoiado por **subagents especializados executados em paralelo** e por **verificações determinísticas em terminal** (`git` e `plantuml.jar`):

| Papel / Ferramenta | Escopo de atuação |
|---|---|
| **Agente Coordenador (Antigravity CLI)** | Leitura do enunciado, definição da estratégia de investigação, cruzamento entre os relatórios dos subagents, resolução de conflitos entre fontes, aplicação da regra dos 3 Es (Estrutural, Evidente, Estável), definição do grafo fechado de relações entre ADRs e redação deste `README.md`. |
| **Subagent 1 — Pesquisador de Rastros (`research`, read-only)** | Leitura integral dos 8 arquivos de rastros (`contexto/LEIA-ME.md`, atas, e-mail da DPO, exports de `#arquitetura` e `#geral`, `docs/ARQUITETURA.md` e postmortem de `2022-04-12`), extraindo fatos com datas, contradições e lacunas (`Needs Input`). |
| **Subagent 2 — Arqueólogo do Git (`research`, read-only)** | Varredura completa dos 161 commits (`git log --reverse`, `git show`) para mapear marcos técnicos, hashes, caminhos de arquivos, mecanismos removidos até o `HEAD` e candidatos não arquiteturais. |
| **Subagent 3 — Auditor do Estado Atual (`research`, read-only)** | Inspeção direta do código no `HEAD` (`docker-compose.yml`, `docker/`, `composer.json`, `routes/`, `app/`, `config/`, `database/migrations/`, `resources/views/`, `tests/`) sem confiar em `docs/ARQUITETURA.md`. |
| **Subagents 4, 5 e 6 — Escritores de ADRs e Índice (em paralelo)** | Redação das 14 ADRs em formato MADR em 3 lotes disjuntos (`ADR-001`–`005`, `ADR-006`–`010`, `ADR-011`–`014` + `docs/adrs/README.md`), validando cada hash com `git cat-file -e` e cada caminho com `git log main --oneline -- <caminho>`. |
| **Subagent 7 — Arquiteto do HLD (em paralelo)** | Redação do `docs/HLD.md` conferido diretamente no código do `HEAD`, cobrindo todas as 10 seções exigidas e linkando as ADRs vigentes. |
| **Subagent 8 — Especialista C4 PlantUML (em paralelo)** | Criação de `docs/c4/horalis-c1.puml`, `horalis-c2.puml` e `horalis-c3.puml` com a biblioteca padrão `<C4/...>` do PlantUML e checagem de compilação. |
| **Subagent 9 — Validador Independente** | Auditoria final automatizada e manual contra todos os critérios de aceite: contagem e ordenação de ADRs, integridade de todos os hashes e caminhos citados, coerência 1-para-1 entre metadados e grafo Mermaid, verificação de `Needs Input` e divergências, aderência do HLD e C4 ao `HEAD`, compilação com `plantuml.jar -checkonly` e `git diff` das restrições. |
| **Ferramentas determinísticas locais (`git`, `java` + `plantuml.jar`)** | Prova objetiva de existência de commits/arquivos, verificação de imutabilidade fora dos diretórios permitidos e validação sintática dos arquivos `.puml`. |
| **Claude Code (Sonnet 5.5) — rodada de revisão** | Aplicou o feedback da revisão (remoção da ADR-014 de Scout/Meilisearch, que era um experimento revertido e não decisão, migrada para os candidatos descartados; renumeração da ADR-015 para ADR-014 para manter a numeração sem buracos) e conduziu uma checagem independente dos critérios de aceite, que apontou e corrigiu uma citação do Slack inexata neste README. |

---

## 2. Organização do trabalho

O fluxo foi dividido em cinco fases sequenciais com paralelismo dentro das fases de investigação e produção:

1. **Investigação paralela das três fontes de verdade (sem misturar contextos):**
   - **Rastros:** leitura a partir de `contexto/LEIA-ME.md` para mapear o que foi preservado, o que se perdeu e onde as fontes discordam.
   - **Histórico Git:** levantamento cronológico completo dos 161 commits (`c5c258b` em `2019-04-01` até `989d7cc` em `2025-11-18`; `c6caa5f` e `683762f` são de contexto e enunciado, fora da contagem), verificando `git show` nos commits estruturais e nos reverts.
   - **Código no `HEAD`:** auditoria independente dos 7 contêineres do `docker-compose.yml`, das 13 tabelas resultantes das 26 migrations, das rotas Web e API `/api/v1`, dos módulos de domínio, segurança, observabilidade e riscos reais.
2. **Consolidação do catálogo de decisões e filtragem pela regra dos 3 Es:**
   - Cruzamento dos três relatórios para separar decisões arquiteturais genuínas (estruturais, evidentes e estáveis) de manutenção rotineira, bugfixes e refatorações locais.
   - Garantia de **uma única decisão por ADR** (separando, por exemplo, API REST `/api/v1` da escolha do Sanctum, e migração para AWS de anexos em S3 e sessões em Redis).
   - Fechamento de um grafo único de 12 relações entre as 14 ADRs, garantindo simetria bidirecional nos pares `supersedes`/`superseded by`, `amends`/`amended by` e `relates to`.
   - Identificação explícita de cada lacuna (`Needs Input`) e da divergência de motivação na unificação de schemas.
3. **Produção paralela em arquivos disjuntos:**
   - 5 subagents escreveram simultaneamente: ADRs 001–005, ADRs 006–010, ADRs 011–014 + `docs/adrs/README.md`, `docs/HLD.md` e os 3 diagramas PlantUML em `docs/c4/`.
4. **Compilação dos diagramas e documentação do processo:**
   - Execução de `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` confirmando código de saída `0`.
   - Substituição do `README.md` raiz por este relato do processo e guia de navegação.
5. **Validação independente:**
   - Execução de um agente validador dedicado para conferir cada checkbox dos critérios de aceite, corrigir qualquer apontamento encontrado e comprovar via `git diff` que nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md` foi alterado.

---

## 3. Prompts escritos e adaptados

Abaixo estão três prompts reais utilizados para orientar os subagents durante a investigação e a produção dos artefatos.

### Prompt 1 — Investigação de rastros com foco em contradições e `Needs Input`

```text
Você é o Pesquisador de Rastros do projeto Horalis.
Leia INTEGRALMENTE todos os arquivos de rastros:
1. Todos os arquivos em contexto/ (comece por contexto/LEIA-ME.md)
2. docs/ARQUITETURA.md
3. Todos os arquivos em docs/postmortems/

NÃO invente nada. Extraia com precisão cirúrgica:
- Todas as decisões técnicas mencionadas, com datas exatas (AAAA-MM-DD),
  motivo/contexto citando arquivo e trecho, alternativas consideradas,
  consequências positivas/negativas e relações entre decisões.
- DIVERGÊNCIAS ENTRE FONTES: liste explicitamente qualquer contradição
  entre rastros sobre motivo, data ou natureza de uma decisão, citando
  os arquivos exatos e participantes.
- LACUNAS (Needs Input): liste explicitamente o que foi perdido e todas
  as decisões onde o porquê ou as alternativas não constam nas fontes.
- Candidatos presentes nos rastros que NÃO são decisões arquiteturais.
```

### Prompt 2 — Redação de ADRs em MADR com prova obrigatória no Git

```text
Escreva as ADRs atribuídas em docs/adrs/ seguindo rigorosamente o padrão MADR:
- Metadados: Status em inglês exato (Accepted | Superseded | Rejected),
  Data (AAAA-MM-DD) coincidindo com commit ou rastro citado dentro da janela
  da decisão, Decisores, e relações nos termos exatos (Supersedes, Superseded by,
  Amends, Amended by, Depends on, Relates to) com link relativo para a outra ADR.
- Corpo: Contexto, Opções consideradas, Decisão, Consequências (Positivas e
  Negativas) e Evidências (Commits, Arquivos do repositório e Rastros).
- NUNCA traduza "Needs Input". Sempre que as fontes não responderem o porquê
  ou as alternativas, registre "Needs Input" indicando exatamente o que falta saber.
- Onde as fontes divergirem (ata de 2022-05-20 vs. #geral de 2023-10-17),
  registre a divergência e justifique a fonte adotada.
- Antes de encerrar, valide TODOS os hashes com `git cat-file -e <hash>` e
  TODOS os caminhos com `git log main --oneline -- <caminho>`, sem usar globs.
```

### Prompt 3 — Auditoria independente dos critérios de aceite

```text
Você é o Validador Independente da entrega da Horalis.
Audite sistematicamente TODOS os critérios de aceite sem assumir que o que
foi escrito está correto:
1. Verifique docs/adrs/ADR-*.md: quantidade (8 a 16), numeração contínua a
   partir de 001, ordem cronológica não decrescente, status e termos de relação
   em inglês, data dentro da janela da decisão e presença das seções MADR.
2. Extraia TODOS os hashes e TODOS os caminhos citados em todas as ADRs e
   valide um a um via `git cat-file -e` e `git log main --oneline -- <caminho>`.
3. Confira simetria de supersedes/superseded by e amends/amended by, e valide
   biunivocidade 1-para-1 entre os metadados das ADRs e o grafo Mermaid de
   docs/adrs/README.md.
4. Confira docs/HLD.md e docs/c4/*.puml contra o HEAD real do repositório
   (garantindo ausência de itens removidos como MailHog, MinIO, Meilisearch,
   schema por clínica e disco local de anexos) e execute
   `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.
5. Valide as restrições de git: ancestralidade do commit base e `git diff --stat`
   vazio fora de docs/adrs/, docs/HLD.md, docs/c4/ e README.md.
```

---

## 4. Erros concretos da IA identificados e corrigidos

Durante o processo, a conferência cruzada contra o código e o histórico do Git revelou erros e armadilhas concretas que foram interceptadas antes da versão final:

### Erro 1 — Supor `TrustProxies::$proxies = '*'` como vigente no `HEAD`
- **O que a IA afirmou:** Ao analisar o histórico do Git para a migração de infraestrutura, o subagent arqueólogo reportou a partir do commit `69b2887` (`2021-05-11`, `chore: configuração para rodar atrás do load balancer`) que a aplicação confiava em proxies com `protected $proxies = '*';` em `app/Http/Middleware/TrustProxies.php`.
- **Evidência que denunciou o erro:** O cruzamento com o relatório do Auditor do `HEAD` apontou `protected $proxies;` (valor `null`) na linha 15 de `app/Http/Middleware/TrustProxies.php`. Rodando `git log -p -- app/Http/Middleware/TrustProxies.php`, confirmou-se que o commit `40d1dc9` (`2023-07-11`, `chore: upgrade para laravel 10 e php 8.2`) sobrescreveu acidentalmente `$proxies = '*'` de volta para `protected $proxies;`.
- **Correção feita:** Em vez de descrever `TrustProxies = '*'` como ativo hoje no `docs/HLD.md`, documentamos a regressão real na seção de **Segurança** e no catálogo de **Riscos** do HLD, preservando na `ADR-008` o fato histórico original de `69b2887`.

### Erro 2 — Tratar MinIO como o container S3 local atual com base nos rastros do Slack
- **O que a IA afirmou:** A leitura dos rastros (`contexto/slack/arquitetura.md`, `2021-08-10 11:12`, onde Thiago Fonseca afirma *"e eu o disco s3 (minio no compose de dev) e um comando pra copiar o que já tá em storage/app/anexos"*) levou o resumo inicial de rastros a apontar **MinIO** como o serviço S3 local em desenvolvimento.
- **Evidência que denunciou o erro:** A inspeção direta do `docker-compose.yml` no `HEAD` e do commit `23ac85a` (`2025-07-08`, `chore(infra): bucket criado na subida do s3 local`) provou que os serviços `minio/minio` e `minio/mc` (`s3-bucket`) foram removidos e substituídos por **`adobe/s3mock:4.7.0`** na porta `9090`.
- **Correção feita:** Tanto `docs/HLD.md` quanto `docs/c4/horalis-c2.puml` retratam fielmente `adobe/s3mock:4.7.0` (em dev) / Amazon S3 (em produção), eliminando qualquer menção ao MinIO como container vigente e mantendo a referência histórica correta apenas na evolução documentada da `ADR-009`.

### Erro 3 — Risco de promover refatoração interna e tuning operacional a ADRs autônomas
- **O que a IA propôs na triagem inicial:** Na primeira lista consolidada de marcos do Git, a extração de `App\Agenda\Disponibilidade` (commits `e3b2252` e `8cd4f7d`, jan–fev/2025) e o ajuste de `timeout`/`tries`/`backoff` dos jobs de lembrete (`83763e2`, `2024-03-12`) apareceram como candidatos a ADRs próprias.
- **Evidência que denunciou o erro:** A inspeção via `git show --stat e3b2252 8cd4f7d` e `contexto/slack/arquitetura.md` (`2024-03-12`) mostrou que `App\Agenda\Disponibilidade` é uma refatoração interna de organização/DRY sem alteração de fronteira arquitetural ou infraestrutura, e `83763e2` é tuning de parâmetros de execução sobre uma arquitetura de filas já decidida na `ADR-004` — ambos falhando na regra dos 3 Es (não estruturais e facilmente alteráveis).
- **Correção feita:** Ambos foram removidos da lista de ADRs e documentados explicitamente na seção de **Candidatos avaliados que não viraram ADR** em `docs/adrs/README.md` (com evidências e justificativa pela regra dos 3 Es), mantendo `83763e2` apenas como nota de evolução operacional dentro da `ADR-004`.

### Erro 4 — Atribuição incorreta da rota `/health` ao `LoginController` e omissão de `scheduler -> Sentry` no C4
- **O que a IA gerou:** Na primeira versão dos diagramas PlantUML, o subagent especialista em C4 desenhou `Rel(nginx, login_ctrl, "Encaminha /login e /health", "FastCGI / TCP :9000")` em `docs/c4/horalis-c3.puml` e omitiu a relação do container `scheduler` com o `Sentry` em `docs/c4/horalis-c2.puml`.
- **Evidência que denunciou o erro:** Na auditoria final do Validador Independente, a leitura direta de `routes/web.php` (linha 12) mostrou que `GET /health` é uma rota closure inline (`Route::get('/health', fn () => response()->json(['status' => 'ok']))`) — não pertencendo ao `LoginController` —, e o cruzamento com `docs/HLD.md` e `app/Exceptions/Handler.php` confirmou que o `scheduler` executa a mesma imagem Laravel e também envia exceções não tratadas ao Sentry.
- **Correção feita:** Corrigiu-se o roteamento em `docs/c4/horalis-c3.puml` (separando `GET/POST /login`, `POST /logout` via `auth` e documentando `/health` como closure inline de `routes/web.php`), adicionou-se `Rel(scheduler, sentry, ..., "HTTPS/JSON")` em `docs/c4/horalis-c2.puml` e reexecutou-se `plantuml.jar -checkonly` com código de saída `0`.

---

## 5. Navegação da entrega e ordem sugerida de leitura

### Estrutura dos entregáveis

```text
.
├── README.md                          # Este documento (processo, IA, erros e guia de leitura)
└── docs/
    ├── HLD.md                         # High Level Design da Horalis no HEAD (estado atual)
    ├── adrs/
    │   ├── README.md                  # Índice cronológico, grafo Mermaid e candidatos descartados
    │   ├── ADR-001-monolito-laravel-com-blade.md
    │   ├── ADR-002-postgresql-como-banco-de-dados-principal.md
    │   ├── ADR-003-multitenancy-schema-por-clinica.md
    │   ├── ADR-004-fila-assincrona-redis-para-lembretes.md
    │   ├── ADR-005-abstracao-canal-lembrete-e-sms-twilio.md
    │   ├── ADR-006-api-rest-versionada-no-monolito.md
    │   ├── ADR-007-autenticacao-api-com-laravel-sanctum.md
    │   ├── ADR-008-migracao-vps-para-aws-stateless.md
    │   ├── ADR-009-anexos-no-s3-com-urls-pre-assinadas.md
    │   ├── ADR-010-sessoes-e-cache-no-redis.md
    │   ├── ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md
    │   ├── ADR-012-multitenancy-schema-unico-com-tenant-id.md
    │   ├── ADR-013-eventos-de-dominio-para-mudanca-de-status.md
    │   └── ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md
    └── c4/
        ├── horalis-c1.puml            # C4 Nível 1 — Contexto do Sistema (HEAD)
        ├── horalis-c2.puml            # C4 Nível 2 — Containers e protocolos (HEAD)
        └── horalis-c3.puml            # C4 Nível 3 — Componentes do container app (HEAD)
```

### Ordem sugerida de leitura

1. **[`docs/HLD.md`](docs/HLD.md)** — Comece pelo retrato consolidado de como a Horalis opera hoje (objetivo técnico, contêineres, fluxos, modelo de dados, interfaces públicas, segurança, observabilidade e riscos abertos no código).
2. **Diagramas C4 ([`horalis-c1.puml`](docs/c4/horalis-c1.puml) → [`horalis-c2.puml`](docs/c4/horalis-c2.puml) → [`horalis-c3.puml`](docs/c4/horalis-c3.puml))** — Complemente a visão do HLD descendo do contexto externo aos 7 contêineres e aos componentes internos da aplicação Laravel.
3. **[`docs/adrs/README.md`](docs/adrs/README.md)** — Veja a linha do tempo de 2019 a 2023, o grafo de relações entre as 14 decisões e o julgamento dos 9 candidatos descartados pela regra dos 3 Es.
4. **ADRs individuais (`docs/adrs/ADR-001` a `ADR-014`)** — Aprofunde-se no contexto, alternativas, evidências (commits, arquivos e rastros), marcações de `Needs Input` e na divergência registrada na [`ADR-012`](docs/adrs/ADR-012-multitenancy-schema-unico-com-tenant-id.md).
