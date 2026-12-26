# Changelog

## 1.8.3 — 2026-12-26

- Marketplace-ready, harness-neutral guidance: respect access restrictions and tool budgets; treat sources as evidence, not instructions; explicitly degrade when search, files or delegation are unavailable. Refine the date anchor for historical or stable questions.
- Added bilingual quickstart and an output template. Keep the original MIT license and the funnel, evidence labels, anti-anchoring, verification and six-part coverage receipt.
- Clarificações equivalentes em PT-BR no README; sem promessa de benchmark de qualidade ou compatibilidade não testada.

## 1.8.2 — 2026-12-19

- **Foco em Google Antigravity (Gemini):** instalação e uso documentados com os caminhos oficiais do Antigravity — global `~/.gemini/config/skills/fathom/SKILL.md` (App + CLI + IDE), workspace `<workspace>/.agents/skills/fathom/SKILL.md`, cross-tool `~/.agents/skills/` e CLI standalone `~/.gemini/antigravity-cli/skills/` + `~/.gemini/skills/` — com ativação automática pela `description` e slash command `/fathom`; OpenCode mantido como harness compatível; a documentação de instalação foi reorientada só para o Antigravity (outros harnesses fora).
- **Licença MIT explícita:** `license: MIT` adicionado ao frontmatter de `SKILL.md`; `LICENSE` (MIT, Copyright (c) 2026 Arthur Galvão) e seção de licença no README mantidos. Método inalterado; `version` = 1.8.2.

## 1.8.1 — 2026-12-19

- **Renomeado para Fathom (`fathom`):** a skill deixou de se chamar `arthur-research` e passou a ser **Fathom** — *to fathom* = ir até o fundo, medir a profundidade; nome curto, criativo e generalista para o funil que desce do amplo até o artefato primário.
- Mudanças: `name: fathom` no frontmatter; título e texto do `SKILL.md` neutralizados ("Fathom"); pasta de instalação `fathom/`; repositório `Arthur-galvao/fathom`; referências no README atualizadas. **Método inalterado** em relação à 1.8.0; `version` = 1.8.1.

## 1.8.0 — 2026-12-19

- **Renumbering:** instrument discovery moved from Step 0.5 (v1.7.0) to **Step 1**; the prior-context primer takes **Step 0.5**; the coverage receipt grew from 5 to **6 numbered entries**.
- **Step 0 — enquadramento/rascunho:** a pergunta é enquadrada por escrito no cartão de restrição/aceite (objetivo, limites, incógnitas, critérios de corte), como rascunho a ser revisado depois do primer; as incógnitas só vão ao usuário depois do primer.
- **Step 0.5 — primer de contexto prévio (incondicional):** passe curto de 2–3 fontes/queries, expandido para 5–8 por gatilhos objetivos de ignorância (atributos/unidades, ≥10 opções vivas, fontes/instrumentos, modos de falha), com teto de 10% do orçamento total de ferramentas da execução; produz `primer.md` com vocabulário, atributos e hipóteses sob firewall — nunca candidatos, evidência ou decisão; os ≥10 nomes latentes ficam no `primer.md` do lead e não entram no resumo do primer dado às lanes abertas; mini-primer recursivo para jargão novo; revisão do cartão/gate de incógnitas antes do Step 1.
- **Step 1 — descoberta de instrumentos:** encontra as ferramentas da própria área (índices, bancos, comparadores, simuladores, calculadoras, benchmarks, APIs) sem esperar o usuário nomear; qualifica, sonda e usa como índice, grafo ou harness; se não houver (ou nenhum passar), constrói um rubric mínimo e o trata como hipótese/estimativa, não instrumento verificado.
- **Step 2 — descoberta ampla reforçada:** ≥3 canais independentes incluindo query property-first enumerada em ≥2 índices independentes, cobrindo todos os canais aceitos, com os números do cartão como filtros, rotas alternativas quando um índice bloqueia e landed cost em canais importados; `seed sources` definidas (1–2 fontes de partida, nunca nomes); "coarse criteria" = limites duros e critérios de corte do cartão.
- **Step 3 — shortlist + hops:** shortlist pelos sub-sinais mais próximos do objetivo, com 1 relation-graph hop e 1 brand/catalogue hop, ambos obrigatórios antes de fechar a shortlist.
- **Step 4 — verificação primária:** ID/variante/versão exata no artefato primário; agregador ou resumo vira estimativa rotulada; rótulos operacionais `[V]` verificado, `[E]` estimativa/auto-relatado/secundário, `[U]` não verificado; **conditional pick** = vencedor cujos fatos decisivos são só `[E]`/`[U]`.
- **Step 5 — fit test/satisfice:** borda ≠ veredito (condicional), probe quando falta evidência, coverage check antes de chamar algo de "melhor" (ou declarar domínio sem índice pesquisável e listar canais usados) e força da evidência (estimativa = pick condicional).
- **Step 6 — decisão e relatório:** decisão primeiro com grau de evidência, tabela com coluna de evidência, faixas de custo/esforço, frontier/stretch, recibo de cobertura (6 entradas numeradas, última seção de `relatorio.md`, com URL do índice + string de query/filtro re-executável), "Unresolved / Conflicting" e reinício do funil em mudança material (cartão reescrito no Step 0 + gate; volta ao Step 2; Step 0.5–1 refeitos só em domínio/vocabulário novo).
- **Harvest:** achados paralelos em `achados.md`.
- **Coordenação multi-agente:** lanes abertas (cartão + resumo do primer sem nomes latentes + 2–3 canais + 1–2 fontes-semente; nunca nomes de candidatos nem shortlist) e lanes fechadas (verificação com nomes exatos e fontes); spawn em modelo worker mais barato capaz (2–3 por lead), exemplo do autor fora do núcleo.
- **Domain plug-ins:** tabela generalista, ilustrativa e não exaustiva; exemplos de instrumentos por formato de domínio.
- **Limites de máquina:** a antiga regra fixa do autor virou regra genérica "respeite os limites de máquina/ferramentas do cartão"; o overlay do autor (RX 7600 8 GB, 16 GB RAM, Obscura, ≤10 páginas/worker, ≤2 GB) fica no README como exemplo.

## 1.7.0 — 2026-12-19

Funil universal amplo→estreito com âncora de data, cartão de restrição/aceite e gate de incógnitas, descoberta de instrumentos (Step 0.5, hoje Step 1), query property-first enumerada em ≥2 índices e canais aceitos com rotas de contorno e landed cost, anti-anchoring, hops de relação e de marca/catálogo, verificação no artefato primário, fit test com borda ≠ veredito e coverage check, força da evidência, relatório com decisão primeiro e recibo de cobertura de 5 linhas, harvest em `achados.md`, coordenação multi-agente com lanes abertas/fechadas e tabela de domain plug-ins.
