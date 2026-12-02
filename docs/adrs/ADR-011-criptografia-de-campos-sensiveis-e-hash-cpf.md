# ADR-011: Criptografia em nível de campo para CPF e notas clínicas com blind index `cpf_hash`

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (com parecer de Paula Mendes, DPO externa; implementação com Juliana Prado e Marcos Teixeira)

## Contexto

Após o incidente de deploy de `2022-04-12`, a equipe passou a avaliar a substituição do modelo de um schema PostgreSQL por clínica por uma base única compartilhada com identificador de clínica por registro. Antes de deliberar sobre a mudança de multi-tenancy, Rafael Lima e Helena Duarte consultaram a Encarregada de Dados externa (DPO), Paula Mendes, sobre os impactos à luz da LGPD.

Em parecer por escrito enviado em `2022-05-03` (`contexto/emails/2022-05-03-dpo-criptografia.md`), a DPO esclareceu que unificar os dados não é proibido pela LGPD, mas remove a proteção que antes existia "de graça" pela separação em schemas. Como `agendamentos.notas_clinicas` contém dado de saúde (dado pessoal sensível) e `pacientes.cpf` identifica diretamente o titular, a DPO estabeleceu quatro exigências:

1. criptografar `pacientes.cpf` e `agendamentos.notas_clinicas` na camada de aplicação, campo a campo;
2. não depender apenas da criptografia de disco em repouso já ativada no RDS;
3. manter a busca por CPF utilizada pela recepção por meio de uma "impressão digital" determinística calculada com chave secreta separada do banco;
4. colocar a criptografia em produção e converter todos os registros existentes **antes** de qualquer unificação de schemas.

Em `2022-05-04`, Rafael Lima aceitou formalmente as recomendações por e-mail e encaminhou a diretriz ao time de engenharia para execução prévia à reunião de multi-tenancy de `2022-05-20`.

## Opções consideradas

1. **Depender apenas da criptografia em repouso do disco no RDS (descartada):** Já ativa na AWS, mas rejeitada pela DPO por proteger apenas contra acesso físico ao disco ou a backups, sem mitigar consultas diretas ao banco nem falhas de filtro que retornem registros de outra clínica em texto claro.
2. **Unificar os schemas antes ou simultaneamente à criptografia (descartada):** Expressamente desaconselhada pela DPO, que recomendou concluir a criptografia e a conversão dos dados existentes antes de alterar a estrutura de multi-tenancy.
3. **Criptografia em nível de campo na aplicação + blind index `cpf_hash` antes da unificação (escolhida):** Criptografar `cpf` e `notas_clinicas` via Eloquent (`encrypted`), indexar a busca exata por CPF com HMAC-SHA256 usando chave dedicada fora do banco (`CPF_HASH_KEY`) e converter previamente os dados legados.

## Decisão

Adotar criptografia em nível de campo na camada de aplicação para dados sensíveis e identificadores críticos, com busca por CPF baseada em blind index determinístico, como pré-requisito concluído antes da unificação de schemas:

- **Criptografia de campos (`1be1d22`):** Alterar a coluna `pacientes.cpf` para `text` (`database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`) e aplicar o cast `encrypted` do Eloquent em `Paciente::$casts['cpf']` e `Agendamento::$casts['notas_clinicas']`.
- **Busca por CPF com blind index (`98ff77d`):** Adicionar a coluna indexada `pacientes.cpf_hash` (`varchar(64)`) (`database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`) e implementar `App\Criptografia\HashCpf::gerar()`, que normaliza os dígitos do CPF e calcula `hash_hmac('sha256', $digitos, config('app.cpf_hash_key'))` usando `CPF_HASH_KEY` armazenada separadamente do banco. O hook `saving` de `Paciente` atualiza `cpf_hash` automaticamente quando `cpf` é alterado.
- **Conversão prévia dos dados existentes (`1896d92`) e validação automatizada (`0b019de`):** Criar o comando idempotente `pacientes:criptografar` (`App\Console\Commands\CriptografarDadosPacientes`) para criptografar registros legados e preencher `cpf_hash` em todos os schemas antes da unificação, acompanhado de testes unitários e de feature.

**Needs Input:**

- Não há registro nas fontes confirmando se a atualização do Relatório de Impacto à Proteção de Dados (RIPD) de 2021 pela DPO Paula Mendes foi efetivamente concluída após a definição da janela de migração.
- Não há registro nas fontes sobre a política operacional de rotação e custódia das chaves `APP_KEY` e `CPF_HASH_KEY` em produção.

## Consequências

### Positivas

- Quem acessa diretamente o banco de dados ou executa consultas indevidas não visualiza `pacientes.cpf` nem `agendamentos.notas_clinicas` em texto claro sem possuir a chave da aplicação.
- A recepção preserva a busca exata por CPF e a validação de unicidade sem expor o número em texto plano e sem depender de leitura sequencial descriptografada de todos os registros.
- Atende ao parecer LGPD da DPO e habilita com segurança a posterior unificação do banco de dados.

### Negativas

- `pacientes.cpf` e `agendamentos.notas_clinicas` deixam de suportar buscas parciais, ordenação ou filtros diretos via SQL sobre o valor original.
- A aplicação passa a depender de duas chaves críticas fora do banco (`APP_KEY` para criptografia dos campos e `CPF_HASH_KEY` para o blind index); a perda ou alteração sem processo de re-criptografia/re-hash inviabiliza a leitura ou a busca por CPF.
- O armazenamento de `cpf` criptografado exige coluna do tipo `text`, aumentando o espaço ocupado em relação ao `varchar(14)` anterior.

## Evidências

### Commits

- `1be1d22` (`2022-05-10`) — `feat: criptografia de cpf e notas clínicas` (Rafael Lima)
- `98ff77d` (`2022-05-12`) — `feat: busca de paciente por cpf com hash` (Juliana Prado)
- `1896d92` (`2022-05-17`) — `chore: comando para criptografar dados existentes` (Rafael Lima)
- `0b019de` (`2022-05-24`) — `test: criptografia de campos e busca por cpf` (Marcos Teixeira)

### Arquivos do repositório

- `app/Criptografia/HashCpf.php`
- `app/Models/Paciente.php`
- `app/Models/Agendamento.php`
- `app/Console/Commands/CriptografarDadosPacientes.php`
- `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
- `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`

### Rastros

- `contexto/emails/2022-05-03-dpo-criptografia.md` (parecer da DPO em `2022-05-03` e aceite de Rafael Lima em `2022-05-04`)
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (confirmação da criptografia como pré-requisito já em produção desde `2022-05-17`)
