# ADR-001: Adoção de monólito Laravel com renderização server-side em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relates to:** [ADR-006](ADR-006-api-rest-versionada-no-monolito.md), [ADR-013](ADR-013-eventos-de-dominio-para-mudanca-de-status.md)

## Contexto

No início do projeto Horalis, em abril de 2019, a equipe precisava construir um MVP em um prazo inegociável de três meses (abril até o começo de julho de 2019) para entrar em produção em três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), momento em que a primeira mensalidade começaria a ser cobrada (`contexto/atas/2019-04-02-kickoff-tecnico.md`).

O escopo do MVP compreendia agenda por profissional com bloqueio de horários, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembrete por e-mail e relatório simples de atendimentos do mês — telas compostas essencialmente por formulários e listagens, sem necessidade de interface altamente dinâmica. Ficaram fora do MVP app para o paciente, pagamento online, prontuário completo e integração com convênios. O time técnico era composto por apenas duas pessoas (Rafael Lima e Juliana Prado), ambas com experiência prévia em PHP e Laravel.

## Opções consideradas

1. **Monólito em PHP com Laravel e views renderizadas no servidor em Blade (sem front-end separado)**
   - **Prós:** Stack já dominada por Rafael Lima e Juliana Prado; base única de código sem necessidade de manter dois projetos (API + front-end) nem pipeline de build de JavaScript; adequada a formulários e listagens dentro do prazo de três meses.
   - **Contras:** Menor dinamismo de interface em comparação a uma SPA; eventual necessidade de revisão futura caso surgisse aplicativo móvel ou interface mais rica.

2. **Back-end em Node com SPA em React**
   - **Prós:** Arquitetura separada para suportar interfaces ricas ou múltiplos clientes no futuro.
   - **Contras:** Nenhum integrante do time tinha experiência real com essa combinação; o prazo de três meses do MVP não comportava a curva de aprendizado nem a manutenção simultânea de dois projetos. **Descartada.**

## Decisão

Adotar um monólito em **PHP com Laravel** (iniciado em Laravel 5.8 no commit `c5c258b`), com todas as telas do painel renderizadas no servidor em **Blade** e estilizadas por CSS estático (`public/css/painel.css`), sem front-end separado nem build de JavaScript. Logo após a criação do skeleton inicial, os artefatos de front-end padrão do Laravel (Webpack Mix, Vue, Sass e `package.json`) foram removidos no commit `92b00f0`, e o layout base do painel em Blade foi introduzido no commit `5a498bb`.

Observação factual sobre a evolução registrada nas fontes: embora `docs/ARQUITETURA.md` (julho de 2019) tenha listado nos próximos passos a intenção de extrair a agenda para um microsserviço em 2020, essa separação nunca foi executada. O sistema permaneceu como monólito Laravel (atualizado até Laravel 10 e PHP 8.2 em julho de 2023, conforme `contexto/slack/arquitetura.md`), passando a hospedar também a API REST do app do paciente no mesmo repositório e aplicação ([ADR-006](ADR-006-api-rest-versionada-no-monolito.md)).

## Consequências

### Positivas

- Viabilizou a entrega do MVP no prazo combinado: o sistema entrou em produção para as três clínicas parceiras em 2019-07-01 (`contexto/slack/arquitetura.md`).
- Eliminou a sobrecarga de manter dois projetos distintos (back-end e front-end SPA) e dispensou toolchain de build de JavaScript no fluxo de desenvolvimento e deploy.
- Permitiu evolução contínua da mesma base de código por uma equipe enxuta, posteriormente absorvendo a API `/api/v1` no próprio monólito sem exigir nova aplicação.

### Negativas

- Quando surgiu a demanda pelo app mobile do paciente em 2021, foi necessário criar uma camada de API REST dedicada no monólito ([ADR-006](ADR-006-api-rest-versionada-no-monolito.md)), pois o painel inteiro era renderizado em Blade.
- Por concentrar painel, API e processamento em uma única aplicação e ciclo de deploy, falhas estruturais durante deploys (como o incidente de migrations de 2022-04-12 em `docs/postmortems/2022-04-12-deploy-travado.md`) impactaram simultaneamente painel, app do paciente e workers.

## Evidências

### Commits

- `c5c258b` (`2019-04-01`) — criação do projeto inicial em Laravel 5.8.
- `92b00f0` (`2019-04-01`) — remoção do front-end do skeleton (Webpack, Vue, Sass, `package.json`) para adotar Blade puro.
- `5a498bb` (`2019-04-04`) — criação do layout base do painel em Blade e CSS estático.

### Arquivos do repositório

- `composer.json`
- `resources/views/layouts/painel.blade.php`
- `public/css/painel.css`
- `resources/views/inicio.blade.php`
- `routes/web.php`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção "2. Stack e forma de construir o sistema" (decisão do monólito PHP/Laravel + Blade e descarte de Node + React).
- `docs/ARQUITETURA.md` — seção "Visão geral" (descrição do monólito Laravel 5.8 com Blade e CSS simples) e seção "Próximos passos" (plano não executado de microsserviço de agenda em 2020).
- `contexto/slack/arquitetura.md` — registro da entrada em produção do MVP em 2019-07-01, confirmação de que tudo era Blade em 2021-02-17 e atualização para Laravel 10 + PHP 8.2 em 2023-07-05.
- `docs/postmortems/2022-04-12-deploy-travado.md` — evidência do impacto conjunto em painel Blade, API e worker no mesmo deploy.
