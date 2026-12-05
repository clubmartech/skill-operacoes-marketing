# Interface — operacoes-marketing

**Quando entra:** Operações de marketing: SOP e runbook que são seguidos (dono é papel, passo com resultado observável, "quando dá errado"), definições que travam a operação (lead, MQL, churn), funil vs jornada, priorizar com RICE/ICE, e a cadência que acompanha decisões (planejado × realizado, problema que volta vira análise de causa). Use para "escreve o SOP", "documenta esse processo", "como priorizar", "o que é MQL aqui", "como eu acompanho isso", "o mesmo problema toda semana". NÃO use para sistema de documentação (`documentation-strategy`), roteamento de lead (`revops`), automatizar (`automacoes-integracoes`), métricas (`dados-e-metricas`) nem relatório do período (`relatorio-recorrente`).

**Recebe:** processo, responsáveis, dependências e objetivo

**Entrega:** procedimento operacional com entradas, saídas e responsabilidade; rotina de acompanhamento com dono, prazo, planejado × realizado e fila de análise de causa

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se o trabalho for recorrente → engenharia-de-loop** (`propria:engenharia-de-loop`). Entregue: procedimento operacional com entradas, saídas e responsabilidade; decisões, fontes, restrições e pendências preservadas. Localização: `../engenharia-de-loop/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Separar diagnóstico, hipótese e recomendação; explicitar premissas, trade-offs, métricas e próximo experimento.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
