# ADR-012: Multi-tenancy em schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Supersedes:** [ADR-003](ADR-003-multitenancy-schema-por-clinica.md)
- **Depends on:** [ADR-011](ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md)
- **Relates to:** [ADR-007](ADR-007-autenticacao-api-com-laravel-sanctum.md)

## Contexto

Em `2022-04-12`, o deploy da release 2.14 (adição da coluna `convenio` e índice em `agendamentos`) executou `php artisan tenants:migrate` sequencialmente em 380 schemas de clínicas (`docs/postmortems/2022-04-12-deploy-travado.md`). Como cada schema levou cerca de 50 segundos, a migração durou aproximadamente 5h30 (10h12 às 15h44), mantendo código novo convivendo com schemas não migrados. Todas as 380 clínicas sofreram erros 500 no painel e na API durante algum intervalo, cerca de 1.900 lembretes atrasaram, cerca de 300 deixaram de ser enviados e 112 chamados foram abertos no suporte.

Com a previsão comercial de ultrapassar 600 clínicas até o fim de 2023, o postmortem abriu a ação de reavaliar o modelo de multi-tenancy até `2022-05-20`. Na reunião de `2022-05-20` (`contexto/atas/2022-05-20-reuniao-tenancy.md`), a equipe definiu que a nova abordagem precisava resolver dois problemas estruturais: (1) o tempo de migration crescendo linearmente com o número de clínicas e (2) o estado misto durante o deploy.

### Divergência entre fontes

Há uma divergência explícita nos rastros sobre o motivo principal da unificação do banco:

- Em `contexto/slack/geral.md` (`2023-10-17`), ao montar slides para o conselho, Helena Duarte afirmou que *"a unificação do banco foi pra economizar no RDS"*, e Thiago Fonseca confirmou que *"a conta caiu bastante depois disso"*, sem corrigir a motivação.
- Em `contexto/atas/2022-05-20-reuniao-tenancy.md` (`2022-05-20`), a ata contemporânea da reunião decisória registra expressamente que a redução de conexões, metadados e porte da instância do RDS foi mencionada por Thiago Fonseca apenas como um **"efeito colateral bem-vindo"**, acrescentando: **"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."**

**Fonte adotada e justificativa:** Esta ADR adota a ata contemporânea de `2022-05-20`, corroborada pelo postmortem de `2022-04-12` (`docs/postmortems/2022-04-12-deploy-travado.md`), como fonte autoritativa da motivação. Trata-se do registro primário produzido durante a reunião decisória com toda a equipe técnica envolvida, enquanto a troca de mensagens no `#geral` ocorreu 17 meses depois, de memória e em contexto comercial/executivo, confundindo um efeito colateral positivo com a causa real da mudança.

## Opções consideradas

Quatro opções foram avaliadas na reunião de `2022-05-20` (`contexto/atas/2022-05-20-reuniao-tenancy.md`):

1. **(a) Manter um schema por clínica com migrations em paralelo (descartada):** Juliana Prado apresentou um protótipo com 8 workers em paralelo reduzindo o tempo de 5h30 para cerca de 50 minutos. Descartada por apenas encurtar o problema sem mudar sua natureza: o tempo continuaria crescendo com o número de clínicas, o deploy continuaria com estado misto e a criação paralela de índices em tabelas grandes degradaria o banco durante o uso.
2. **(b) Um banco de dados por clínica (descartada):** Levantada por Thiago Fonseca por completude e descartada por agravar a execução de migrations (380 bancos com conexões distintas), elevar custos e pressionar o limite de conexões do RDS.
3. **(c) Schema único com Row Level Security (RLS) do PostgreSQL (descartada):** Proposta por Beatriz Nogueira e descartada por dois motivos: (i) conflito com connection pooling, com risco de uma requisição ou job herdar a variável de sessão de outra clínica em conexões reaproveitadas; e (ii) falta de domínio do time em políticas de RLS, com erros difíceis de detectar em testes.
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação (escolhida):** Proposta por Rafael Lima e Marcos Teixeira, permitindo migrations únicas independentes da quantidade de clínicas e eliminando o estado misto em deploys.

## Decisão

Substituir o modelo de um schema por clínica ([ADR-003](ADR-003-multitenancy-schema-por-clinica.md)) por **schema único (`public`) com coluna `tenant_id`** em todas as tabelas da clínica e isolamento lógico na camada de aplicação, condicionado à conclusão prévia da criptografia de campos sensíveis ([ADR-011](ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md)):

- **Escopo global e contexto de tenant (`396964c`):** Criar `App\Tenancy\TenantContext`, `App\Tenancy\TenantScope` e a trait `App\Tenancy\BelongsToTenant`, aplicada aos models da clínica para filtrar automaticamente consultas por `tenant_id` e preencher o campo na criação de registros.
- **Identificação do tenant por middleware (`e75b0d0`, `9356b12`):** Criar o middleware `App\Http\Middleware\IdentificarTenant`, que resolve o tenant a partir do usuário autenticado e popula `TenantContext`. Na API `/api/v1` ([ADR-007](ADR-007-autenticacao-api-com-laravel-sanctum.md)), o commit `9356b12` removeu o middleware temporário por cabeçalho `X-Clinica` e passou a aplicar `['auth:sanctum', 'tenant']`, identificando a clínica diretamente pelo dono do token Sanctum.
- **Unificação das tabelas e dados (`08fab1a`, `f60eb60`, `827b1b7`, `d7a7363`):** Consolidar todas as migrations no schema `public` adicionando `tenant_id` indexado às tabelas da clínica (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`), executar a cópia e conferência de contagens dos schemas `clinica_<slug>` em janela de sábado reportada como concluída em `2022-06-27` (`contexto/slack/arquitetura.md`), remover `tenants:migrate`, `GerenciadorSchemas`, `DefinirSchemaTenant` e a coluna `tenants.schema` (`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`), e excluir o comando temporário `UnificarSchemas` após o uso (`d7a7363`).
- **Garantia automatizada de isolamento (`f61f605`, `9356b12`):** Introduzir a suíte `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` cobrindo painel web, busca por CPF, anexos e API `/api/v1`.

## Consequências

### Positivas

- Migrations passam a rodar uma única vez via `php artisan migrate`, com tempo independente do número de clínicas.
- Elimina o estado misto entre clínicas durante deploys.
- Como efeito colateral bem-vindo registrado na ata e confirmado posteriormente em produção, houve redução no número de conexões, metadados no PostgreSQL e custo do RDS.
- Simplifica a autenticação da API `/api/v1`, removendo a dependência do cabeçalho `X-Clinica` após a autenticação pelo token Sanctum.

### Negativas

- O isolamento deixa de ser físico (por schema) e passa a depender da disciplina na camada de aplicação: consultas via `DB::table`, SQL cru ou `withoutGlobalScopes()` podem vazar dados entre clínicas se não filtrarem `tenant_id` explicitamente.
- Exige manutenção contínua de testes automatizados de isolamento entre clínicas e revisão rigorosa de consultas fora do Eloquent padrão.
- Aumentou a criticidade da proteção de dados sensíveis no banco compartilhado, impondo a entrega prévia da criptografia de campos ([ADR-011](ADR-011-criptografia-de-campos-sensiveis-e-hash-cpf.md)).

## Evidências

### Commits

- `396964c` (`2022-06-07`) — `feat: escopo global de tenant nos models` (Rafael Lima)
- `e75b0d0` (`2022-06-08`) — `feat: middleware IdentificarTenant` (Rafael Lima)
- `08fab1a` (`2022-06-09`) — `feat: tabelas da clínica no schema public com tenant_id` (Marcos Teixeira)
- `f60eb60` (`2022-06-14`) — `chore: comando para copiar os dados dos schemas` (Rafael Lima)
- `f61f605` (`2022-06-21`) — `test: isolamento entre clínicas` (Marcos Teixeira)
- `827b1b7` (`2022-06-28`) — `refactor: remove schema por clínica` (Rafael Lima)
- `9356b12` (`2022-07-12`) — `fix(api): tenant identificado pelo dono do token` (Beatriz Nogueira)
- `d7a7363` (`2022-08-09`) — `chore: remove comandos de migração já executados` (Thiago Fonseca)

### Arquivos do repositório

- `app/Tenancy/TenantContext.php`
- `app/Tenancy/TenantScope.php`
- `app/Tenancy/BelongsToTenant.php`
- `app/Http/Middleware/IdentificarTenant.php`
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
- `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`

### Rastros

- `contexto/atas/2022-05-20-reuniao-tenancy.md` (ata da reunião decisória com as 4 opções, escolha e nota explícita de que economia de RDS não foi o motivo)
- `docs/postmortems/2022-04-12-deploy-travado.md` (incidente motivador da reavaliação)
- `contexto/slack/arquitetura.md` (conclusão da janela de migração em `2022-06-27`)
- `contexto/slack/geral.md` (fonte divergente de `2023-10-17` sobre economia no RDS)
