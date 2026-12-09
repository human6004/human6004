<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banners/source-graph-dark.svg">
  <img src="./assets/banners/source-graph-light.svg" width="100%" alt="Lê Trần Hiếu Nhân — Applied AI and knowledge graphs">
</picture>

I’m interested in how language models find evidence and cite their sources.

I study Software Engineering at Can Tho University (High-Quality Program, K49) and expect to graduate in 2027.

## Featured project

### LuậtGT-KAG

A Vietnamese road traffic law assistant that pairs answers with passages from legal texts.

> If a driver changes lanes without signaling, does the penalty include a license point deduction?

A passage about the duty to signal answers only part of that question. The assistant retrieves legal provisions from a knowledge graph. Its proposed V2 architecture uses LangGraph to look for the missing evidence before answering the second part.

[Project repository](https://github.com/human6004/luatgt-kag) · [Evaluation materials](https://github.com/human6004/luatgt-kag/tree/main/benchmark)

## Technical notes

- [Inside KAG](https://human6004.github.io/ben-trong-kag/) is an illustrated guide in Vietnamese to how OpenSPG KAG connects documents, graph nodes and source passages.
- In a [merged pull request](https://github.com/human6004/kag-legal-assistant/pull/1), I addressed a small but important detail in the legal document reader: a table cell containing `1.100` should still read `1.100` after conversion to Markdown.

## Tools I use

- **Languages** · Java and Python
- **Graph database** · Neo4j
- **Development environments** · Docker

I’m currently working with **LangGraph** and experimenting with model APIs and LLM agents.

<details>
<summary>What I’m learning</summary>

I’m exploring OpenAI’s Assistants API, GPT Nexus, LangChain, Prompt Flow, AutoGen and CrewAI.

</details>
