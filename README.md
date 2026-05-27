# Pipeline de Tradução Juramentada

> Case study de arquitetura — orquestração serverless ponta a ponta para produção, validação e assinatura digital de traduções juramentadas em uma operação de cidadania europeia em escala.

> ℹ️ Este repositório é um **estudo de caso de arquitetura**, não o código de produção. Descreve um sistema que construí no contexto profissional, publicado com autorização e sem qualquer código proprietário, credencial ou dado de cliente. Nomes de recursos e detalhes sensíveis foram generalizados.

## Contexto

Operação de cidadania europeia processando milhares de requerimentos por mês. Cada processo exige múltiplas certidões traduzidas por tradutor juramentado, validadas e assinadas digitalmente antes do protocolo. O fluxo manual envolvia comprar a tradução, conferir o documento, coletar assinatura e devolver ao processo — etapa por etapa, sujeito a erro e sem rastreabilidade no CRM.

O pipeline automatiza esse ciclo: uma mudança de estágio no CRM dispara a orquestração, que valida o documento, monitora o progresso, integra provedores de assinatura digital e devolve o resultado ao card — tudo serverless, observável e idempotente.

## Arquitetura

```
[Bitrix24 — Smart Process Automation]
        │  (webhook on stage change)
        ▼
[API Gateway] ──► [Worker Lambda]  ◄─── orquestração principal
                        │
                        ├─► [Validator Lambda]      valida documento/payload
                        ├─► [S3]                     documentos versionados
                        ├─► [Assinatura — BRLex]     assinatura de documento + status
                        ├─► [Assinatura — Autentique] processamento de status de assinatura
                        └─► [Bitrix24 REST]          atualiza card + anexa resultado

[MonitorDaily Lambda]  ── varredura diária de processos pendentes / SLA
[Selftest Lambda]      ── health-check automático do pipeline
[LogRetention]         ── política de retenção de logs (CloudWatch)
```

Stack provisionada como infraestrutura como código (padrão CDK — daí os Lambdas com sufixos de construct). Cada função tem uma responsabilidade única e se comunica por eventos e por referências no S3 — nenhum estado vive em memória entre invocações.

## Componentes

| Lambda | Runtime | Responsabilidade |
|---|---|---|
| **Worker** | Node.js | Orquestrador. Recebe o webhook, carrega contexto do processo e dispara o sub-fluxo correto. Idempotente por identificador de processo. |
| **Validator** | Node.js | Valida estrutura do documento e do payload antes de avançar — barra lixo cedo. |
| **MonitorDaily** | Node.js | Rotina agendada (EventBridge) que varre processos pendentes e dispara alertas de SLA. |
| **Selftest** | Node.js | Health-check sintético do pipeline ponta a ponta, executado periodicamente. |
| **LogRetention** | Node.js | Aplica política de retenção sobre os log groups do CloudWatch. |
| **assinatura-documento** | Python | Cria a solicitação de assinatura no provedor (BRLex). |
| **status-assinatura** | Python | Consulta e processa o status da assinatura, fechando o ciclo. |
| **autentique-status-processor** | Python | Processa callbacks/status de assinatura via Autentique (fluxo alternativo). |

## Stack

- **CRM / orquestração de negócio**: Bitrix24 (Smart Process Automation, webhooks, REST API)
- **Compute**: AWS Lambda (Node.js + Python) + API Gateway
- **Storage**: Amazon S3 (documentos versionados)
- **Assinatura digital**: BRLex e Autentique
- **Agendamento**: Amazon EventBridge (rotinas diárias e self-test)
- **Observabilidade**: CloudWatch Logs com política de retenção dedicada
- **IaC**: AWS CDK

## Decisões de arquitetura

- **Por que serverless?** Volume em rajadas (picos de fim de mês). Pagar por invocação supera manter compute ocioso.
- **Por que separar Worker e Validator?** Validar cedo, num Lambda dedicado, evita que payload malformado contamine o orquestrador e facilita testar a validação isoladamente.
- **Por que S3 entre etapas?** Documentos passam de dezenas de MB. Trafegar por referência S3 respeita os limites do Lambda, versiona e desacopla as etapas.
- **Por que dois provedores de assinatura (BRLex + Autentique)?** Fluxos distintos com requisitos distintos — redundância e cobertura de casos onde um provedor não atende.
- **Por que Selftest e MonitorDaily?** Pipeline crítico precisa de observabilidade ativa: o self-test detecta quebra antes do usuário, o monitor diário garante que nada fique preso violando SLA.

## Impacto

- Substituiu fluxo manual de ~15 min/processo por execução autônoma em segundos.
- Rastreabilidade ponta a ponta (Bitrix24 + CloudWatch).
- Self-test e monitor diário deram visibilidade proativa de falhas.

## Superfície de integração

O arquivo [`.env.example`](./.env.example) documenta as variáveis que um sistema equivalente precisaria — sem nenhum valor real, só os nomes, para ilustrar os pontos de integração.

## Licença

MIT — ver [LICENSE](./LICENSE).

---

*Sistema construído na operação Growth7. Estudo de caso publicado com autorização, para fins de portfólio.*
