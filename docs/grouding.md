Atue como um Arquiteto Principal de Sistemas Distribuídos e Performance de IA. Realize uma auditoria técnica rigorosa nos artefatos anexados (código-fonte da aplicação, payloads de integração, políticas do Azure APIM, configurações do proxy B3GPT, regras de rede/Zscaler e logs/traces) referentes à nossa integração de Grounding com `gemini-2.5-flash`.

Atualmente a latência total está entre 5s e 10s. Audite sistematicamente os 10 pontos da matriz abaixo, buscando evidências concretas nos arquivos:

1. **[AUD-01] Thinking Budget (`gemini-2.5-flash`):** Verifique se `generationConfig.thinkingConfig.thinkingBudget` está explicitamente definido como `0`. Lembre-se de que o Gemini 2.5 Flash ativa raciocínio interno por padrão antes e depois da busca, adicionando segundos de latência oculta.
2. **[AUD-02] Limite de Tokens e Contexto:** Identifique o valor exato de `maxOutputTokens`, o tamanho do `systemInstruction` e se há acúmulo de histórico de conversa inflando o *prefill* na etapa de síntese pós-busca.
3. **[AUD-03] Controle de Acionamento do Grounding:** Inspecione o bloco `tools` (`googleSearch` vs. `googleSearchRetrieval` + `dynamicRetrievalConfig` / `dynamicThreshold`) e o `systemInstruction`. Avalie se a busca está sendo disparada incondicionalmente mesmo para consultas triviais ou que não exigem dados externos em tempo real.
4. **[AUD-04] Peso do `groundingMetadata`:** Verifique como o response da Google API é tratado e repassado (especialmente `groundingChunks` e `searchEntryPoint.renderedContent`) e se esse volume impacta serialização ou inspeção DLP.
5. **[AUD-05] Streaming SSE vs. Unary:** Confirme se as chamadas utilizam `:generateContent` (bloqueante) ou `:streamGenerateContent?alt=sse`.
6. **[AUD-06] Buffering na Cadeia (APIM + B3GPT + Zscaler):** Analise políticas `<forward-request>` do Azure APIM (`buffer-response="false"`), políticas `<outbound>` que leiam o corpo da resposta, configurações de reverse proxy no B3GPT e impacto de inspeção SSL/DLP do Zscaler que impeçam o fluxo contínuo de chunks SSE.
7. **[AUD-07] Persistência de Conexões e HTTP/2:** Verifique a configuração do cliente HTTP (ex.: `SocketsHttpHandler`, `PooledConnectionLifetime`, `EnableMultipleHttp2Connections`, `KeepAlive`) e a negociação HTTP/2 entre Aplicação, APIM e B3GPT para eliminar penalidades repetidas de DNS + TCP + TLS Handshake.
8. **[AUD-08] Roteamento Regional (Data Residency):** Identifique o endpoint exato de destino da Google Cloud configurado no B3GPT (`southamerica-east1` vs. `us-central1` ou `global`) e calcule a penalidade de RTT envolvida.
9. **[AUD-09] Arquitetura de Cache (L1 Exato + L2 Semântico):** Verifique se existe algum mecanismo de cache antes do B3GPT. Caso não exista ou seja parcial, especifique exatamente onde interceptar a chamada no nosso fluxo atual para implementar Redis L1 (hash SHA-256 normalizado) e Redis L2 (busca vetorial HNSW com similaridade de cosseno >= 0.92), definindo chaves e TTLs adequados aos nossos dados.
10. **[AUD-10] Telemetria e Spans:** Verifique se os logs/traces atuais separam `TTFB` de `TTLB` e isolam o tempo gasto em cada hop da rede.

Para cada item auditado, responda obrigatoriamente neste formato:
- **Status:** [CONFORME | NÃO CONFORME | NÃO EVIDENCIADO NOS ARQUIVOS]
- **Evidência Técnica:** [Arquivo, linha, política ou trecho exato encontrado]
- **Impacto Estimado na Latência:** [Em milissegundos ou segundos]
- **Plano de Correção Exato:** [Código, JSON ou configuração pronta para aplicar]
