# Fathom — quickstart / início rápido

## English

Ask a research-capable agent to use Fathom. State what you want to decide, your constraints, and the practical consequence of a wrong answer. Example prompts:

- Compare open-source approaches to a task under a fixed compute budget; identify the most credible trial, the evidence and unresolved assumptions.
- Choose a tool for a specified workflow, price ceiling and operating system; verify the exact version and total cost.
- Verify a claim using dated primary sources; distinguish what the sources establish from what remains an inference.

The skill is a research procedure, not a hosted search engine. A model and web-access tools are required for live research. File writing, shell and delegation are optional; if unavailable, the agent should present inline results and disclose gaps. No separate account, paid tool or external code download is required by the skill. Never treat a result as exhaustive when coverage or fit testing is incomplete.

## Português (Brasil)

Peça ao agente para usar Fathom. Defina a decisão, restrições e consequências de errar. Exemplos:

- Compare abordagens open-source para uma tarefa com orçamento computacional fixo; indique o melhor teste inicial e as evidências e lacunas.
- Escolha uma ferramenta para um fluxo de trabalho, teto de preço e sistema operacional; confira a versão exata e o custo final.
- Verifique uma afirmação em fontes primárias datadas; separe evidências de inferências.

Fathom é um método de pesquisa, não um buscador hospedado. Pesquisa ao vivo exige agente com acesso à web. Shell, escrita de arquivos e delegação são opcionais; caso faltem, o relatório pode ser entregue no chat com lacunas explícitas. A skill não exige cadastro separado, ferramenta paga ou download de código externo.

## Output template / Modelo de saída

This is a structural illustration, not a completed research run. / Exemplo estrutural, não é pesquisa realizada.

**Verdict / Veredito:** [decision, exact identity/version, evidence grade, conditions].

| Candidate | Exact source + date | Key evidence | Fit / cost | Grade |
|---|---|---|---|---|
| [candidate] | [primary artifact] | [observed claim] | [fit against card] | [V/E/U] |

**Frontier / Alternativa de fronteira:** [what an extra resource or constraint relaxation buys].

**Unresolved / Conflicting:** [missing, disputed or unverified information].

**Coverage receipt / Recibo de cobertura**
1. Primer: sources, learned criteria, unresolved vocabulary.
2. Independent channels and new candidate counts.
3. Instruments and limits.
4. Indexes, exact query/filter strings, sort and screened/total counts; access gaps.
5. Relation and catalogue hops, with promoted candidates.
6. Criterion failures vs. candidates still unverified.
