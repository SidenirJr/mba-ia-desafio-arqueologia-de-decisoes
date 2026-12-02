# ADR-009: Armazenamento de anexos clínicos no Amazon S3 com URLs pré-assinadas

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Depends on:** [ADR-008](ADR-008-migracao-vps-para-aws-stateless.md)

## Contexto

Desde 2019, os exames e documentos enviados pela recepção eram salvos no disco local do servidor (disco `anexos` em `config/filesystems.php`, dentro de `storage/app`) e entregues diretamente pelo Laravel na rota `GET /anexos/{id}` após verificação de autenticação (`docs/ARQUITETURA.md`).

No final do dia `2021-08-09`, Thiago Fonseca ativou a segunda instância da aplicação atrás do balanceador de carga na AWS ([ADR-008](ADR-008-migracao-vps-para-aws-stateless.md)). Na manhã de `2021-08-10`, a Clínica Movimento relatou que exames recém-enviados retornavam erro 404 de forma intermitente ("uma vez sim, uma vez não"), cenário reproduzido por Marcos Teixeira: o upload era gravado no disco local de uma instância e o download caía na outra, que não possuía o arquivo (`contexto/slack/arquitetura.md`). A segunda instância foi temporariamente retirada do balanceador até que o armazenamento de anexos fosse externalizado.

## Opções consideradas

- **Amazon S3 em bucket privado criptografado com download por URL temporária pré-assinada** *(escolhida)*: Proposta imediatamente por Rafael Lima em `2021-08-10` aproveitando a infraestrutura já hospedada na AWS, mantendo os documentos privados com acesso temporário e sem trafegar o arquivo pelo servidor web no download (`contexto/slack/arquitetura.md`).
- **Needs Input:** Embora o incidente que desencadeou a mudança (`2021-08-09`/`2021-08-10`) esteja documentado no Slack, as fontes **não** registram quais alternativas foram avaliadas e descartadas — por exemplo, montar um sistema de arquivos compartilhado entre as instâncias (como Amazon EFS ou NFS), manter o download intermediado pela aplicação Laravel fazendo streaming a partir do S3 em vez de redirecionar para URL pré-assinada, ou utilizar outro serviço de object storage.

## Decisão

Migrar o armazenamento de anexos clínicos do disco local para o Amazon S3 com a dependência `league/flysystem-aws-s3-v3` (`72295a3`) e centralizar leitura/escrita em `app/Anexos/ArmazenamentoAnexos.php` (`1eec607`):

- **Segurança da infraestrutura**: bucket S3 privado com bloqueio de acesso público, criptografia habilitada e role IAM para a aplicação restrita exclusivamente às operações `put` e `get` (`contexto/slack/arquitetura.md`, `2021-08-10` e `2021-08-12`).
- **Organização dos objetos**: arquivos gravados com chave `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}` (inicialmente obtendo o ID do tenant via `GerenciadorSchemas` em `1eec607` e, após a unificação do banco em `827b1b7`, via `$agendamento->tenant_id`).
- **Entrega via URL pré-assinada**: `app/Http/Controllers/AnexoController.php` valida o acesso ao anexo e redireciona (`redirect()->away(...)`) para uma URL temporária assinada (`temporaryUrl`) gerada por `app/Anexos/ArmazenamentoAnexos.php` com validade de 10 minutos (`VALIDADE_MINUTOS = 10`).
- **Ambiente de desenvolvimento**: serviço compatível com S3 adicionado ao `docker-compose.yml` (inicialmente MinIO em `72295a3`, posteriormente substituído por `adobe/s3mock` em `23ac85a`) e suporte à variável `AWS_PUBLIC_ENDPOINT` (`endpoint_publico` em `config/filesystems.php`) para assinar URLs acessíveis pelo navegador fora da rede interna do Docker.
- **Migração dos arquivos legados e limpeza**: criado o comando `anexos:migrar-para-s3` (`app/Console/Commands/MigrarAnexosParaS3.php`, `220dd2e`), que copiou cerca de 41 mil arquivos existentes para o S3 e atualizou seus caminhos no banco (`2021-08-18`), permitindo reativar a segunda instância no balanceador e apagar os arquivos locais em `2021-08-19` (`contexto/slack/arquitetura.md`). Posteriormente, em `2022-08-09` (`d7a7363`), o comando de migração e o disco `anexos` em `config/filesystems.php` foram removidos do repositório.

## Consequências

### Positivas

- Remoção do estado em disco local para arquivos enviados, permitindo operar múltiplas instâncias da aplicação atrás do balanceador sem erros 404 (validado em produção em `2021-08-18` alternando instâncias entre upload e download).
- Proteção dos documentos clínicos em bucket privado criptografado com permissão mínima (`put`/`get`) e links com expiração de 10 minutos.
- Descarga de tráfego binário dos processos PHP-FPM/Laravel no download, já que o navegador busca o arquivo diretamente no S3 após o redirecionamento.

### Negativas

- Inclusão de uma dependência adicional de infraestrutura tanto em produção (Amazon S3) quanto em desenvolvimento local (serviço S3 no `docker-compose.yml` e configuração separada de `AWS_PUBLIC_ENDPOINT`).
- Durante a janela de 10 minutos de validade, qualquer pessoa com posse da URL pré-assinada consegue baixar o documento diretamente do S3 sem nova validação de sessão no Laravel.
- **Needs Input:** As fontes não informam se existe rotina de remoção de objetos no S3 quando um agendamento ou anexo é excluído, nem registram custos de armazenamento/transferência ou políticas de retenção/lifecycle do bucket.

## Evidências

### Commits

- `72295a3` (2021-08-10): `feat: disco s3 e serviço s3 local no compose`
- `1eec607` (2021-08-11): `feat: anexos no s3 com url temporária`
- `220dd2e` (2021-08-12): `chore: comando para migrar anexos locais para o s3`
- `827b1b7` (2022-06-28): `refactor: remove schema por clínica`
- `d7a7363` (2022-08-09): `chore: remove comandos de migração já executados`
- `23ac85a` (2025-07-08): `chore(infra): bucket criado na subida do s3 local`

### Arquivos do repositório

- `app/Anexos/ArmazenamentoAnexos.php`
- `app/Http/Controllers/AnexoController.php`
- `config/filesystems.php`
- `composer.json`
- `docker-compose.yml`
- `.env.example`
- `app/Console/Commands/MigrarAnexosParaS3.php` (criado em `220dd2e`, removido em `d7a7363`)

### Rastros

- `contexto/slack/arquitetura.md` (mensagens de `2021-08-10`, `2021-08-12`, `2021-08-18` e `2021-08-19`)
- `docs/ARQUITETURA.md` (seção "Anexos", descrevendo o armazenamento local anterior)
