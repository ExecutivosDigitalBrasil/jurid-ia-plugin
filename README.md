# Jurid.IA para Advogados

Conecta o Claude ao seu escritório de advocacia na [Jurid.IA](https://www.juridia.com.br). Pergunte sobre prazos, processos e clientes, prepare minutas com citações conferidas e acompanhe propostas e honorários, sem sair da conversa.

*English summary: Jurid.IA is a practice-management platform for Brazilian law firms. This plugin bundles seven skills and one remote MCP server (OAuth sign-in) so lawyers can query deadlines, cases, clients, documents, fee proposals and firm finances from Claude. It requires a Jurid.IA account. Content is in Brazilian Portuguese.*

## Experimente

- "O que tenho hoje e nesta semana no escritório?"
- "Quais prazos vencem até sexta?"
- "Acha jurisprudência sobre dano moral por negativação indevida."
- "Prepara minha reunião com a cliente Maria Souza."
- "Faz uma proposta de honorários para um divórcio consensual."

## O que vem no plugin

| Skill | Para quê |
|---|---|
| `jurid-ia` | Conexão, dúvidas de uso e desfazer ações |
| `painel-do-dia` | Prazos, compromissos e tarefas do dia e da semana |
| `prazos-e-publicacoes` | Diário de Justiça, contagem de prazo e andamentos |
| `pecas-e-pesquisa` | Minutas e revisão de peças, jurisprudência e legislação |
| `dossie-do-cliente` | Situação de um cliente e gravações de atendimento |
| `propostas-e-leads` | Propostas de honorários e funil de interessados |
| `financeiro-e-cobranca` | Registro de contas, honorários e horas |

## Como conectar

1. Instale o plugin.
2. Na aba de conectores do plugin, conecte a Jurid.IA, entre com seu login e autorize. No Claude Code, use `/mcp`.
3. Marque "permitir ações" só se quiser que o Claude também crie e altere informações. Sem isso, ele apenas consulta.
4. Teste com: "Confere minha conexão com a Jurid.IA".

É preciso ter conta na Jurid.IA e 18 anos ou mais.

## O que o plugin acessa e envia

- O plugin contém apenas instruções em texto. Não instala programas nem roda código no seu computador.
- A única conexão é com `https://sistema-api.juridia.com.br/api/mcp`, servidor da própria Jurid.IA.
- Para responder, o Claude envia a esse servidor os termos da sua pesquisa e os dados da ação que você pediu. Ele recebe de volta os dados do escritório que o seu papel permite ver.
- Registros financeiros são apenas contábeis: o plugin não paga, não transfere e não movimenta dinheiro.
- Ações de risco, como excluir um cliente, enviar uma proposta ou aceitar um lead, pedem a sua confirmação na conversa.
- Você pode revogar o acesso em Configurações → Integrações, na Jurid.IA.

## Uso responsável

As respostas são geradas com inteligência artificial e servem de apoio ao advogado. Elas não substituem a análise profissional. Confira prazos, citações e minutas antes de usar ou protocolar.

## Problemas comuns

- **O conector não aparece ou não conecta:** abra os conectores do Claude, remova a Jurid.IA e conecte de novo.
- **O Claude só consulta e não cria nada:** reconecte marcando "permitir ações".
- **Uma informação não aparece:** seu papel no escritório pode não ter acesso. Peça "confere minha conexão com a Jurid.IA".

Nunca cole senhas ou tokens de acesso em uma conversa.

## Suporte

- Produto, privacidade e segurança: suporte@juridia.com.br
- WhatsApp: +55 41 99781-9114

## Privacidade, termos e licença

- [Política de Privacidade](https://sistema.juridia.com.br/privacidade) (a seção 8 trata dos agentes de IA)
- [Termos de Uso](https://sistema.juridia.com.br/termos)
- Licença proprietária da Juridia LTDA: veja `LICENSE`
