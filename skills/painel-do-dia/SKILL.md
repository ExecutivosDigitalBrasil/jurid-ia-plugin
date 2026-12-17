---
name: painel-do-dia
description: >
  Monta o panorama do dia e da semana do advogado com os dados da Jurid.IA: prazos, compromissos, tarefas e publicações. Use quando a pessoa pedir "o que tenho hoje no escritório", "meu painel da Jurid.IA" ou "prazos e audiências da semana".
---

# Painel do dia

1. Chame `jurid_painel_do_dia` com `escopo: mine`. Use `office` só se pedirem o escritório todo.
2. Em paralelo, complete com `jurid_resumo_monitoramento` (prazos vencidos e de hoje), `jurid_listar_prazos` (abertos, vencidos e dos próximos 7 dias) e `jurid_listar_tarefas` (visão `mine`).
3. Se houver audiência ou reunião com cliente hoje, ofereça o dossiê (skill `dossie-do-cliente`). Não o monte sem pedirem.

## Entrega

Ordene por consequência, não por módulo:

1. **Urgente:** prazos vencidos e que vencem hoje, com processo, cliente e ato.
2. **Hoje:** compromissos por horário.
3. **Até sexta:** prazos e audiências da semana.
4. **Para olhar:** publicações não lidas, tarefas atrasadas, propostas vistas ou vencendo, valores em atraso.

Termine com uma sugestão de por onde começar e o motivo. Omita blocos vazios, mas diga expressamente quando não houver prazo vencido nem vencendo hoje. Se um bloco não veio por causa do papel da pessoa ou por erro, diga: ausência de dado não é ausência de prazo.

Ler publicações por aqui não as marca como lidas. Só use `jurid_marcar_publicacoes_lidas` se pedirem.
