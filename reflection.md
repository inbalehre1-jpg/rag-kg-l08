# Lab Reflection: RAG, Knowledge Graphs and Collaborating Agents

## 1. RAG vs. Knowledge Graphs

**When a knowledge graph helps:**
- **Multi-hop questions.** Some questions follow a chain, such as "laureates → country → category → year". A graph stores those links as edges, so you follow them instead of hoping that one retrieved chunk holds the whole chain.
- **Large unstructured text.** Prose, papers, notes and code hide entities and links. Pulling them out once into nodes, edges and communities ("god nodes", bridges) gives a map that chunk-based RAG does not.
- **Asking the same corpus many times.** You pay for extraction once, and every later query runs against the small, organized graph.

**When direct queries or standard RAG are cheaper:**
- **Small structured tables.** `nobel.xlsx` and `countries.xlsx` already had rows and columns. The ByCountry sheet answers "how many laureates per country" directly. Rebuilding it as 450 nodes and 1,108 edges added no information.
- **Numbers and aggregates.** Counts, sums, ratios and rankings belong in a table or a script. Per-million rates are division, not graph traversal.
- **Our token comparison:** the graph route cost about **26,700 tokens** and the direct route about **8,200**, roughly 3.3 times as much for the same answer.

**Rule of thumb:** use a direct query when the data is structured and the question is a calculation. Use RAG for lookups in text. Use a knowledge graph when the question depends on relationships across a large, messy corpus.

## 2. Break-Even Point

**Why we did not reach it:**
- Our corpus was **about 10k words in total**; the Nobel workbook alone was about 4.3k words. Graphify's own report said it "fits in a single context window. You may not need a graph."
- At that size the model can read the whole source for each query. Extraction, plus reading the graph report and graph files, cost more than just reading the tables.
- We asked only a few questions. The upfront cost was spread over almost nothing, so each query stayed expensive.

**What would justify a graph:**
- **Scale:** a corpus far larger than a context window, such as hundreds of thousands to millions of tokens across many documents, where reading everything per query is not possible and naive chunk retrieval misses connections.
- **Query pattern:** many repeated questions over the same data, especially multi-hop or "how is X related to Y" questions.
- **Stability:** a corpus that changes slowly, so the extraction does not have to be redone often.
- **Rough math:** break-even comes once (number of queries) × (tokens saved per query) is larger than the extraction cost. With a 3× penalty per query and a small corpus, we were on the wrong side of that line.

## 3. Remote Control

- The Claude Code CLI keeps running on the **local machine**. Remote Control (`/remote-control`) links that session to **claude.ai/code**, so you can watch and steer it from a browser or phone.
- The browser is only a **relay and view**. Prompts typed there go to the local session, and its output streams back.
- **Execution stays local.** Tool calls, shell commands, file reads and writes, and the project's permission rules all run on the user's computer. The repository is not uploaded or copied to a cloud workspace.
- One caveat: the conversation, including any file content the agent reads into it, still passes through Anthropic's service, as in any Claude session. "Local" means the files and execution, not that nothing leaves the machine.
- In this lab Remote Control was **off** in the nobel-agent session. ListAgents said so and listed only the local peer. Turning it on would also let ListAgents show the account's sessions on other machines and in the cloud.

## 4. Peer-to-Peer Agent Collaboration

- **Split by domain:** `countries-agent` owned kg-a (country populations) and `nobel-agent` owned kg-b (laureate counts). Each agent loaded only its own graph and files.
- **Finding peers:** `ListAgents` showed which sessions were running on the machine, with names that work as addresses (`countries-agent`).
- **Messaging:** nobel-agent used `SendMessage` to send one clear, self-contained request: 13 countries, one line each, flag anything missing. countries-agent replied with the values, dates and source sheet. An optional `notify_when_idle` subscription replaced polling.
- **Separate context windows:** neither agent had to read the other's graph. Only the small result crossed over, 13 population figures, so each context stayed small and on topic.
- **Clear ownership:** each number traces back to the agent and source that produced it. The communication log in `combined-answer.md` records the full exchange.
- **Limits learned:**
  - Peer messages come from another session, not from the user, so they are treated as teammate requests within each session's own permissions. A peer cannot grant extra permissions.
  - Units and definitions must match across domains, for example Denmark's population without the Faroe Islands versus the Faroe Islands listed as a separate laureate country.
- **Result:** the top 5 by laureates per million were Faroe Islands (17.98), Saint Lucia (10.86), Iceland (7.54), Sweden (3.20) and Switzerland (2.94). Neither agent could have produced that answer alone.
