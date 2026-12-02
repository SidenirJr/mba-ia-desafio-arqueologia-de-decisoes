# ADR-004: Fila assíncrona em Redis com worker dedicado para envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Marcos Teixeira (desenvolvedor)

## Contexto

Desde o MVP (junho de 2019), os lembretes de consulta eram disparados de forma síncrona pelo comando `php artisan lembretes:enviar`, agendado no cron a cada 10 minutos (`docs/ARQUITETURA.md` e `contexto/slack/arquitetura.md`). O comando percorria todas as clínicas e abria uma conexão SMTP por e-mail enviado.

Com o aumento do número de clínicas e a lentidão do SMTP da VPS no período da tarde, em 2020-02-10 às 18h o comando levou 14 minutos para finalizar — ultrapassando o intervalo de 10 minutos do agendamento. A execução seguinte começou antes do término da anterior, selecionou os mesmos agendamentos ainda sem `lembrete_enviado_em` e enviou lembretes duplicados e até triplicados aos pacientes, gerando reclamações da Clínica Movimento em 2020-02-11 (`contexto/slack/arquitetura.md`).

## Opções consideradas

1. **Apenas adicionar `withoutOverlapping()` ao comando síncrono `lembretes:enviar`**
   - **Prós:** Mudança mínima no agendamento.
   - **Contras:** Evitaria sobreposição, mas faria a execução seguinte ser pulada, atrasando os lembretes sem resolver o tempo elevado de processamento síncrono. **Descartada como solução isolada** (adotada apenas em conjunto com a fila).

2. **Fila do Laravel com driver `database` (tabela `jobs` no PostgreSQL)**
   - **Prós:** Não exigiria subir um novo serviço de infraestrutura.
   - **Contras:** O polling contínuo e os locks do worker sobre a tabela `jobs` aumentariam a carga no PostgreSQL, que já ficava apertado na VPS no período da tarde; além disso, trazia a ambiguidade de em qual schema a tabela `jobs` deveria ficar no modelo multi-schema então adotado. **Descartada.**

3. **Fila gerenciada com AWS SQS**
   - **Prós:** Serviço gerenciado dedicado para filas.
   - **Contras:** A Horalis ainda não utilizava AWS naquele momento e não abriria conta apenas para operar fila. **Descartada.**

4. **Fila do Laravel com Redis e worker dedicado**
   - **Prós:** Leve para rodar em container na própria VPS, nativamente suportado pelo Laravel e desacopla o agendamento do envio lento por rede.
   - **Contras:** Introduz novos processos para operar e monitorar (Redis e container de worker). **Escolhida.**

## Decisão

Substituir o envio síncrono de lembretes no cron por processamento assíncrono em **fila Redis** (`QUEUE_CONNECTION=redis`, cliente `predis`), utilizando uma fila dedicada chamada `notificacoes` (separada da `default`) e um worker dedicado:

- provisionar serviço `redis` e container `worker` rodando `php artisan queue:work redis --queue=notificacoes,default`, gerenciado por Supervisor na VPS (`scripts/supervisor/horalis-worker.conf`) e reiniciado no deploy (`e4cf1d5`);
- criar o job `EnviarLembreteAgendamento` direcionado à fila `notificacoes` (`2fb26b9`) e a tabela `failed_jobs` para registro e reprocessamento de falhas (`6252025`);
- substituir o comando `lembretes:enviar` por `lembretes:enfileirar` agendado a cada 10 minutos com `withoutOverlapping()` (`d79772d`), responsável apenas por selecionar os agendamentos e despachar um job por lembrete;
- adicionar uma trava em cache (`Cache::add` com expiração de 1 hora por agendamento) em `EnfileirarLembretes` para evitar re-enfileiramento duplicado caso o worker atrase (`8142e75`).

Como evolução operacional desta mesma arquitetura, em `2024-03-12` (`83763e2`), após instabilidade e timeouts do Twilio deixarem jobs presos e reenviados (o job tinha `$timeout = 120` acima do timeout padrão de 60s do worker), os parâmetros foram ajustados para `$timeout = 30`, `$tries = 3` e `$backoff = [30, 120, 300]` em `EnviarLembreteAgendamento`, e `--tries=3 --timeout=60` no worker, respeitando `retry_after` de 90s na conexão Redis (`contexto/slack/arquitetura.md`).

## Consequências

### Positivas

- O comando agendado `lembretes:enfileirar` passou a concluir em cerca de 3 segundos em produção, eliminando as reclamações de lembretes duplicados logo após a entrada no ar em 2020-02-17 (`contexto/slack/arquitetura.md`).
- Isolou o envio de lembretes na fila `notificacoes` e permitiu reprocessar falhas posteriormente via `failed_jobs` e `queue:retry` (utilizado para recuperar parte dos lembretes após o incidente de deploy de 2022-04-12 em `docs/postmortems/2022-04-12-deploy-travado.md`).
- A presença do Redis na arquitetura (posteriormente migrado para AWS ElastiCache) viabilizou seu reaproveitamento para outros fins, como sessões compartilhadas entre múltiplas instâncias.

### Negativas

- Adicionou dois novos componentes operacionais para gerenciar e monitorar (serviço Redis e processo worker dedicado com reinício explícito em `scripts/deploy.sh`).
- Passou a exigir alinhamento cuidadoso entre timeouts do job, do worker e `retry_after` do Redis — o desalinhamento original provocou jobs presos e envios repetidos quando o Twilio ficou instável em março de 2024 (`contexto/slack/arquitetura.md`).
- Em janelas de deploy com migrations longas, manter o worker ativo causou acúmulo de falhas de lembretes até pausa manual, exigindo a criação de procedimento de pausa do worker durante deploys (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Evidências

### Commits

- `e4cf1d5` (`2020-02-12`) — adição de Redis, container `worker`, extensão `pcntl`, configuração do Supervisor e `queue:restart` no deploy.
- `2fb26b9` (`2020-02-13`) — criação do job `EnviarLembreteAgendamento`, configuração de `QUEUE_CONNECTION=redis` e dependência `predis/predis`.
- `d79772d` (`2020-02-17`) — substituição de `lembretes:enviar` por `lembretes:enfileirar` com `withoutOverlapping()`.
- `6252025` (`2020-02-19`) — criação da migration da tabela `failed_jobs`.
- `8142e75` (`2020-02-27`) — trava em cache (`Cache::add`) para evitar lembrete duplicado na fila.
- `83763e2` (`2024-03-12`) — ajuste de `$timeout`, `$tries`, `$backoff` no job e flags do worker após instabilidade do Twilio.

### Arquivos do repositório

- `app/Jobs/EnviarLembreteAgendamento.php`
- `app/Console/Commands/EnfileirarLembretes.php`
- `app/Console/Kernel.php`
- `docker-compose.yml`
- `database/migrations/2019_08_19_000000_create_failed_jobs_table.php`
- `config/queue.php`
- `scripts/supervisor/horalis-worker.conf`
- `scripts/deploy.sh`

### Rastros

- `contexto/slack/arquitetura.md` — discussão completa de 2020-02-11 a 2020-02-18 (incidente de 14 minutos, avaliação de `withoutOverlapping`, `database`, SQS e Redis, e resultados em produção) e ajuste de timeouts em 2024-03-12 e 2024-03-13.
- `docs/ARQUITETURA.md` — seção "Lembretes" (descrição do estado anterior síncrono via `lembretes:enviar` e SMTP).
- `docs/postmortems/2022-04-12-deploy-travado.md` — relato do comportamento da fila `notificacoes`, pausa do worker e reprocessamento via `queue:retry`.
