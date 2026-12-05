# Contexto do projeto — campos usados por `operacoes-marketing`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.modelo` | B2B tem SLA marketing↔vendas e MQL; B2C costuma ter funil de compra e recompra | B2B | recomendado |
| `mercado.segmento` | exemplos e etapas de funil | SaaS B2B; varejo; clínica | recomendado |
| `canais.ativos` | quais rotinas semanais existem (conteúdo, e-mail, mídia paga…) | blog, e-mail, LinkedIn | recomendado |
| `canais.crm` | onde as definições de lead, MQL e oportunidade são sustentadas, se forem | HubSpot; planilha; nenhum | recomendado |
| `dados.analytics`, `dados.metricas_norte` | evento que mede cada etapa do funil e a meta do painel | GA4; "oportunidades criadas por mês" | recomendado |
| `operacao.automacao` | o que automatiza (só leitura e preparo na rotina) | n8n, Make, Zapier | opcional |
| `operacao.aprovacao` | quem aprova SOP e processo antes de virar oficial | "gestor de marketing" | recomendado |
| `operacao.regras_do_projeto` | guardrails que o projeto já tem (ex.: publicação é do humano) | `regras.md` | opcional |
| `operacoes.local_dos_sops` | onde cada tipo de SOP é salvo (conteúdo, ferramenta, IA) | `docs/sops/` | recomendado |
| `operacoes.tamanho_da_equipe` | quantas pessoas ocupam os papéis; define o que é "reunião" e quem é o dono | "1 pessoa + assistente de IA" | recomendado |
| `operacoes.playbook_de_referencia` | playbook de outra empresa usado como modelo de especificidade (copia-se a estrutura, nunca os números) | playbook de Marketing Ops com SLA e operação de CRM | opcional |
| `operacoes.local_de_atas_e_pendencias` | onde ficam ata, pendências e painel | `gestao/` | recomendado |

## Sem o campo

- Sem `mercado.modelo`: pergunte se a venda é B2B (ciclo, comitê, MQL) ou B2C antes de definir Lead/MQL/Oportunidade.
- Sem `canais.crm`: as definições (Lead, MQL, oportunidade, ativo/churn) são **definições de intenção, ainda não instrumentadas**; marque assim e ligue cada uma ao evento que precisaria existir no analytics ou no data warehouse para medi-la (`dados-e-metricas`).
- Sem `operacoes.tamanho_da_equipe`: assuma operação de uma pessoa e diga: "reunião" vira revisão semanal do dono com o assistente; "dono" de tudo é o responsável do projeto até haver segunda pessoa.
- Sem `dados.metricas_norte`: a coluna Meta do painel sai `[PENDENTE DE CONFIRMAÇÃO]` e declarar a meta é a primeira pendência da rotina.
- Sem `operacoes.local_dos_sops`: proponha um lugar (por tipo: conteúdo/site, ferramentas junto do código, trabalho com IA) e pergunte.

## Como o projeto usa a skill

### Playbook de referência

Se o projeto tem um playbook de outra operação (por exemplo, de Marketing Ops de uma empresa B2B, com **SLA Marketing ↔ Vendas**: objetivo, stakeholders e responsabilidades, critério de qualificação, definição de Lead/MQL/oportunidade, transição de contato, rotação de SDR; e **operação no CRM**: formulários, fluxos, listas, e-mail, campanha, propriedades, dashboard), leia-o antes de escrever qualquer SOP novo: ele mostra o **nível de especificidade** que faz um documento ser seguido. Copie a estrutura, nunca os números nem os critérios: é de outra empresa e de outro contexto.

### Funil real

Desenhe o funil com o canal que de fato traz a maioria das pessoas (medido no analytics), não com o funil de manual. Se, por exemplo, a maior parte do tráfego orgânico entra por um tipo de página (ferramentas, blog, comparativos), qualquer desenho que ignore isso descreve outra empresa.

### Rotinas que já existem: integre, não duplique

| Rotina (exemplos) | Como entra na cadência |
| --- | --- |
| Cadência de leitura de métricas (semanal, mensal, trimestral) | vira a pauta de indicadores das camadas operacional e tática |
| Rotina operacional mínima da skill | é o conteúdo operacional; a referência de cadência dá dono, prazo e reincidência |
| Auditoria técnica ou de qualidade recorrente | no mesmo dia da revisão operacional, para não criar mais um compromisso |
| Relatório do período | a skill `relatorio-recorrente` produz o texto; esta skill desenha a rotina que o consome |

### Painel

Fonte dos números: as views, tabelas ou relatórios do projeto. Se não há painel servindo decisão semanal, uma planilha com meta e dono basta.

### Reincidência sem ata

Enquanto não houver ata, "vezes que voltou" conta os registros do mesmo problema no acervo do projeto (estado atual, decisões, fichas de produto). Pendência que aparece em três fontes vai para análise de causa. Declare essa adaptação na entrega.

### Onde registrar

- Ata, pendências e painel: `operacoes.local_de_atas_e_pendencias`.
- O que virar decisão do negócio: proposta ao responsável pelo projeto, que confirma.
- Tarefa, convite ou evento de agenda: só com pedido explícito (ação externa).
