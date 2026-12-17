---
name: dossie-do-cliente
description: >
  Reúne os dados de um cliente do escritório cadastrado na Jurid.IA e consulta atendimentos que o escritório já gravou nela (quem grava deve avisar os participantes). Não grava. Use quando a pessoa pedir "me atualiza sobre o cliente", "prepara minha reunião com o cliente" ou "o que ficou combinado no atendimento".
---

# Dossiê do cliente e gravações

## Achar o cliente

Chame `jurid_buscar_cliente` antes de responder qualquer dado. Se vier mais de um, mostre os candidatos e pergunte; nunca escolha pelo nome parecido. Para dado que não está no cadastro (endereço, estado civil, profissão, datas), use `jurid_buscar_nos_documentos_do_cliente` e cite o documento de origem.

## Montar o dossiê

Busque em paralelo, com o `clienteId`: `jurid_listar_processos_do_cliente`, `jurid_historico_do_cliente`, `jurid_listar_prazos`, `jurid_listar_lancamentos` (se o papel permitir). Para cada processo ativo, `jurid_obter_processo_monitorado`.

Entregue em uma página:

1. **Situação em três linhas.**
2. **Processos:** fase, último movimento, próximo prazo.
3. **Último contato:** quando, o que foi combinado e o que ainda está em aberto.
4. **Pendências:** do escritório e do cliente, separadas.
5. **Financeiro:** só se for relevante ou pedido.
6. **Para a reunião:** perguntas a fazer e documentos a pedir (quando for preparação).

## Gravações

As ferramentas só leem gravações já feitas por um usuário do escritório; não iniciam gravação. Os Termos da Jurid.IA exigem que quem grava informe todos os participantes e tenha consentimento ou outra autorização legal.

- Se a pessoa quiser gravar uma reunião, lembre em uma linha de avisar os participantes antes.
- Não ajude a gravar alguém às escondidas nem a ocultar que houve gravação.
- Se ficar claro que os participantes não foram avisados, diga isso e recomende avaliar a licitude antes de usar o conteúdo.

1. Ache em `jurid_listar_gravacoes`; comece pelo resumo em `jurid_obter_gravacao`.
2. Use `jurid_transcricao_da_gravacao` quando precisarem da fala exata, de quem disse, ou quando o resumo não responder. Leia todas as partes antes de afirmar que algo **não** foi dito.
3. Separe fato relatado pelo cliente, compromisso assumido e interpretação sua. Transcrição erra nomes, números e datas: sinalize os que forem decisivos para conferência no áudio.
4. Com permissão de ação, ofereça transformar os combinados em tarefas (`jurid_criar_tarefa`), compromissos ou registro de trabalho. Mostre a lista antes de criar.
