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
| `dossie-do-cliente` | Situação de um cliente e consulta a atendimentos já gravados (não grava) |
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
- Você pode revogar o acesso em Configurações → Integrações, na Jurid.IA.

## O que as ferramentas do conector podem fazer

O servidor da Jurid.IA tem 135 ferramentas. Sem "permitir ações", o Claude só consulta. Com a permissão, ele também pode:

| Tipo | O que faz |
|---|---|
| **Criar e alterar** | Clientes, processos, prazos, compromissos, tarefas, lançamentos, propostas, leads, documentos, monitoramentos e configurações de propostas e de leads |
| **Enviar** | Manda proposta de honorários ao cliente por e-mail ou gera o link público dela. Envia convite por e-mail para entrar no escritório |
| **Excluir** | Clientes e o espaço deles, documentos, tarefas, lançamentos, registros de trabalho e leads. Propostas vão para a lixeira |
| **Mudar acesso** | Convida membros, define o papel deles (inclusive administrador) e aprova ou recusa pedidos de entrada no escritório |
| **Gastar saldo do plano** | Aceitar um caso do Jurid Leads usa a cota ou créditos já existentes. O chat jurídico usa a cota de IA |

**O que pede confirmação:** excluir clientes, documentos, tarefas, lançamentos, registros de trabalho ou leads, enviar proposta, convidar membro e aceitar caso ficam pendentes até você confirmar na conversa. Ações simples são gravadas na hora e, em geral, podem ser desfeitas.

**O que não faz:** não paga, não transfere dinheiro, não compra créditos, não muda de plano e não publica em redes sociais. O financeiro é só registro contábil. Mensagens de cobrança e pedidos de documentos são apenas redigidos: quem envia é você.

*English: with the user's permission, the server's tools can create and edit firm records; send fee proposals and member invitations by email; delete clients, documents, tasks, ledger entries, work records, leads and proposals; change access by inviting members, setting roles and approving or declining join requests; and consume existing plan quota or credits. They never pay, transfer money or publish. High-risk actions stay pending until the user confirms in the chat.*

## Gravações e monitoramento: o que envolve outras pessoas

**O plugin não grava ninguém.** Ele não liga microfone, não entra em reunião e não inicia gravação. Só consulta, resume e organiza gravações que um usuário do escritório já fez na Jurid.IA.

- **Os participantes precisam ser avisados.** Pelos [Termos de Uso](https://sistema.juridia.com.br/termos) (seção 6), quem aciona a gravação deve informar todos os participantes e ter consentimento ou outra autorização legal. Gravações proibidas por lei não são permitidas.
- **Quem vê:** o administrador vê as gravações do escritório; os demais, só as próprias.
- **Prazo:** em ambientes novos, áudio e vídeo são apagados em 365 dias, prazo que o administrador pode ajustar. Transcrições e resumos ficam até serem excluídos.

**O monitoramento acompanha publicações oficiais, não a vida de pessoas.** Ele busca no Diário de Justiça por número de processo, OAB ou nome de parte, para o advogado não perder prazos dos casos em que atua. Não acompanha localização, mensagens, redes sociais nem aparelhos.

- As pessoas citadas nas publicações **não recebem aviso** desse acompanhamento, porque a fonte é pública e oficial.
- É proibido usar esses dados para perseguição, discriminação ou fraude (Termos, seção 8.1).

*English: this plugin does not record anyone. It only reads recordings that a firm member already made in Jurid.IA. Under the Terms of Use, whoever starts a recording must inform all participants and have consent or another legal basis. Monitoring only searches the official court gazette by case number, bar number or party name, for the lawyer's own cases; people named in those public notices are not notified. Use for stalking or harassment is prohibited.*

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
