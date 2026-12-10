# Metodologia de auditoria de confiabilidade e privacidade — V1

**Estado:** PROPOSTO / REVIEW_ONLY — `claim_allowed=false`.
**Escopo:** metodologia geral para aplicações móveis, com exemplos sintéticos; não é relatório de incidente de um fornecedor específico, parecer jurídico, certificação ou denúncia.

## 1. Objetivo e limites

Investigar a consistência do estado apresentado ao titular, disponibilidade, uso de memória e proporcionalidade de dados de diagnóstico, sem presumir defeitos, autoria, intenção, ilícito ou nexo causal. Utilizar somente ambientes e dados autorizados. Não coletar dados de terceiros, contornar controles, provocar falhas em serviços de produção ou publicar evidências privadas.

## 2. Matriz de observação

| Dimensão | Indicador | Limite interpretativo |
| --- | --- | --- |
| Disponibilidade | Erro, encerramento ou reconstrução da interface | Não distingue sozinho defeito, pressão de memória ou comportamento normal |
| Memória gerenciada | Orçamento informado pelo runtime e ocupação observada | Limite do runtime não equivale a decisão deliberada da aplicação |
| Persistência | Divergência entre estados local e remoto | Não comprova recuperação indevida sem identidade e revisão verificadas |
| Diagnóstico | Presença de biblioteca ou configuração declarada | Presença não comprova habilitação, execução ou transmissão |
| Privacidade | Finalidade, categorias, destinatários e retenção declarados | Tráfego ou capacidade técnica não identifica conteúdo transmitido |
| Proveniência | Identidade de versão, build e artefato | Hash prova correspondência de bytes, não veracidade nem titularidade |

## 3. DO_CONTRA — falsificação bilateral

1. Não presumir segurança nem irregularidade a partir da reputação do fornecedor.
2. Considerar explicações alternativas: pressão de memória do sistema, reconstrução de interface, cache, variações de versão e comportamento de bibliotecas.
3. Distinguir observações independentes de capturas repetidas de um mesmo evento.
4. Separar observação, hipótese, capacidade técnica, execução observada e nexo causal.
5. Registrar resultado negativo, desconhecido e não testado sem equipará-los.
6. Exigir revisão independente antes de qualquer conclusão sobre violação ou responsabilidade.

## 4. Protocolo de evidência

Cada registro privado deve conter identificador, origem, horário quando conhecido, versão, descrição objetiva, método, resultado, limitações, falsificador e próximo passo. Preservar originais sob acesso restrito e utilizar sucessores append-only para correções. Comparações entre builds diferentes não autorizam atribuir funções ou comportamentos de um ao outro.

Exemplo exclusivamente sintético: em uma aplicação de teste, uma tela é reconstruída após uma falha de memória. O registro permite classificar um problema de disponibilidade; não permite concluir que dados tenham sido enviados, que a falha tenha sido intencional ou que exista incidente de segurança envolvendo dados pessoais.

## 5. Governança jurídica e normativa

Consultar o texto vigente da [Lei nº 13.709/2018 (LGPD)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) e as orientações oficiais da [ANPD](https://www.gov.br/anpd/pt-br). As dimensões de finalidade, necessidade, transparência, direitos do titular, segurança e prestação de contas são eixos de pesquisa; aplicabilidade, enquadramento e responsabilidade dependem dos fatos e de revisão jurídica independente. Falha de disponibilidade não equivale automaticamente a incidente de segurança notificável.

Adota-se uma inspiração metodológica de engenharia de confiabilidade e análise de perigos, sem reivindicar conformidade ou certificação MIL-STD.

## 6. Gate de divulgação

- Somente metodologia geral e exemplos sintéticos.
- Sem identificação de pessoas, fornecedores, aplicações ou eventos particulares.
- Sem capturas, binários, logs, identificadores de compilação, hashes privados, links de custódia ou conteúdo de conversas.
- Sem alegações de espionagem, coleta indevida, dolo, infração ou ataque.
- Sem redistribuição de código ou material de terceiros.

`SOURCE != ARTIFACT != EXECUTION != EVIDENCE != CLAIM`

`claim_allowed=false` para qualquer conclusão individual de fato, ilícito, causalidade ou conformidade. Revisão jurídica e técnica independente: pendente. A correção deste documento deve ser feita por sucessor rastreável, preservando o histórico.
