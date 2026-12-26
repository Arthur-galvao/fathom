# fathom

## In English

`fathom` is a universal, generalist research skill for coding agents — built for **Google Antigravity (Gemini)** as its primary harness, and compatible with any harness that loads folders containing a `SKILL.md` (for example OpenCode). Version 1.8.3 runs a broad-to-narrow funnel — frame the question, prime context behind a firewall, discover the domain's instruments, nominate broadly, shortlist with relation and catalogue hops, verify at primary artifacts, fit-test/satisfice, decide and report — for any topic: products, models, papers, facts, concepts, designs. It answers with a decision first, evidence strength matched to the claim, and a coverage receipt — not a listicle.

### Quick start (English)

- Ask your agent a decision-oriented research question with constraints: “Compare approaches to X under budget Y; identify the best fit and show the evidence.”
- Expect a decision, exact source references, evidence labels, alternatives, uncertainty, and a six-part coverage receipt.
- Requires a research-capable agent with web search and page reading. Shell, files, and optional delegation improve depth; where they are not available the output is inline and explicitly limited.
- Fathom never requires paid tools, account credentials, or a separate service. It respects access restrictions and will not claim verification if a source is unavailable.
- See [QUICKSTART.md](QUICKSTART.md) for bilingual prompts and an output template.

## O que é

`fathom` (v1.8.3) é uma skill de pesquisa universal e generalista para agentes de código que suportam skills em pasta com `SKILL.md` — alvo principal: **Google Antigravity (Gemini)**; também funciona em qualquer harness compatível (ex.: OpenCode). O nome vem de *to fathom* — ir até o fundo, medir a profundidade: o método desce do amplo até o artefato primário. É um funil do amplo para o estreito — enquadra a pergunta, prepara contexto sob firewall, descobre os instrumentos que a própria área já tem, nomeia candidatos por vários canais independentes, faz shortlist com hops de relação e de catálogo, verifica no artefato primário, testa o fit e só então decide — e serve para qualquer tema: produtos e serviços, modelos e arquiteturas, papers e ideias, fatos e estatísticas, conceitos e teorias, designs e estratégias. Não é específico de nenhum domínio e não substitui julgamento: entrega um processo verificável para o agente pesquisar, comparar e recomendar com honestidade sobre o que é fato, o que é estimativa e o que ficou sem cobertura.

## O problema

Agentes de código pesquisam mal de formas previsíveis:

- Respondem com listicle e achismo em vez de uma decisão com condição de vitória.
- Ancoram nos próprios nomes: a "busca" só confirma os candidatos que o modelo já conhecia.
- Tratam estimativa, snippet ou agregador como fato verificado.
- Ignoram canais de acesso aceitos pelo usuário (por exemplo, importação ou um segundo índice) e comparam preço de vitrine em vez de custo final.
- Deixam uma heurística de fit decidir sozinha, cortando quem errou a borda por pouco e escondendo que o teste foi sintético.
- Escondem lacunas de cobertura: dizem "melhor" sem varrer os índices, sem tentar rota alternativa em site bloqueado e sem checar saturação de canais.

O `fathom` existe para fechar essas portas: o funil nomeia, o artefato primário verifica, o teste de fit decide, e o relatório mostra o que foi coberto e o que ficou de fora.

## O funil (v1.8.3)

| Etapa | O que faz, em uma linha |
|---|---|
| Step 0 — Enquadramento | Escreve o cartão de restrição/aceite em rascunho: pergunta e objetivo, limites e faixas, até 3 incógnitas que mudam a decisão, forma de "bom vs. ruim" e critérios de corte; as incógnitas só vão ao usuário depois do primer. |
| Step 0.5 — Primer de contexto prévio | Incondicional: passe curto de 2–3 fontes/queries, expandido para 5–8 por gatilhos objetivos de ignorância (alvo de 10% do orçamento total de ferramentas); entrega vocabulário, atributos e hipóteses sob firewall (nunca candidatos nem evidência; os ≥10 nomes latentes ficam só no `primer.md` do lead); revisa o cartão, faz o gate de incógnitas e libera o Step 1. |
| Step 1 — Descoberta de instrumentos | Encontra as ferramentas da própria área (índices, bancos, comparadores, simuladores, calculadoras, benchmarks, APIs) sem esperar o usuário nomear; qualifica, sonda uma vez e usa como índice, grafo ou harness. |
| Step 2 — Descoberta ampla | Nomeia ≥10 candidatos por ≥3 canais independentes, com query property-first enumerada (números do cartão como filtros) em ≥2 índices independentes cobrindo todo canal aceito — ou, em domínio sem índice pesquisável, declara isso e lista os canais usados —, fontes públicas alternativas permitidas, sem contornar restrições e landed cost em canais importados; anti-anchoring. |
| Step 3 — Shortlist + hops | Top 3–5 pelos sub-sinais mais próximos do objetivo, com 1 hop no grafo de relações e 1 hop no catálogo/marca (ambos obrigatórios antes de fechar a shortlist); o resto vai para o descarte com motivo em uma linha. |
| Step 4 — Verificação primária | Abre o artefato primário de cada finalista e confirma ID exato (variante, versão, revisão, definição); página oficial = `[V]` verificado, agregador ou resumo = `[E]` estimativa rotulada, não verificado = `[U]`; separa evidência de inferência. |
| Step 5 — Fit test e satisfice | Menor teste ou probe real contra o caso de uso, usando os instrumentos descobertos como harness; borda ≠ veredito (condicional); sem evidência, probe; coverage check antes de chamar algo de "melhor"; força da evidência define o veredito (estimativa = pick condicional). |
| Step 6 — Decisão e relatório | Decisão primeiro em uma frase (pick, ID exato, grau de evidência `[V]`/`[E]`/`[U]`, condição); tabela com coluna de evidência; faixas de custo/esforço; frontier/stretch; recibo de cobertura (6 entradas numeradas; última seção do relatório); Unresolved/Conflicting; reinício em mudança material (cartão reescrito + gate, volta ao Step 2). |
| Harvest (`achados.md`) | Guarda descobertas paralelas úteis (fora do relatório principal) em ~10 linhas padronizadas; captura e não persegue. |
| Coordenação multi-agente | Decompõe em 3–5 subquestões com lanes abertas (cartão + resumo do primer sem os nomes latentes + 2–3 canais + 1–2 fontes-semente; nunca nomes de candidatos nem shortlist) e lanes fechadas (verificação de nomes e fontes exatas). |

## Leis do método

- **Âncora de data.** Hoje primeiro; checar lançamentos e mudanças dos últimos 30–90 dias; nomear data e versão ao recomendar; recomendação velha significa refazer em domínios que mudam rapidamente, não é rodapé.
- **Artefato primário.** Papers completos, textos originais, provas, docs oficiais, código, configs, filings, dados e medidas diretas; a camada ampla só nomeia.
- **Ignorância assumida + primer com firewall.** O primer de contexto prévio é incondicional (nunca zero): passe curto de 2–3 fontes/queries; qualquer gatilho objetivo de ignorância (não conseguir escrever de memória os 4–6 atributos com unidades, ≥10 opções/abordagens vivas, as fontes/instrumentos e os modos de falha/armadilhas) expande para 5–8 fontes/queries, com alvo de 10% do orçamento total de ferramentas da execução (lead + workers). Gera `primer.md` e dá vocabulário, atributos e hipóteses sob firewall: seus rankings, listas de "melhores" e recomendações não são candidatos nem evidência e nunca decidem; os ≥10 nomes latentes ficam no `primer.md` como vocabulário de busca do lead e não entram no resumo do primer compartilhado com lanes abertas. Atributos vêm de como especialistas avaliam, não do marketing do fabricante. Termo ou jargão desconhecido no meio da busca dispara um mini-primer.
- **Property-first enumerada.** Números e atributos do cartão aplicados como filtros no índice (não como palavras de busca), em ≥2 índices independentes, ≥10 resultados + total, cobrindo todo canal aceito; se o índice estiver indisponível, respeitar restrições e buscar fontes públicas alternativas permitidas (catálogo oficial ou agregador com IDs); registrar a cobertura realmente obtida; se o domínio não tem índice/catálogo pesquisável, a enumeração não se aplica e o relatório declara isso.
- **Landed cost.** Em canal importado ou transfronteiriço, comparar custo final (preço + frete + tributos vigentes, de fonte oficial datada) convertido para a moeda do usuário, não o preço de vitrine.
- **Anti-anchoring.** Seus nomes não são o universo de candidatos; briefing de descoberta recebe cartão + resumo do primer + 2–3 canais + 1–2 fontes-semente (registro, survey/banco ou catálogo oficial — nunca nomes), nunca lista de nomes; quem passa no critério grosseiro (= limites duros e critérios de corte do cartão) entra mesmo sendo desconhecido.
- **1 relation hop + 1 brand hop.** Um hop no grafo de relações da área (alternativas, citações, dependentes, "comparado com") e um hop no catálogo/marca dos grupos já encontrados, ambos obrigatórios antes de fechar a shortlist; só sobe quem rivaliza ou supera.
- **ID exato + rótulos de evidência.** Identificador preciso — versão, variante, revisão, commit, ID de modelo/artefato ou definição precisa — nunca nome de família; o relatório rotula `[V]` (verificado no artefato primário, com data), `[E]` (estimativa, auto-relatado ou resumo secundário, com data) e `[U]` (não verificado); número só visto em agregador ou resumo é `[E]`.
- **Borda ≠ veredito.** Quem erra a borda por pouco é condicional, não cortado; critério sintético em empate também é condicional, e só um teste real decide.
- **Força da evidência.** Pick fechado exige `[V]` nos fatos que decidem; se os fatos-chave são só `[E]` ou `[U]`, o resultado é **pick condicional** e diz o nome do melhor verificado.
- **Probe e coverage check.** Sem evidência, rodar o menor probe real; só chamar de "melhor" após: enumeração property-first em ≥2 índices cobrindo todo canal aceito (ou, em domínio sem índice pesquisável, declarar isso e listar os canais usados), fontes públicas alternativas permitidas verificadas onde o acesso falhou, relation hop **e** brand hop feitos, saturação e ao menos um canal não-autoridade (query property-first **ou** evidência de praticantes) — senão é "melhor encontrado até agora"; falha de cobertura não é opção rejeitada.
- **Decisão primeiro + frontier.** Decisão em uma frase antes da tabela; faixas de vencedor por custo/esforço; frontier/stretch fora da faixa reportada com o delta que compra.
- **Recibo de cobertura.** Seis entradas numeradas (uma por linha; quebre linha se precisar; última seção do `relatorio.md`): (1) primer (gatilhos que dispararam, fontes usadas, atributos/vocabulário extraídos, o que ficou desconhecido); (2) canais usados e quantos candidatos novos cada um nomeou; (3) instrumentos encontrados e uso (índice/grafo/harness) com limites; (4) queries property-first por índice/canal — URL do índice + string exata de query/filtro (re-executável), ordenação, N/total, rota, resultados nomeados; base de landed cost (fonte + data) em importação; (5) hops de relação e catálogo/marca (sementes → vizinhos promovidos); (6) excluídos por ficarem sem verificação vs. por reprovarem critérios.
- **Reinício em mudança material.** Mudou restrição, orçamento, critério ou objetivo? Reescreve o cartão no Step 0, passa pela revisão do cartão/gate de incógnitas e reinicia no Step 2 sob o novo cartão; se a mudança caiu em domínio ou vocabulário desconhecido, refaça antes o Step 0.5–1. Os candidatos antigos viram apenas sementes.

## Instalação

A skill é uma pasta com `SKILL.md` dentro do diretório de skills do harness. O alvo principal é o **Google Antigravity (Gemini)** — App, CLI e IDE —, que carrega a skill automaticamente pela `description` do frontmatter ou pelo slash command `/fathom`.

### Google Antigravity (Gemini)

Locais que o Antigravity lê (documentação oficial, verificada em 2026-12):

- **Global (App + CLI + IDE):** `~/.gemini/config/skills/fathom/SKILL.md`
  - Windows: `C:\Users\<você>\.gemini\config\skills\fathom\SKILL.md`
- **Por workspace/projeto (commite no repo):** `<workspace>/.agents/skills/fathom/SKILL.md`
- **Cross-tool global (também lido pelo Antigravity):** `~/.agents/skills/fathom/SKILL.md`
- **Antigravity CLI (standalone):** além dos acima, lê `~/.gemini/antigravity-cli/skills/fathom/SKILL.md` e `~/.gemini/skills/fathom/SKILL.md` (o App não lê esses dois)

Instalação global (Linux/macOS):

```bash
git clone https://github.com/Arthur-galvao/fathom.git
mkdir -p ~/.gemini/config/skills/fathom
cp fathom/SKILL.md ~/.gemini/config/skills/fathom/SKILL.md
```

Instalação global (Windows/PowerShell):

```powershell
git clone https://github.com/Arthur-galvao/fathom.git
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills\fathom" | Out-Null
Copy-Item fathom\SKILL.md "$HOME\.gemini\config\skills\fathom\SKILL.md"
```

Ou copie só o `SKILL.md` para a pasta de destino (os demais arquivos do repo são documentação). No Antigravity, se adicionar a skill com o CLI aberto, rode `/skills reload`; no App/IDE ela aparece em **Customizations › Skills**.

### Outros harnesses compatíveis (Agent Skills / `SKILL.md`)

- **OpenCode:** `~/.config/opencode/skills/fathom/SKILL.md` (Windows: `C:\Users\<você>\.config\opencode\skills\fathom\SKILL.md`).
- Qualquer harness que leia o padrão aberto Agent Skills (pasta com `SKILL.md`) usa o mesmo arquivo.

## Como usar

Exemplos de perguntas (genéricas, de qualquer área):

- "Qual é a melhor opção de X para o meu caso, dentro do orçamento Y e da restrição Z?"
- "Quais abordagens existem para resolver W e qual eu deveria adotar dadas estas condições?"
- "Confirme o fato/número F, com data e fonte primária."
- "Compare os modelos/arquiteturas dessa categoria para o meu uso no meu hardware."
- "Que estratégia reduz o custo de T sem passar do limite L?"
- "Qual é o estado da arte em D nos últimos 90 dias?"

No **Antigravity**, a skill é ativada sozinha pela `description` quando a pergunta combina — ou explicitamente com `/fathom` no prompt; no CLI, `/skills reload` atualiza a lista de skills sem reiniciar a sessão.

O que esperar da saída:

- Uma linha de decisão: pick, identificador/versão exata, grau de evidência (`[V]` verificado, `[E]` estimativa, `[U]` não verificado; estimativa nos fatos que decidem = pick condicional) e a condição em que ele ganha.
- Tabela de comparação com data, propriedades-chave, veredito de fit contra o cartão, coluna de evidência e custo/esforço.
- Vencedores por faixa de custo/esforço (entrada, ponto ideal, premium) quando a resposta envolve trade-off, e uma opção frontier/stretch com o delta que ela compra.
- Recibo de cobertura (6 entradas numeradas, com URL/query re-executável por índice/canal) e uma seção "Unresolved / Conflicting" com divergências, lacunas e o que ficou sem verificação.
- Em execuções com escrita em disco, `relatorio.md` (o relatório), `primer.md` (quando o primer de contexto é aberto em arquivo) e `achados.md` (descobertas paralelas), conforme os deliverables da skill.

O resultado depende do modelo: a skill organiza o processo, os critérios e o formato da evidência, mas a qualidade do julgamento, os priors de domínio, a leitura crítica das fontes e a disposição de chamar de "condicional" o que não foi verificado vêm do agente que a executa e das ferramentas que o harness oferece.

## Compatibilidade e limites

- Funciona com as ferramentas usuais de harness: busca na web, fetch de páginas e shell/arquivos. Sem fetch ou sem shell, partes do funil (verificação primária, probes, leitura de documentos) degradam; a skill deve declarar a cobertura reduzida em vez de fingir que verificou.
- Os limites de máquina/ferramentas vêm do seu cartão (Regra 3 do `SKILL.md`): o overlay local onde a skill nasceu — GPU de 8 GB como a RX 7600 + 16 GB de RAM, navegador via Obscura, ≤10 páginas por worker, nada que exija inferência local, treino, instalação pesada ou download acima de 2 GB, sem API paga sem aprovação — é só um exemplo de preenchimento; troque pelos limites do seu ambiente no Step 0. O modelo de worker do autor (até 2–3 workers baratos/free por lead, ex.: `subq-savant-1.4-free`) também é exemplo: use o worker mais barato capaz que o seu harness oferecer.
- Não substitui teste empírico real: heurísticas de fit sintéticas, notas de agregadores e estimativas são marcadas como condicionais; quando só um teste real resolver, o relatório diz isso.
- Acesso a índices, páginas e dados pode falhar, mudar ou exigir login; a skill consulta alternativas públicas permitidas e registra o que ficou sem cobertura em vez de esconder a lacuna.
- Datas, preços, licenças e disponibilidade mudam; verifique no momento do uso e desconfie de recomendação sem data.
- A skill não tem afiliação com nenhum fornecedor, índice ou modelo citado em exemplos de domínio.

## Arquivos

- `SKILL.md` — a skill em si: frontmatter YAML (`name`, `description`, `license: MIT`, `metadata`) e o método completo para o agente.
- `README.md` — este arquivo.
- `LICENSE` — licença MIT.
- `CHANGELOG.md` — histórico de versões.

Artefatos gerados durante uma pesquisa (`relatorio.md`, `primer.md` quando abertos em arquivo, `achados.md`) ficam no diretório de trabalho, não nesta pasta.

## Licença

MIT — Copyright (c) 2026 Arthur Galvão. Veja [`LICENSE`](LICENSE).

## Contribuições

Sugestões e correções são bem-vindas. Abra uma issue descrevendo o problema e, de preferência, uma pergunta de exemplo que o método responde mal hoje. Pull requests devem manter o `SKILL.md` autocontido em inglês, conciso (perto do tamanho atual, ~145 linhas), com `description` ≤1024 caracteres, e sem tornar o núcleo específico de um domínio — exemplos e fontes de um domínio vão para os domain plug-ins, não para as regras universais.

## Créditos

Método e implementação por Arthur Galvão ([`Arthur-galvao`](https://github.com/Arthur-galvao)).
