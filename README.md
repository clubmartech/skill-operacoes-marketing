# operacoes-marketing

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Dados e operação**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Operações de marketing: SOP e runbook que são seguidos (dono é papel, passo com resultado observável, "quando dá errado"), definições que travam a operação (lead, MQL, churn), funil vs jornada, priorizar com RICE/ICE, e a cadência que acompanha decisões (planejado × realizado, problema que volta vira análise de causa).

**Quando usar.** Use para "escreve o SOP", "documenta esse processo", "como priorizar", "o que é MQL aqui", "como eu acompanho isso", "o mesmo problema toda semana".

**Quando não usar.** NÃO use para sistema de documentação (`documentation-strategy`), roteamento de lead (`revops`), automatizar (`automacoes-integracoes`), métricas (`dados-e-metricas`) nem relatório do período (`relatorio-recorrente`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Descreva o processo como acontece hoje e quem o executa.
2. Peça o SOP ou a definição que falta (lead, MQL, churn, handoff) em linguagem natural.
3. Teste o SOP com alguém que não o escreveu e ajuste o que travar.

## Exemplo

**Pedido ao agente:**

> Uma distribuidora de materiais de construção no México perde leads entre marketing e vendas e quer um SOP de passagem de lead.

**O que você recebe:**

Definição de lead qualificado com critérios observáveis, SOP com dono por papel, passo a passo com resultado verificável, SLA de contato, seção 'quando dá errado' (lead duplicado, sem telefone, fora da região) e a métrica que mostra se a passagem está funcionando.

## O que vem no repositório

```
SKILL.md
references/
  cadencia-e-reincidencia.md
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `canais.crm` | ex.: HubSpot, Pipedrive, Salesforce, planilha |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `dados.metricas_norte` | 1 a 3 métricas que decidem |
| `operacao.automacao` | ex.: n8n, Make, Zapier |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `operacoes.local_dos_sops` | ver `references/contexto-do-projeto.md` da skill |
| `operacoes.tamanho_da_equipe` | ver `references/contexto-do-projeto.md` da skill |
| `operacoes.playbook_de_referencia` | ver `references/contexto-do-projeto.md` da skill |
| `operacoes.local_de_atas_e_pendencias` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-operacoes-marketing
cd skill-operacoes-marketing
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `operacoes-marketing` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`engenharia-de-loop`](https://github.com/clubmartech/skill-engenharia-de-loop)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`organizacao-do-acervo`](https://github.com/clubmartech/skill-organizacao-do-acervo)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`reavaliacao-da-restricao`](https://github.com/clubmartech/skill-reavaliacao-da-restricao)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`stack-martech`](https://github.com/clubmartech/skill-stack-martech)
- [`triagem-de-restricao`](https://github.com/clubmartech/skill-triagem-de-restricao)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
