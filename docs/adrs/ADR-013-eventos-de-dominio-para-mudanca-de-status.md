# ADR-013: Eventos de domínio internos para mudança de status de agendamento

- **Status:** Accepted
- **Data:** 2022-10-04
- **Decisores:** Needs Input (commits de implementação feitos por Marcos Teixeira e Juliana Prado; não há registro nos rastros de quem deliberou ou aprovou a decisão)
- **Relates to:** [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Até outubro de 2022, alterações de status na entidade `Agendamento` eram executadas diretamente nos controllers do painel web e da API v1. Em `2022-10-04` (`8aad4ed`), as transições de status passaram a ser encapsuladas no método `Agendamento::alterarStatus()`, disparando um evento de domínio interno do Laravel (`AgendamentoStatusAlterado`). Dois dias depois (`9c5c3ab`), foi registrado um listener de log para auditar mudanças de status e, em `2023-11-14` (`3f24942`), um segundo listener passou a reagir a cancelamentos para avisar a lista de espera.

**Needs Input:** Não existe nenhum rastro em `contexto/` ou `docs/` discutindo esta decisão. Não está documentado nas fontes qual problema específico ou demanda de produto motivou a introdução de eventos de domínio internos em outubro de 2022.

## Opções consideradas

**Needs Input:** As fontes disponíveis não registram quais alternativas arquiteturais foram avaliadas antes da adoção de eventos internos síncronos do Laravel. Em particular, não há evidência de discussão sobre:

- invocar os efeitos colaterais diretamente a partir de classes de serviço de aplicação;
- executar os listeners de forma assíncrona em fila (implementando `ShouldQueue`);
- registrar o histórico de mudanças de status em uma tabela de auditoria no banco de dados em vez do log da aplicação.

## Decisão

Centralizar todas as transições de status no método `Agendamento::alterarStatus(string $status)` e desacoplar efeitos colaterais por meio do evento interno síncrono `App\Events\AgendamentoStatusAlterado` e de listeners explicitamente mapeados em `App\Providers\EventServiceProvider` (`shouldDiscoverEvents()` retorna `false`):

- **Disparo centralizado (`8aad4ed`):** `Agendamento::alterarStatus()` ignora chamadas em que o status novo é igual ao atual, persiste a alteração e dispara `AgendamentoStatusAlterado::dispatch($this, $anterior)`. Os controllers do painel web e da API v1 passaram a delegar a transição a esse método.
- **Auditoria em log (`9c5c3ab`):** O listener `App\Listeners\RegistrarMudancaDeStatus` registra via `Log::info` o `agendamento_id`, `tenant_id`, status anterior (`de`), status novo (`para`) e `usuario_id`.
- **Reação a cancelamentos para lista de espera (`3f24942`):** O listener `App\Listeners\AvisarListaEspera` verifica se o novo status é `Agendamento::CANCELADO`, busca entradas pendentes em `ListaEspera` para o mesmo `tenant_id`, `data_desejada` e profissional (ou sem preferência de profissional), grava `avisado_em` e registra o aviso em `Log::info`.

**Needs Input:** Não há registro nas fontes informando se havia previsão de evoluir `AvisarListaEspera` para disparar notificações externas reais (como WhatsApp ou SMS) aos pacientes da lista de espera além de marcar `avisado_em` e registrar em log.

## Consequências

### Positivas

- Desacopla a persistência da mudança de status dos efeitos colaterais associados, permitindo adicionar novos comportamentos (como `AvisarListaEspera` em 2023) sem alterar `Agendamento` nem os controllers web e da API.
- Garante comportamento consistente entre painel web e API v1 ao centralizar a transição em `Agendamento::alterarStatus()`.
- Aproveita o barramento de eventos nativo do monólito Laravel ([ADR-001](ADR-001-monolito-laravel-com-blade.md)) sem introduzir infraestrutura adicional.

### Negativas

- Como os listeners são executados de forma síncrona no ciclo da requisição HTTP, qualquer lentidão ou exceção em um listener impacta diretamente o tempo de resposta e o fluxo de alteração de status.
- A trilha de auditoria (`RegistrarMudancaDeStatus`) fica restrita aos logs da aplicação, sem persistência estruturada consultável no banco de dados.
- `AvisarListaEspera` apenas marca `avisado_em` e escreve em log, sem enviar notificação externa ao paciente (comportamento confirmado no código, mas sem justificativa registrada nas fontes — **Needs Input**).

## Evidências

### Commits

- `8aad4ed` (`2022-10-04`) — `feat: evento de mudança de status do agendamento` (Marcos Teixeira)
- `9c5c3ab` (`2022-10-06`) — `feat: listener registra mudanças de status no log` (Marcos Teixeira)
- `3f24942` (`2023-11-14`) — `feat: avisa a lista de espera quando um agendamento é cancelado` (Juliana Prado)

### Arquivos do repositório

- `app/Events/AgendamentoStatusAlterado.php`
- `app/Listeners/RegistrarMudancaDeStatus.php`
- `app/Listeners/AvisarListaEspera.php`
- `app/Providers/EventServiceProvider.php`
- `app/Models/Agendamento.php`

### Rastros

- **Needs Input:** Nenhum rastro em `contexto/` ou `docs/` registra discussões sobre esta decisão.
