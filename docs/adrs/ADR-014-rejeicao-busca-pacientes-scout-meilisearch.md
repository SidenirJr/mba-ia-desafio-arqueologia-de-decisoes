# ADR-014: Rejeição de busca de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-06-06
- **Decisores:** Rafael Lima, Marcos Teixeira, Thiago Fonseca
- **Relates to:** [ADR-002](ADR-002-postgresql-como-banco-de-dados-principal.md)

## Contexto

Em `2023-05-09` (`contexto/slack/geral.md`), Marcos Teixeira relatou reclamações de clínicas maiores sobre a busca de pacientes por nome: quando a recepção digitava o nome com erro de digitação ou sem acento, o paciente não era encontrado. Marcos Teixeira e Thiago Fonseca propuseram experimentar Laravel Scout + Meilisearch em um container ao lado do worker para oferecer busca tolerante a erros de digitação. Rafael Lima autorizou a iniciativa explicitamente como um teste com prazo de duas semanas para avaliação.

A prova de conceito foi implementada em `2023-05-16` (`a08461f`, `0494bd3`) e colocada em uso na busca do painel em `2023-05-18` (`8629f57`), filtrando os resultados indexados por `tenant_id`. Durante o teste, em `2023-05-24`, Juliana Prado reportou que o índice do Instituto Ortopédico Serra Azul ficou desatualizado e pacientes novos não apareciam na busca; Thiago Fonseca diagnosticou que o Meilisearch havia reiniciado de madrugada e perdido as atualizações daquela janela, exigindo reindexação manual e criação de alertas.

## Opções consideradas

1. **Adotar Laravel Scout + Meilisearch em produção para busca de pacientes (rejeitada):** Adicionava busca tolerante a erros de digitação, mas exigia operar e monitorar um serviço stateful adicional (sincronização de índice, reindexação após falhas, backup e alertas) com ganho prático pequeno frente ao volume de dados existente.
2. **Manter a busca diretamente no PostgreSQL (mantida após reversão):** Continuar utilizando busca por nome via `ilike` (`PacienteController::index`) e busca exata por CPF via `cpf_hash` (`PacienteController::busca`) no PostgreSQL ([ADR-002](ADR-002-postgresql-como-banco-de-dados-principal.md)). Segundo Thiago Fonseca, a maior clínica possuía cerca de 30 mil pacientes, volume plenamente suportado pelo banco principal, com margem para aprimorar o filtro por nome no próprio PostgreSQL caso necessário.

## Decisão

Em `2023-06-06`, ao encerrar o período de teste de duas semanas, a equipe concluiu que o benefício não compensava o custo operacional e **rejeitou a adoção de Laravel Scout + Meilisearch**, revertendo integralmente os três commits da prova de conceito na branch `main` (`a9de541`, `307e564`, `c99efbb`):

- remoção das dependências `laravel/scout`, `meilisearch/meilisearch-php` e `http-interop/http-factory-guzzle` do `composer.json` e exclusão de `config/scout.php`;
- remoção da trait `Searchable` de `app/Models/Paciente.php` e retorno de `app/Http/Controllers/PacienteController.php` para busca via `where('nome', 'ilike', ...)`;
- remoção do serviço `meilisearch` do `docker-compose.yml` e desligamento do container em produção em `2023-06-07`.

## Consequências

### Positivas

- Evita introduzir e manter um serviço stateful adicional (índice, reindexação em falhas de sincronização, backup e alertas) em produção e no ambiente de desenvolvimento.
- Mantém o PostgreSQL como única fonte de verdade para listagem e busca de pacientes, eliminando risco de divergência entre o banco e um índice externo (como ocorreu na clínica Serra Azul em `2023-05-24`).
- Reduz dependências de terceiros no `composer.json`.

### Negativas

- A busca por nome no painel continua baseada em `ilike` no PostgreSQL, sem tolerância nativa a erros de digitação ou omissão de acentos, mantendo em aberto a queixa relatada pelas clínicas maiores até eventual melhoria no filtro do próprio banco.

## Evidências

### Commits

- `a08461f` (`2023-05-16`) — `feat: busca de pacientes com scout (poc)` (Marcos Teixeira)
- `0494bd3` (`2023-05-16`) — `chore: meilisearch no compose` (Thiago Fonseca)
- `8629f57` (`2023-05-18`) — `feat: indexa pacientes no meilisearch` (Marcos Teixeira)
- `a9de541` (`2023-06-06`) — `Revert "feat: indexa pacientes no meilisearch"` (Marcos Teixeira)
- `307e564` (`2023-06-06`) — `Revert "chore: meilisearch no compose"` (Marcos Teixeira)
- `c99efbb` (`2023-06-06`) — `Revert "feat: busca de pacientes com scout (poc)"` (Marcos Teixeira)

### Arquivos do repositório

- `composer.json`
- `docker-compose.yml`
- `config/scout.php` (criado em `a08461f` e removido em `c99efbb`)
- `app/Models/Paciente.php`
- `app/Http/Controllers/PacienteController.php`

### Rastros

- `contexto/slack/geral.md` (proposta e aprovação do teste em `2023-05-09`, ativação em `2023-05-18`, incidente na Serra Azul em `2023-05-24`, rejeição e reversão em `2023-06-06`, desligamento do container em `2023-06-07`)
