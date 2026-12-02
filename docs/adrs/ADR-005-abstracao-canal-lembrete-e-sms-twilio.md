# ADR-005: Abstração de canal de lembrete (`CanalLembrete`) e envio de SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Juliana Prado (desenvolvedora), Marcos Teixeira (desenvolvedor)
- **Depends on:** [ADR-004](ADR-004-fila-assincrona-redis-para-lembretes.md)
- **Amended by:** [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto

Em março de 2020, seis clínicas relataram a Helena Duarte que os pacientes não liam os lembretes enviados por e-mail; a Odonto Vila Mariana mediu alta nas faltas para 22% em fevereiro (`contexto/slack/arquitetura.md`). As clínicas passaram a pedir lembretes por SMS e muitas também pediam WhatsApp.

No código, o job `EnviarLembreteAgendamento` (criado na [ADR-004](ADR-004-fila-assincrona-redis-para-lembretes.md)) chamava diretamente `Mail::to` com o mailable `LembreteConsulta`. Além de resolver a baixa leitura dos lembretes, a equipe queria manter a aplicação preparada para adotar WhatsApp no futuro.

## Opções consideradas

1. **Manter apenas e-mail, ajustando texto e horários (ex.: 24h e 2h antes)**
   - **Prós:** Sem novo custo por mensagem nem integração com provedor externo.
   - **Contras:** Não atacava a causa do problema, pois os pacientes simplesmente não abriam e-mails. **Descartada.**

2. **Integrar WhatsApp oficial diretamente já em 2020**
   - **Prós:** Canal desejado por muitas clínicas.
   - **Contras:** A integração oficial do WhatsApp foi avaliada pelo time como muito burocrática na época, atrasando a resposta ao problema de faltas. **Descartada naquele momento.**

3. **Chamar a API do Twilio diretamente dentro do job `EnviarLembreteAgendamento`**
   - **Prós:** Menos arquivos inicialmente.
   - **Contras:** Acoplaria o job de fila diretamente ao provedor de SMS, dificultando a adição futura de WhatsApp. **Descartada.**

4. **Permitir que cada clínica escolhesse o canal nas configurações do painel**
   - **Prós:** Flexibilidade por clínica desde o início.
   - **Contras:** Complexidade adicional considerada desnecessária naquele momento; optou-se por um canal global configurado por variáveis de ambiente. **Adiada/descartada na entrega inicial.**

5. **Criar a interface `CanalLembrete` e adotar SMS via Twilio como canal padrão (configuração global)**
   - **Prós:** Entrega rápida de SMS com provedor externo de API simples e número brasileiro, mantendo o e-mail como outra implementação da mesma interface e deixando o sistema preparado para futuros canais (como WhatsApp).
   - **Contras:** Passa a existir custo variável por mensagem enviada e dependência de API externa. **Escolhida.**

**Needs Input:** As fontes não registram se outros provedores de SMS além do Twilio foram avaliados nem os motivos específicos para implementar o cliente Twilio por chamada HTTP direta com `GuzzleHttp\Client` em vez de adotar o SDK oficial do Twilio.

## Decisão

Desacoplar o envio de lembretes do provedor concreto criando a interface `CanalLembrete` (`app/Lembretes/CanalLembrete.php`, commit `850b301`) com o contrato `enviar(Paciente $paciente, $mensagem)` e `nome()`, injetada em `EnviarLembreteAgendamento` via container do Laravel (`app/Providers/AppServiceProvider.php`). O envio por e-mail foi convertido em uma implementação (`EmailCanal`), e foi criada a implementação `SmsTwilio` (`app/Lembretes/Canais/SmsTwilio.php`, commit `8aad430`), que consome a API REST do Twilio diretamente via `GuzzleHttp\Client` (sem SDK oficial).

A seleção do canal foi definida globalmente via `config/lembretes.php` e variáveis de ambiente (`.env.example`), com `LEMBRETES_CANAL=sms` como padrão (`ecca671`). Complementarmente, foram adicionados o decorador `LogCanal` (`8e6ba6a`) para evitar envios reais em desenvolvimento e o normalizador `Telefone::e164` (`13eb367`) para formatar números brasileiros (incluindo casos sem DDD) antes do envio ao Twilio.

Em setembro de 2023, esta decisão foi emendada pela [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md), que introduziu o WhatsApp Cloud API como canal principal sobre a mesma interface `CanalLembrete`, mantendo o SMS via Twilio como fallback.

## Consequências

### Positivas

- Permitiu colocar o envio por SMS em produção rapidamente (nas três clínicas parceiras em 2020-03-16, segundo `contexto/slack/arquitetura.md`), usando provedor com API simples e número brasileiro.
- A abstração `CanalLembrete` viabilizou a adição posterior do `LogCanal` para desenvolvimento (`8e6ba6a`) e, em 2023, a entrada do WhatsApp com cadeia de fallback para SMS praticamente sem alterar `EnviarLembreteAgendamento` (`contexto/slack/geral.md`, 2023-09-12: *"a interface de 2020 se pagou"*).
- Evitou incluir o SDK oficial do Twilio como dependência adicional, usando diretamente `guzzlehttp/guzzle`.

### Negativas

- Introduziu custo por mensagem enviada (centavos por SMS, conforme `contexto/slack/arquitetura.md`), posteriormente apontado em 2023 como caro por mensagem e menos lido do que o WhatsApp (faltas ainda em 18% no piloto antes do WhatsApp, segundo `contexto/slack/geral.md`).
- Criou dependência de disponibilidade de um provedor externo, cuja instabilidade em março de 2024 gerou timeouts e exigiu revisão dos parâmetros de retentativa e timeout da fila (`contexto/slack/arquitetura.md`).
- Exigiu tratamento dedicado para normalização de telefones brasileiros sem DDD, corrigido posteriormente com `Telefone::e164` (`13eb367`).
- A configuração global por variáveis de ambiente não oferecia escolha de canal por clínica na entrega inicial.

## Evidências

### Commits

- `850b301` (`2020-03-10`) — criação da interface `CanalLembrete`, implementação `EmailCanal` e desacoplamento de `EnviarLembreteAgendamento`.
- `8aad430` (`2020-03-12`) — implementação de `SmsTwilio` com chamada HTTP direta via Guzzle e criação de `config/lembretes.php`.
- `ecca671` (`2020-03-16`) — definição das variáveis de ambiente e padrão `sms` em `config/lembretes.php` e `.env.example`.
- `8e6ba6a` (`2020-07-08`) — adição de `LogCanal` para simular envio de SMS em desenvolvimento.
- `13eb367` (`2020-09-09`) — criação de `app/Lembretes/Telefone.php` para normalização E.164 de telefones sem DDD.

### Arquivos do repositório

- `app/Lembretes/CanalLembrete.php`
- `app/Lembretes/Canais/SmsTwilio.php`
- `app/Lembretes/Canais/EmailCanal.php`
- `app/Lembretes/Canais/LogCanal.php`
- `app/Lembretes/Telefone.php`
- `config/lembretes.php`
- `app/Providers/AppServiceProvider.php`
- `app/Jobs/EnviarLembreteAgendamento.php`
- `.env.example`

### Rastros

- `contexto/slack/arquitetura.md` — discussão de 2020-03-10 a 2020-03-16 (queixa de 6 clínicas, 22% de faltas na Odonto Vila Mariana, descarte de manter e-mail e WhatsApp em 2020, escolha do Twilio e da interface `CanalLembrete`) e relato de instabilidade do Twilio em 2024-03-12.
- `contexto/slack/geral.md` — mensagens de 2023-09-12 confirmando o reaproveitamento de `CanalLembrete` na adoção do WhatsApp e os dados de custo/eficácia do SMS (18% de faltas antes do WhatsApp).
