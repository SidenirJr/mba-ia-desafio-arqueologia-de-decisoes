# ADR-006: API REST versionada na URL dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Marcos Teixeira
- **Relates to:** [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Até fevereiro de 2021, o Horalis possuía apenas o painel web renderizado no servidor em Blade ([ADR-001](ADR-001-monolito-laravel-com-blade.md)), usado pela recepção e pelos profissionais das clínicas; os pacientes não acessavam o sistema diretamente (`docs/ARQUITETURA.md`).

Em `2021-02-17`, Rafael Lima e Beatriz Nogueira definiram o escopo da primeira versão do aplicativo mobile do paciente — consultar horários livres, agendar consulta, listar agendamentos e cancelar —, o que exigiu expor uma API HTTP (`contexto/slack/arquitetura.md`). Como aplicativos distribuídos em lojas (Apple/Google) não permitem forçar atualização imediata, versões antigas do app permanecem em uso por meses e não podem ter seu contrato quebrado.

**Needs Input:** O documento `docs/ARQUITETURA.md` (escrito em julho de 2019, seção "Próximos passos") previa que o app do paciente consumiria uma "API GraphQL" e que a agenda seria separada em um "microsserviço em 2020, quando o número de clínicas justificar". As fontes disponíveis não explicam por que GraphQL e a extração de microsserviço foram abandonados ao definir a API em fevereiro de 2021, nem se houve discussão formal antes de `2021-02-17`.

## Opções consideradas

- **API REST JSON no mesmo monólito (`routes/api.php`) com versionamento na URL (`/api/v1`)** *(escolhida)*: Reaproveita a base Laravel existente e explicita a versão no prefixo da rota. Segundo Beatriz Nogueira e Rafael Lima (`contexto/slack/arquitetura.md`, `2021-02-17`), a versão na URL facilita a visualização em logs, simplifica o roteamento e reduz a configuração no app mobile a uma base URL.
- **API REST com versionamento por HTTP Header** *(descartada)*: Sugerida por Marcos Teixeira em `2021-02-17` como abordagem mais "correta". Descartada por ser menos evidente nos logs, menos simples de rotear e menos prática como configuração de URL base no aplicativo.
- **API GraphQL e/ou microsserviço separado para agenda** *(não adotadas — Needs Input)*: Previstas em `docs/ARQUITETURA.md` (julho de 2019), mas não há registro nas fontes de 2021 de que tenham sido reavaliadas nem dos critérios usados para descartá-las.

## Decisão

Construir a API do aplicativo do paciente como uma API REST JSON dentro do mesmo monólito Laravel, registrada em `routes/api.php` com versionamento explícito na URL (`/api/v1`) e controllers dedicados sob `app/Http/Controllers/Api/V1/`:

- Endpoints iniciais da `v1`: emissão de token (`POST /api/v1/auth/token`), consulta de horários livres (`GET /api/v1/horarios` em `app/Http/Controllers/Api/V1/HorarioController.php`), listagem, criação e cancelamento de agendamentos (`GET /api/v1/agendamentos`, `POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}` em `app/Http/Controllers/Api/V1/AgendamentoController.php`), serializados via `app/Http/Resources/AgendamentoResource.php`.
- Caso mudanças incompatíveis de contrato sejam necessárias no futuro, cria-se `/api/v2` mantendo `/api/v1` ativa até que os clientes antigos atualizem.
- Para evitar agendamento duplo em requisições concorrentes pelo app, em `2021-04-06` (`7be0a67`) a criação de agendamento em `app/Http/Controllers/Api/V1/AgendamentoController.php` passou a executar em transação de banco (`DB::transaction`) com lock pessimista no profissional (`lockForUpdate()`), retornando HTTP `409` caso o horário já tenha sido ocupado.

## Consequências

### Positivas

- Reaproveitamento imediato dos models, banco de dados, regras de agenda e esteira de deploy do monólito Laravel, permitindo colocar `/api/v1` em produção em `2021-03-24`, cerca de cinco semanas após a decisão (`contexto/slack/arquitetura.md`).
- Clareza operacional em logs, roteamento e configuração do cliente mobile (URL base única).
- Estabilidade do contrato ao longo do tempo: em `2023-08-01`, Beatriz Nogueira registrou que o app 3.0 continuava operando sobre `/api/v1` sem necessidade de abrir `/api/v2` (`contexto/slack/arquitetura.md`), incorporando evoluções compatíveis como o reagendamento em `09c6423`.
- Proteção contra condições de corrida na marcação simultânea de horários por meio do lock pessimista com retorno explícito HTTP `409` (`7be0a67`).

### Negativas

- Compartilhamento de destino entre o painel Blade e a API do app: falhas no monólito ou em migrations de banco derrubam ambos os canais ao mesmo tempo, como ocorreu no incidente de `2022-04-12`, em que `GET /api/v1/agendamentos` e o fluxo de marcação retornaram erro 500 para clínicas ainda não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Compromisso de suportar versões antigas na URL por tempo prolongado caso uma futura `/api/v2` seja introduzida.
- **Needs Input:** As fontes não trazem métricas de desempenho, uso de locks sob alta concorrência ou eventuais gargalos de manutenção decorrentes de manter a API dentro do monólito após 2023.

## Evidências

### Commits

- `c1f87bc` (2021-03-09): `feat(api): horários livres do profissional`
- `5d1b376` (2021-03-11): `feat(api): agendamentos do paciente`
- `b267361` (2021-03-17): `feat(api): cancelamento pelo app`
- `4f09b9c` (2021-03-23): `test(api): endpoints da v1`
- `7be0a67` (2021-04-06): `fix(api): retorna 409 quando o horário já foi ocupado`
- `09c6423` (2024-01-16): `feat(api): reagendamento pelo app`

### Arquivos do repositório

- `routes/api.php`
- `app/Http/Controllers/Api/V1/HorarioController.php`
- `app/Http/Controllers/Api/V1/AgendamentoController.php`
- `app/Http/Resources/AgendamentoResource.php`
- `tests/Feature/Api/AgendamentosTest.php`

### Rastros

- `contexto/slack/arquitetura.md` (mensagens de `2021-02-17`, `2021-03-24` e `2023-08-01`)
- `docs/ARQUITETURA.md` (seção "Próximos passos", julho de 2019)
- `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Impacto", erros 500 em `/api/v1/agendamentos`)
