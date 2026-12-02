# ADR-015: WhatsApp Cloud API como canal principal de lembretes com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Amends:** [ADR-005](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md)

## Contexto

Em 2020, a Horalis introduziu a abstração `CanalLembrete` e adotou SMS via Twilio como canal único de lembretes ([ADR-005](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md)), deixando o design preparado para suportar WhatsApp no futuro. Com o tempo, observou-se que o SMS permanecia caro por mensagem, tinha taxa de leitura significativamente menor que o WhatsApp e mantinha o índice de faltas em 18% nas clínicas avaliadas (`contexto/slack/geral.md`, `2023-09-12`).

Entre julho e agosto de 2023, a equipe conduziu um piloto com WhatsApp em 40 clínicas, no qual as faltas caíram de 18% para 11%. Com base nesse resultado, em `2023-09-12`, o WhatsApp foi promovido a canal principal de lembretes em todas as clínicas, com SMS mantido como fallback automático.

**Needs Input:** A discussão contemporânea que aprovou o piloto de julho–agosto de 2023 e o critério de seleção das 40 clínicas participantes não constam nos canais exportados; os motivos da escolha aparecem registrados apenas retrospectivamente no anúncio de `2023-09-12` em `contexto/slack/geral.md`.

## Opções consideradas

1. **Continuar apenas com SMS via Twilio (descartada):** Mantinha custo elevado por mensagem, baixa leitura em comparação ao WhatsApp e a taxa de faltas de 18% observada no grupo de referência do piloto.
2. **Integrar WhatsApp por meio de um BSP intermediário (descartada):** Juliana Prado informou que a equipe avaliou dois BSPs e os descartou por cobrarem taxa adicional por mensagem acima do custo da Meta e por adicionarem mais um intermediário armazenando dados de pacientes.
3. **Integrar diretamente à WhatsApp Cloud API da Meta com fallback automático para SMS/Twilio (escolhida):** Envio HTTP direto usando template aprovado no gerenciador da Meta (`lembrete_consulta`), condicionado ao opt-in do paciente, caindo automaticamente para SMS em caso de ausência de aceite ou falha no envio.

## Decisão

Emendar [ADR-005](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md) — que previa um único canal ativo configurado globalmente — para adotar uma cadeia ordenada de canais com **WhatsApp (Cloud API da Meta) como canal principal e SMS (Twilio) como fallback automático**:

- **Integração direta com a Cloud API da Meta (`174d1ba`):** Implementar `App\Lembretes\Canais\WhatsAppCloud` sobre a interface `CanalLembrete`, realizando chamadas HTTP diretamente para `https://graph.facebook.com/{versao_api}/{phone_number_id}/messages` com o template aprovado `lembrete_consulta` (`config/lembretes.php`).
- **Opt-in do paciente (`e1dc55f`):** Adicionar a coluna booleana `pacientes.aceita_whatsapp` (padrão `false`) via `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php` e expor o campo no cadastro de pacientes do painel. `WhatsAppCloud::aceita()` exige `aceita_whatsapp` ativo e telefone preenchido.
- **Cadeia de fallback (`16d93d2`, `0e38e8f`):** Evoluir `CanalLembrete` com `nome()` e `aceita(Paciente)`, introduzir `App\Lembretes\CanalComFallback` e `App\Lembretes\FabricaDeCanais` configurados com `'canais' => ['whatsapp', 'sms']` em `config/lembretes.php`, permitindo tentar WhatsApp e recorrer automaticamente ao SMS sem alterar substancialmente o job `EnviarLembreteAgendamento`.
- **Descontinuação do canal legado de e-mail (`5b4aca3`, `9ca4b39`):** Após a consolidação de WhatsApp e SMS, o canal `EmailCanal` foi removido em `2023-12-05` e o serviço MailHog foi removido do `docker-compose.yml` em `2024-06-11`.

## Consequências

### Positivas

- Redução expressiva das faltas comprovada no piloto de 40 clínicas (de 18% para 11%).
- Elimina a margem cobrada por BSPs intermediários e evita expor dados de pacientes a mais um fornecedor terceiro.
- Garante continuidade da entrega para pacientes sem opt-in de WhatsApp ou diante de falhas temporárias da Cloud API, por meio do fallback transparente para SMS.
- Validou o investimento na interface `CanalLembrete` criada em 2020 ([ADR-005](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md)), com impacto mínimo no job de envio.

### Negativas

- Passa a depender da aprovação e gestão de templates no gerenciador da Meta (`lembrete_consulta`) e da manutenção de credenciais/versão da Graph API (`WHATSAPP_API_VERSION`, `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`).
- Exige controle de opt-in por paciente (`aceita_whatsapp`); pacientes sem aceite continuam gerando custo de SMS.
- O envio em produção passa a manter integração ativa com dois provedores externos simultâneos (Meta Cloud API e Twilio).

## Evidências

### Commits

- `174d1ba` (`2023-09-05`) — `feat: canal de whatsapp pela cloud api` (Marcos Teixeira)
- `e1dc55f` (`2023-09-06`) — `feat: opt-in de whatsapp no cadastro do paciente` (Beatriz Nogueira)
- `16d93d2` (`2023-09-12`) — `feat: whatsapp como canal principal com fallback para sms` (Marcos Teixeira)
- `0e38e8f` (`2023-09-19`) — `test: fallback dos canais de lembrete` (Marcos Teixeira)
- `5b4aca3` (`2023-12-05`) — `chore: remove canal de e-mail dos lembretes` (Juliana Prado)
- `9ca4b39` (`2024-06-11`) — `chore: remove mailhog do compose` (Rafael Lima)

### Arquivos do repositório

- `app/Lembretes/Canais/WhatsAppCloud.php`
- `app/Lembretes/CanalComFallback.php`
- `app/Lembretes/FabricaDeCanais.php`
- `app/Lembretes/CanalLembrete.php`
- `config/lembretes.php`
- `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`

### Rastros

- `contexto/slack/geral.md` (anúncio de `2023-09-12` com números do piloto, regra de opt-in/fallback e justificativa contra SMS exclusivo e BSPs)
