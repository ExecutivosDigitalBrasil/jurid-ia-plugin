---
name: prazos-e-publicacoes
description: >
  Consulta prazos processuais, publicações do Diário de Justiça e andamentos na Jurid.IA, e calcula vencimentos. Use quando a pessoa pedir "quais prazos vencem", "resume essa publicação", "quando vence a contestação", "como está o processo" ou para monitorar OAB ou processo.
---

# Prazos e publicações

## Triar publicações

1. `jurid_listar_publicacoes` com o filtro do pedido; abra cada uma relevante com `jurid_obter_publicacao`.
2. Para cada uma, informe: processo e cliente, o que foi decidido, **se exige providência**, qual ato, e o prazo já extraído (`jurid_listar_prazos`).
3. O teor é cortado em 6.000 caracteres. Se terminar no meio, avise que o dispositivo pode estar fora do trecho e mande conferir o original.
4. Ofereça levar à agenda com `jurid_agendar_publicacao`.

## Calcular prazo

1. Ache o ato em `jurid_listar_atos_processuais` e use a `chave` em `jurid_calcular_prazo`. Não conte dias de cabeça.
2. Antes de calcular, tenha certeza de: data do termo e se ela é a da **disponibilização** ou a da **publicação**; tribunal e estado; regime (CPC, CLT, CPP, JEC); e prazo em dobro. Pergunte o que faltar.
3. Entregue o vencimento, o termo inicial, a contagem (úteis ou corridos), o fundamento e os feriados ou recesso considerados.
4. Lembre em uma linha de conferir no processo: feriado municipal e suspensão do tribunal podem mudar a data.

Se o seu cálculo divergir do prazo cadastrado, mostre os dois e a causa provável. Trabalhe com a data mais próxima até a pessoa decidir.

## Ver um processo

Com o número CNJ: `jurid_obter_processo_monitorado` (partes, andamentos, prazos, linha do tempo). Sem ele: `jurid_listar_processos` por busca. Resuma em fase atual, último movimento, próximo prazo e o que depende do escritório.

## Alterar

- `jurid_atualizar_prazo`: cumprir, descartar, reabrir, mudar data ou responsável. Só marque como cumprido ou descarte quando a pessoa disser expressamente qual prazo; ele deixa de aparecer entre os abertos.
- `jurid_monitorar`: antes, veja a vaga em `jurid_limites_do_monitoramento`. Prefira o número do processo. Ele busca só publicações oficiais do Diário de Justiça. Monitore nome de parte apenas para um caso ou cliente do escritório; pergunte qual é, se não estiver claro. Não use para acompanhar a vida de alguém, como ex-companheiro, vizinho ou funcionário.
