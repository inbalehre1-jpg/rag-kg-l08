# RAG, Knowledge Graphs & Remote Agent Control (L08 Lab)

## Project Overview
This repository contains the complete implementation of the L08 lab comparing direct structured file querying against Knowledge Graph extraction (graphify), token cost analysis, browser-based Remote Control, and Peer-to-Peer multi-agent collaboration.

## Repository Structure
- kg-a/countries.xlsx & kg-a/graphify-out/ — Country populations dataset (4 named Excel tables) and its extracted Knowledge Graph (567 nodes, 1,257 edges).
- kg-b/nobel.xlsx & kg-b/graphify-out/ — Nobel laureates dataset (4 named Excel tables) and its extracted Knowledge Graph.
- measure.md — Context token usage measurements before and after querying (Step 9 vs. Step 10).
- 	okens.md — Token cost comparison and break-even analysis.
- combined-answer.md — Cross-domain calculation and peer-to-peer communication log (
obel-agent ↔ countries-agent).
- eflection.md — Engineering takeaways across RAG vs. KG, break-even thresholds, Remote Control, and multi-agent coordination.

---

## Key Checkpoints & Screenshots

### 1. Knowledge Graph Extraction & Interactive Visualization (graph.html)
We built two separate Knowledge Graphs using /graphify . in kg-a and kg-b. Inspecting graph.html confirmed entity extraction, community clustering (149 communities in kg-a), and cross-sheet edges linking countries to capitals, regions, and populations.

![Countries Knowledge Graph](graph-screenshot.png)

---

### 2. Token Measurement & Break-Even Analysis (measure.md & 	okens.md)
We queried both datasets for the **Top 5 countries by Nobel laureates per million inhabitants**, comparing direct Excel reads (Step 9) against Knowledge Graph traversal (Step 10):

| Measurement | Before | After | Difference |
|---|---|---|---|
| **9 — Direct Excel Read** | 33,900 | 42,100 | **8,200 tokens** |
| **10 — Knowledge Graphs** | 33,900 | 60,600 | **26,700 tokens** |

**Findings:** Both methods yielded identical results (Faroe Islands 17.98, Saint Lucia 10.86, Iceland 7.54, Sweden 3.20, Switzerland 2.94). However, because the corpus is small (~10k words total), loading the verbose GRAPH_REPORT.md files added ~20k tokens of overhead—making the KG query **3.3× more expensive** than direct Excel reads and resulting in no break-even point for small structured corpora.

---

### 3. Remote Control via Browser Relay (/remote-control)
We launched countries-agent inside kg-a and enabled /remote-control, connecting the local CLI session to claude.ai/code in Chrome. Prompts sent from the browser executed directly against the local filesystem while keeping all data on the local machine.

![Remote Control Session](remote-control-screenshot.png)

---

### 4. Peer-to-Peer Multi-Agent Collaboration (ListAgents & SendMessage)
Running countries-agent (in kg-a) and 
obel-agent (in kg-b) concurrently allowed 
obel-agent to discover its peer via ListAgents and request population figures for 13 countries via SendMessage. Each agent kept its context window focused strictly on its own domain, and 
obel-agent combined both outputs into combined-answer.md.
