# Token cost: direct Excel read vs. knowledge graph

Question: *Which 5 countries have the most Nobel laureates per million inhabitants?*

## 1. Exact same answers check

| # | Step 9 (direct Excel read) | Step 10 (via graphs) | Match |
|---|---|---|---|
| 1 | Faroe Islands (17.98) | Faroe Islands (17.98) | ✅ |
| 2 | Saint Lucia (10.86) | Saint Lucia (10.86) | ✅ |
| 3 | Iceland (7.54) | Iceland (7.54) | ✅ |
| 4 | Sweden (3.20) | Sweden (3.20) | ✅ |
| 5 | Switzerland (2.94) | Switzerland (2.94) | ✅ |

**Status: CONFIRMED.** Both steps returned the exact same top 5, in the same order,
with the same values. The step 9 result was supplied by the user. The step 10 result
was computed from kg-a (population) and kg-b (`laureate_count`) by joining
countries by name.

## 2. Cost comparison

| Item | Tokens | Source / note |
|---|---|---|
| Graph build: kg-a | 0 recorded (2 runs: 2026-12-11, 2026-12-12) | `kg-a/graphify-out/cost.json` |
| Graph build: kg-b | 0 recorded (1 run: 2026-12-11) | `kg-b/graphify-out/cost.json` |
| Direct Excel query (step 9 difference) | 8,200 | `measure.md`: 33,900 → 42,100 |
| Knowledge graph query (step 10 difference) | 26,700 | `measure.md`: 33,900 → 60,600 |
| Tokens saved per question (step 9 − step 10) | 8,200 − 26,700 = **−18,500** | negative: the graph cost more |

**About the build cost:** `cost.json` shows 0 input and 0 output tokens for every
run. The graphs were built with the graphify CLI skill, which does not log the
model tokens it uses. Those tokens were counted in the Claude Code session
that ran the build, not here. So 0 means the cost was not measured, not that the
build was free. No build time was recorded either; only run timestamps are logged.

## 3. Break-even

Break-even = build cost ÷ tokens saved per question.

- The recorded build cost is 0, but that is only because it wasn't logged.
- The tokens saved per question are **−18,500**: each graph query costs 18,500
  tokens *more* than reading the Excel files directly.

**So the graph never pays back for this kind of question.** Each graph query cost
about 3.3× more than the direct read (26,700 vs. 8,200), on top of any build cost.
More questions only make the gap bigger (about −18,500 tokens per question).

Why the graph cost more:
- The data is small. The graph reports themselves say: "Corpus is ~5,967 words
  (kg-a) and ~4,324 words (kg-b), fits in a single context window. You may not
  need a graph."
- The two `GRAPH_REPORT.md` files were long (about 20k tokens), mostly lists of
  communities that don't help with a numeric question.
- The answer still needed a script over `graph.json` to join population with
  laureate counts. That is the same work as reading the Excel files, plus overhead.

A graph only reaches break-even when its per-question cost is lower than reading
the raw files. That happens with a large corpus that doesn't fit in context, or with
questions about relationships or paths, where the graph lets you skip most of the
source. If that were the case and B = the logged build tokens, then break-even
= B ÷ (direct cost − graph cost) questions.
