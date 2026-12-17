---
name: financeiro-e-cobranca
description: >
  Consulta e registra contas a receber e a pagar, honorários e horas do escritório na Jurid.IA. Não movimenta dinheiro. Use quando a pessoa pedir "quanto tenho a receber", "quem está com honorários em atraso", "lança esse honorário" ou "registra as horas".
---

# Financeiro e cobrança

Estas ferramentas fazem registros contábeis do escritório. Não pagam, não transferem e não cobram em cartão ou Pix.

Os valores vêm em **centavos**: divida por 100 ao mostrar (R$ 1.234,56) e confira a unidade ao gravar. O acesso depende do papel: associado só vê lançamentos dos clientes que acessa, informando `clienteId`.

## Consultar

- Mês, trimestre ou ano: `jurid_resumo_financeiro`.
- Atrasados e a vencer: `jurid_pendencias_financeiras`.
- Detalhe: `jurid_listar_lancamentos`. Some só depois de percorrer todas as páginas.

Traga recebido, pago, saldo, a receber e atrasado, e depois quem concentra o atraso. Não misture valor previsto com recebido.

## Cobrar

1. Confirme em `jurid_listar_lancamentos` que o valor segue em aberto e há quanto tempo.
2. Veja o que já foi dito em `jurid_listar_mensagens_de_cobranca`, para ajustar o tom.
3. `jurid_redigir_mensagem_de_cobranca` escreve, mas **não envia**. Entregue o texto para a pessoa mandar.

Mantenha a mensagem cordial e objetiva, sem ameaça e sem expor a dívida a terceiros.

## Lançar

- À vista e simples: `jurid_criar_lancamento`. A prazo, parcelado ou mensal: `jurid_criar_cobranca`.
- Confirme antes: cliente, valor, vencimento, número de parcelas e se é receita ou despesa.
- Baixa: `jurid_alterar_lancamento`, com a data do pagamento. Só dê baixa se a pessoa disser que recebeu ou pagou.
- Excluir pode atingir a série inteira: diga se é uma parcela ou todas.

## Horas e custos

`jurid_registrar_trabalho` guarda o atendimento; `jurid_lancar_trabalho_no_financeiro` gera as contas a receber e a reembolsar. São dois passos: pergunte antes do segundo.
