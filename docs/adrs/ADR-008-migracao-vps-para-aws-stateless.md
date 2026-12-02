# ADR-008: Migração da infraestrutura de VPS única para AWS com serviços gerenciados e contêineres stateless

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (Rafael Lima comunicou a conclusão da migração em `2021-06-07` no `#arquitetura` e realizou o commit preparatório `69b2887`; Thiago Fonseca ingressou em `2021-06-07` para cuidar de infraestrutura e executou os ajustes subsequentes, mas as fontes não registram quem decidiu pela migração para a AWS)

## Contexto

Desde o lançamento do MVP em 2019, a produção do Horalis operava em uma única VPS reunindo nginx, PHP-FPM, PostgreSQL, crontab local (`scripts/crontab`) e deploy manual via SSH (`scripts/deploy.sh`), além de Redis e um processo worker gerenciado via Supervisor (`scripts/supervisor/horalis-worker.conf`) adicionados em 2020 (`docs/ARQUITETURA.md`, `contexto/slack/arquitetura.md`).

Em 2020, surgiram indícios pontuais de pressão sobre a VPS única no canal `#arquitetura`: em `2020-02-12`, Rafael Lima mencionou que o PostgreSQL já ficava apertado na VPS à tarde; em `2020-05-06`, Marcos Teixeira reportou que o disco da VPS havia atingido 85% de ocupação por dumps antigos de backup (`contexto/slack/arquitetura.md`).

Em `2021-06-07`, a migração apareceu no Slack apenas como fato consumado, no anúncio de Rafael Lima: *"a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30"* (`contexto/slack/arquitetura.md`).

**Needs Input:** Conforme alertado em `contexto/LEIA-ME.md`, parte das decisões da empresa ocorreu em conversas fora dos canais exportados. As fontes **não** respondem:
- qual gatilho específico (capacidade, disponibilidade, requisito comercial ou contratação de infra) determinou a migração naquela janela de maio/junho de 2021;
- quem participou da análise e aprovação da mudança;
- qual serviço de compute da AWS (por exemplo, ECS, EC2 ou EKS) e qual ferramenta de pipeline de CI/CD passaram a operar a aplicação e o deploy após a remoção de `scripts/deploy.sh`.

## Opções consideradas

**Needs Input:** As fontes não documentam quais alternativas de infraestrutura foram avaliadas e descartadas antes da escolha da AWS — por exemplo, migrar para uma VPS maior, adotar outro provedor de nuvem (GCP, Azure, DigitalOcean) ou manter banco e Redis autogerenciados em servidores separados. A única referência prévia à AWS no histórico é de `2020-02-12`, quando Rafael Lima descartou abrir conta na AWS apenas para usar SQS (*"se um dia a gente for pra lá a gente revê"*), sem registro da discussão posterior que levou à migração efetiva.

## Decisão

Migrar o ambiente de produção da VPS única para a AWS, separando estado em serviços gerenciados e preparando a aplicação para rodar em contêineres independentes atrás de um balanceador de carga:

- **Serviços gerenciados**: PostgreSQL migrado para Amazon RDS e Redis migrado para Amazon ElastiCache (`contexto/slack/arquitetura.md`, `docs/postmortems/2022-04-12-deploy-travado.md`).
- **Contêineres dedicados por papel**: separação entre aplicação web (`app`), processamento de filas (`worker`) e agendamento de tarefas (`scheduler` executando `php artisan schedule:work`, refletido em `docker-compose.yml` no commit `d93c79b`), substituindo o crontab e o Supervisor locais.
- **Adequação para operar atrás de load balancer**:
  - confiança nos cabeçalhos de proxy reverso em `app/Http/Middleware/TrustProxies.php` (`protected $proxies = '*'`) e direcionamento de logs para `stderr` (`LOG_CHANNEL=stderr` em `.env.example`, commit `69b2887`);
  - exposição da rota `GET /health` retornando `{"status": "ok"}` em `routes/web.php` (`3f8c39d`).
- **Encerramento do deploy manual na VPS**: remoção de `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf` (`cad4e26`), com desligamento da VPS programado para `2021-06-30` e adoção de deploy por pipeline (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Consequências

### Positivas

- Desacoplamento entre banco de dados (RDS), Redis (ElastiCache), aplicação web, worker e scheduler, criando a base para escalar horizontalmente a aplicação atrás de um balanceador de carga (com duas instâncias operando a partir de agosto de 2021, conforme `contexto/slack/arquitetura.md` e `docs/postmortems/2022-04-12-deploy-travado.md`).
- Eliminação do deploy manual via SSH na VPS (`scripts/deploy.sh`), do crontab local e da configuração manual de Supervisor.
- Logs enviados para `stderr` e endpoint `/health` disponíveis para integração com balanceador e orquestração de contêineres.

### Negativas

- A migração inicial preservou dependências de disco local na aplicação (anexos e sessões em arquivo). Enquanto houve apenas uma instância, o problema permaneceu oculto; ao subir a segunda instância em `2021-08-09`/`2021-08-10`, surgiram erros 404 em anexos e logouts aleatórios, exigindo externalizar ambos para S3 e Redis (`contexto/slack/arquitetura.md`).
- Manutenções em serviços gerenciados ainda impõem janelas de indisponibilidade programada (por exemplo, atualização do RDS agendada com cerca de 10 minutos de indisponibilidade em `2024-02-07`, conforme `contexto/slack/arquitetura.md`).
- **Needs Input:** As fontes não informam o impacto de custo mensal da migração da VPS para a AWS nem detalhes operacionais da camada de compute e da pipeline de deploy.

## Evidências

### Commits

- `69b2887` (2021-05-11): `chore: configuração para rodar atrás do load balancer`
- `cad4e26` (2021-06-08): `chore: remove script de deploy da vps`
- `d93c79b` (2021-06-15): `feat(infra): scheduler em contêiner próprio`
- `3f8c39d` (2021-06-22): `feat: rota de health check`

### Arquivos do repositório

- `.env.example`
- `app/Http/Middleware/TrustProxies.php`
- `docker-compose.yml`
- `routes/web.php`
- `tests/Feature/HealthTest.php`
- `scripts/deploy.sh` (removido em `cad4e26`)
- `scripts/crontab` (removido em `cad4e26`)
- `scripts/supervisor/horalis-worker.conf` (removido em `cad4e26`)

### Rastros

- `contexto/slack/arquitetura.md` (mensagens de `2020-02-12`, `2020-05-06`, `2021-06-07`, `2021-08-10` e `2024-02-07`)
- `docs/ARQUITETURA.md` (seção "Infraestrutura", descrevendo a VPS única anterior)
- `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura")
- `contexto/LEIA-ME.md` (nota sobre decisões tomadas fora dos canais exportados)
