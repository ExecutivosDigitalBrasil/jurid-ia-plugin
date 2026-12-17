---
name: propostas-e-leads
description: >
  Cria e acompanha propostas de honorários, o funil de leads e as ofertas do Jurid Leads na Jurid.IA. Use quando a pessoa pedir "faz uma proposta de honorários", "quais propostas estão abertas", "como está meu funil" ou "tem lead novo".
---

# Propostas e leads

## Criar uma proposta

1. `jurid_analisar_pedido_de_proposta` com o relato do caso. Pergunte só o que a análise indicar que falta.
2. Os honorários são decisão do advogado. Se não informou o valor, pergunte. Se pedir sugestão, use propostas anteriores dele (`jurid_listar_propostas`) e lembre de conferir a tabela da OAB do estado.
3. `jurid_criar_proposta`, depois mostre o texto com `jurid_obter_proposta`. Ajustes: `jurid_atualizar_proposta`.
4. `jurid_revisar_proposta` registra que o **advogado leu e aprovou**. Só chame depois de ele ver o texto e dizer que aprova.
5. `jurid_enviar_proposta` pede confirmação. Mostre destinatário, canal e valor, e espere o sim. Aprovar o texto não é autorizar o envio.

Não escreva promessa de resultado nem garantia de êxito na proposta ou em mensagens a interessados.

## Acompanhar

`jurid_resumo_propostas` para os números e `jurid_listar_propostas` para a lista. Destaque as enviadas sem resposta e perto de vencer, e ofereça uma mensagem curta de retomada. O texto é para a pessoa enviar.

## Funil (CRM)

`jurid_listar_leads` e `jurid_obter_lead`. Priorize por tempo parado na etapa e valor estimado. Mudanças: `jurid_alterar_lead`, `jurid_anotar_lead`.

## Jurid Leads

1. `jurid_listar_ofertas_de_leads` e `jurid_obter_oferta_de_lead`: mostre caso, nota de qualidade e prazo de resposta, se houver.
2. Antes de aceitar, veja `jurid_cota_de_leads` e diga se vai usar a cota do plano ou créditos, e quantos.
3. `jurid_aceitar_oferta_de_lead` revela o contato e consome a cota: confirme uma oferta por vez.
4. Para recusar, o motivo é obrigatório; pergunte, não invente.
5. Depois de aceitar, ofereça a primeira mensagem e o pedido de documentos (`jurid_pedir_documentos_ao_lead`).
