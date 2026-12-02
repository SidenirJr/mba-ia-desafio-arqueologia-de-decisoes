# ADR-010: Armazenamento de sessões HTTP e cache no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Depends on:** [ADR-004](ADR-004-fila-assincrona-redis-para-lembretes.md), [ADR-008](ADR-008-migracao-vps-para-aws-stateless.md)

## Contexto

Desde o MVP de 2019, as sessões de autenticação da equipe das clínicas no painel Blade eram armazenadas em arquivos locais no servidor (`SESSION_DRIVER=file`, em `storage/framework/sessions`), assim como o cache padrão da aplicação (`CACHE_DRIVER=file`, conforme `docs/ARQUITETURA.md`, `config/session.php` e `config/cache.php` anteriores a `4e96d46`).

Quando Thiago Fonseca subiu a segunda instância da aplicação atrás do balanceador de carga na AWS em `2021-08-09` ([ADR-008](ADR-008-migracao-vps-para-aws-stateless.md)), além do erro 404 nos anexos, usuários passaram a ser desconectados aleatoriamente na manhã de `2021-08-10`: ao alternar de instância no balanceador, o servidor seguinte não encontrava o arquivo de sessão gravado localmente na instância anterior (`contexto/slack/arquitetura.md`).

Em produção, a aplicação já utilizava Redis gerenciado no Amazon ElastiCache para a fila de notificações ([ADR-004](ADR-004-fila-assincrona-redis-para-lembretes.md), [ADR-008](ADR-008-migracao-vps-para-aws-stateless.md)).

## Opções consideradas

- **Armazenar sessões (e consolidar o cache) no Redis já existente no ElastiCache** *(escolhida)*: Proposta por Rafael Lima em `2021-08-10` aproveitando a conexão Redis já configurada em produção, sem precisar provisionar um novo componente de infraestrutura (`contexto/slack/arquitetura.md`).
- **Needs Input:** O motivo da mudança (logouts aleatórios ao subir a segunda instância em `2021-08-10`) está registrado no Slack, mas as fontes **não** documentam se outras alternativas foram avaliadas e descartadas — como habilitar *sticky sessions* (afinidade de sessão) no balanceador de carga, armazenar sessões no PostgreSQL (`SESSION_DRIVER=database`) ou utilizar cookies criptografados (`SESSION_DRIVER=cookie`). Além disso, no commit `4e96d46` (`feat: sessões no redis`), Thiago Fonseca também alterou `CACHE_DRIVER` de `file` para `redis` (em `config/cache.php` e `.env.example`), sem registro específico no Slack sobre alternativas consideradas para o driver de cache.

## Decisão

Migrar o driver padrão de sessões HTTP e o driver padrão de cache da aplicação de `file` para `redis`, reutilizando a conexão Redis já configurada (Amazon ElastiCache em produção e serviço `redis` do `docker-compose.yml` em desenvolvimento):

- `config/session.php`: driver padrão alterado de `file` para `redis` (`4e96d46`).
- `config/cache.php`: store padrão alterado de `file` para `redis` (`4e96d46`).
- `.env.example`: `SESSION_DRIVER=redis` e `CACHE_DRIVER=redis` (`4e96d46`).

A mudança entrou em produção em `2021-08-18` junto com os anexos no S3, permitindo reativar a segunda instância atrás do balanceador de carga (`contexto/slack/arquitetura.md`).

## Consequências

### Positivas

- Eliminação dos logouts aleatórios ao distribuir requisições entre múltiplas instâncias da aplicação, removendo o último estado local em disco dos contêineres web.
- Reutilização da infraestrutura de Redis (ElastiCache) já existente, com alteração mínima de código e configuração (`4e96d46`).
- Cache compartilhado entre todas as instâncias web e o worker de filas (alinhado ao uso de locks de cache para evitar duplicação de lembretes).

### Negativas

- Concentração de três responsabilidades críticas — filas de jobs, sessões HTTP e cache — no mesmo serviço Redis (`docs/postmortems/2022-04-12-deploy-travado.md`), ampliando o impacto caso o ElastiCache fique indisponível, sofra pressão de memória ou tenha dados limpos.
- **Needs Input:** As fontes não informam se o ElastiCache em produção separa bancos lógicos, aplica políticas distintas de expiração/eviction entre filas, sessões e cache, ou se houve ajustes de dimensionamento após a consolidação.

## Evidências

### Commits

- `4e96d46` (2021-08-17): `feat: sessões no redis`

### Arquivos do repositório

- `config/session.php`
- `config/cache.php`
- `.env.example`
- `storage/framework/sessions`

### Rastros

- `contexto/slack/arquitetura.md` (mensagens de `2021-08-10` e `2021-08-18`)
- `docs/ARQUITETURA.md` (seção "Autenticação", descrevendo sessões em arquivo local)
- `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura": Redis gerenciado no ElastiCache para fila e sessões)
