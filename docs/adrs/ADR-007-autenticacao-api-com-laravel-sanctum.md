# ADR-007: Autenticação da API do paciente com Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-18
- **Decisores:** Rafael Lima, Juliana Prado, Beatriz Nogueira
- **Depends on:** [ADR-006](ADR-006-api-rest-versionada-no-monolito.md)
- **Relates to:** [ADR-012](ADR-012-multitenancy-schema-unico-com-tenant-id.md)

## Contexto

Com a decisão de criar a API REST `/api/v1` para o aplicativo do paciente ([ADR-006](ADR-006-api-rest-versionada-no-monolito.md)), tornou-se necessário autenticar pacientes — até então apenas a equipe das clínicas fazia login no painel web via sessão tradicional do Laravel (`docs/ARQUITETURA.md`).

Em `2021-02-17` e `2021-02-18`, o time discutiu no canal `#arquitetura` como autenticar requisições mobile garantindo dois requisitos práticos: capacidade de revogar acesso imediatamente (por exemplo, em caso de celular perdido ou paciente bloqueado pela clínica) e compatibilidade com o isolamento multi-tenant então vigente, baseado em um schema PostgreSQL por clínica (`contexto/slack/arquitetura.md`).

## Opções consideradas

- **Laravel Sanctum com tokens opacos em banco (`personal_access_tokens`)** *(escolhida)*: Pacote oficial do Laravel que persiste um token pessoal por dispositivo na tabela `personal_access_tokens`. Permite revogação imediata simplesmente removendo o registro no banco e evita introduzir dependência de terceiros (`contexto/slack/arquitetura.md`, `2021-02-17`).
- **JWT stateless com `tymon/jwt-auth`** *(descartada)*: Sugerida inicialmente por Beatriz Nogueira com base em experiência anterior. Rejeitada após Juliana Prado apontar a dificuldade de revogar tokens stateless quando um paciente perde o celular ou é bloqueado; Beatriz mencionou que seria preciso adotar blacklist em cache ou tokens curtos com refresh token, o que Rafael Lima avaliou como "reinventar sessão em cima de JWT", somado ao custo de manter uma biblioteca de terceiros.

## Decisão

Adotar `laravel/sanctum` (`4381c6b`) com emissão de tokens opacos do tipo `Bearer` persistidos na tabela `personal_access_tokens` (um token por dispositivo), vinculados ao model `app/Models/Paciente.php` (que passou a estender `Authenticatable`, usar a trait `HasApiTokens` e armazenar hash de senha adicionada em `e75f608`).

- **Emissão de token**: o endpoint `POST /api/v1/auth/token` (`app/Http/Controllers/Api/V1/AuthController.php`) recebe `email`, `senha`, `clinica` (slug) e opcionalmente `dispositivo`, valida as credenciais no contexto da clínica informada e retorna o `plainTextToken` gerado por `$paciente->createToken(...)`.
- **Evolução na resolução de tenant após a unificação do banco** ([ADR-012](ADR-012-multitenancy-schema-unico-com-tenant-id.md)):
  - *Modelo inicial (2021-02-18 a junho de 2022)*: Como `personal_access_tokens` ficava no schema de cada clínica (`database/migrations/tenant/2019_12_14_000001_create_personal_access_tokens_table.php`), o app precisava enviar o slug no login e o header HTTP `X-Clinica` em todas as chamadas autenticadas para que `app/Http/Middleware/DefinirSchemaTenant.php` ajustasse o `search_path` antes da autenticação do Sanctum (`contexto/slack/arquitetura.md`, `2021-02-18`; `e75f608`).
  - *Modelo após unificação para schema único (2022)*: Com a consolidação das tabelas em `public` (`08fab1a`, movendo a migration para `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`), inicialmente foi introduzido o middleware temporário `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (`827b1b7`). Em `2022-07-12` (`9356b12`), esse middleware foi removido e o grupo autenticado em `routes/api.php` passou a usar `['auth:sanctum', 'tenant']`, derivando o tenant diretamente do `tenant_id` do paciente dono do token via `app/Http/Middleware/IdentificarTenant.php`.

## Consequências

### Positivas

- Revogação imediata e granular por dispositivo mediante remoção do registro correspondente em `personal_access_tokens`.
- Uso de pacote oficial mantido pelo ecossistema Laravel, reduzindo risco de compatibilidade em upgrades futuros do framework.
- Após `9356b12`, as rotas autenticadas deixaram de depender do cabeçalho `X-Clinica` enviado pelo cliente, vinculando o contexto de tenant exclusivamente ao dono do token e reforçando o isolamento entre clínicas (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).

### Negativas

- Toda requisição autenticada na API exige consulta ao PostgreSQL (`personal_access_tokens`) para validação do token opaco, ao contrário de um JWT puramente stateless.
- Na unificação dos schemas em junho de 2022, os tokens existentes nos schemas individuais não foram copiados para o schema único (conforme aviso no comando removido em `d7a7363`), exigindo novo login dos pacientes no aplicativo.
- **Needs Input:** O arquivo `config/sanctum.php` mantém `'expiration' => null` (tokens sem expiração automática) e `routes/api.php` não expõe endpoint de revogação/logout de token para o app; as fontes não explicam se a ausência de expiração e de endpoint de revogação foi intencional ou apenas não priorizada.

## Evidências

### Commits

- `4381c6b` (2021-03-02): `feat(api): instala sanctum`
- `e75f608` (2021-03-04): `feat(api): login do paciente por token`
- `08fab1a` (2022-06-09): `feat: tabelas da clínica no schema public com tenant_id`
- `827b1b7` (2022-06-28): `refactor: remove schema por clínica`
- `9356b12` (2022-07-12): `fix(api): tenant identificado pelo dono do token`
- `d7a7363` (2022-08-09): `chore: remove comandos de migração já executados`

### Arquivos do repositório

- `composer.json`
- `config/sanctum.php`
- `routes/api.php`
- `app/Http/Controllers/Api/V1/AuthController.php`
- `app/Models/Paciente.php`
- `app/Http/Middleware/IdentificarTenant.php`
- `app/Http/Middleware/DefinirSchemaTenant.php` (removido em `827b1b7`)
- `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (criado em `827b1b7`, removido em `9356b12`)
- `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
- `database/migrations/tenant/2019_12_14_000001_create_personal_access_tokens_table.php`
- `database/migrations/tenant/2021_03_04_111500_add_senha_to_pacientes_table.php`
- `tests/Feature/Api/AuthTokenTest.php`
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`

### Rastros

- `contexto/slack/arquitetura.md` (mensagens de `2021-02-17` e `2021-02-18`)
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (definição de identificar a clínica pelo token na API `/api/v1`)
