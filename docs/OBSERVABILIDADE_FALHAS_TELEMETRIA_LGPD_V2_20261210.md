# Observabilidade de falhas e governança de telemetria — V2

Data: 2026-12-10. Sucessor metodológico de [V1](METODOLOGIA_AUDITORIA_CONFIABILIDADE_PRIVACIDADE_20261209.md).

Estado: REVIEW_ONLY; claim_allowed=false. Proposta geral para revisão independente, sem identificação de fornecedor, usuário ou incidente real.

## 1. Separação dos mecanismos

A visibilidade de falhas na interface, o registro local de diagnóstico, a transmissão automática e o envio manual de feedback são eventos distintos. Uma configuração de desenvolvedor que amplia a visibilidade de erros não constitui autorização para transmitir informações. A ausência de diálogo não prova que houve envio; cancelar um formulário manual tampouco determina a configuração de outros canais.

| Canal genérico | Evidência necessária |
| --- | --- |
| Sistema operacional e diagnóstico da plataforma | Configuração aplicável e documentação do tratamento |
| Feedback manual | Ação registrada e categorias informadas |
| Telemetria da aplicação | Configuração efetiva, finalidade, categorias e retenção |
| Persistência e retomada de diagnósticos | Registro autorizado de eventos e confirmação do destino |

## 2. Memória e confiabilidade

Em ambiente de teste próprio, usar dados sintéticos para avaliar pressão de heap, coleta de lixo, disponibilidade, reconstrução da interface e consistência de estados. Uma falha de alocação não identifica por si só os objetos retidos, a causa raiz ou a intenção do desenvolvedor. Um relatório de erro não comprova transmissão de conteúdo. Não provocar falhas em serviços de produção, interceptar informações privadas ou contornar controles.

## 3. DO_CONTRA bilateral

| Proposição | Falsificador ou limite |
| --- | --- |
| Toda falha aparece ao usuário | A visibilidade depende do sistema e da configuração |
| Ausência de diálogo prova envio automático | Registro e transmissão exigem evidência própria |
| Presença de um SDK prova coleta | É necessário conhecer a configuração e o comportamento efetivo |
| Recorrência prova intenção | Explicações alternativas e causalidade devem ser avaliadas |
| Cancelar feedback interrompe todos os canais | Cada canal tem controles próprios |
| Limite de memória prova projeto deliberadamente inadequado | O orçamento do runtime, a carga e a retenção devem ser distinguidos |

## 4. Requisitos de transparência e minimização

Avaliar, conforme aplicabilidade, finalidade, necessidade, transparência, segurança, prevenção e prestação de contas (art. 6º da LGPD); direitos do titular e acesso (arts. 18 e 19); registro de operações (art. 37); medidas de segurança (art. 46); e requisitos de comunicação de incidentes (art. 48). Uma falha de disponibilidade não estabelece automaticamente incidente notificável. Base legal, papéis dos agentes, exceções e deveres dependem dos fatos e da análise jurídica.

Perguntas para revisão pelo controlador: quais categorias de diagnóstico são tratadas, para quais finalidades e bases legais, com quais destinatários, por quanto tempo, sob quais controles de minimização, acesso e exclusão, e quais canais são independentes da interface de feedback?

## 5. Referências públicas

- [LGPD — Lei 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm).
- [ANPD](https://www.gov.br/anpd/pt-br).
- [Android — ANR](https://developer.android.com/topic/performance/vitals/anr).
- [Android — ApplicationExitInfo](https://developer.android.com/reference/android/app/ApplicationExitInfo).
- [Android — Retrace](https://developer.android.com/tools/retrace).

## 6. Gate de divulgação e revisão

Somente método geral. Não contém dados pessoais, logs reais, capturas, binários, identificadores de compilação, hashes privados, links de custódia ou alegações contra terceiros. Revisão técnica e jurídica independente pendente. Não reivindica certificação MIL-STD nem conclui infração. Correções por sucessor rastreável.
