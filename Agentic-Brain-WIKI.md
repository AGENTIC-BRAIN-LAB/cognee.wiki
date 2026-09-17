Agentic Brain WIKI 
Initially just few notes and pointers - detailed WIKI Soon 

- Cognee — open-source AI memory platform. https://github.com/topoteretes/cognee · Docs:
https://docs.cognee.ai/
[1] V. Markovic, L. Obradovic, L. Hajdu, J. Pavlovic. Optimizing the Interface Between Knowledge Graphs
and LLMs for Complex Reasoning. arXiv:2505.24478 (2025). https://arxiv.org/abs/2505.24478

- ZEP - ARXIV -- https://arxiv.org/abs/2501.13956
- ZEP -- Zep: A Temporal Knowledge Graph Architecture for Agent Memory
- ORIGINAL AUTHORS as below 
[Preston Rasmussen](https://arxiv.org/search/cs?searchtype=author&query=Rasmussen,+P), 
[Pavlo Paliychuk](https://arxiv.org/search/cs?searchtype=author&query=Paliychuk,+P), 
[Travis Beauvais](https://arxiv.org/search/cs?searchtype=author&query=Beauvais,+T), 
[Jack Ryan](https://arxiv.org/search/cs?searchtype=author&query=Ryan,+J), 
[Daniel Chalef](https://arxiv.org/search/cs?searchtype=author&query=Chalef,+D)

- We introduce Zep, a novel memory layer service for AI agents that outperforms the current state-of-the-art system, MemGPT, in the Deep Memory Retrieval (DMR) benchmark.   
 Additionally, Zep excels in more comprehensive and challenging evaluations than DMR that better reflect real-world enterprise use cases.     
While existing retrieval-augmented generation (RAG) frameworks for large language model (LLM)-based agents are limited to static document retrieval, enterprise applications demand dynamic knowledge integration from diverse sources including ongoing conversations and business data. Zep addresses this fundamental limitation through its core component Graphiti -- a temporally-aware knowledge graph engine that dynamically synthesizes both unstructured conversational data and structured business data while maintaining historical relationships. In the DMR


-  Y. Hu, Y. Wang, J. McAuley. Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions
(MemoryAgentBench). arXiv:2507.05257 (2025). https://arxiv.org/abs/2507.05257

```
Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions
[Yuanzhe Hu](https://arxiv.org/search/cs?searchtype=author&query=Hu,+Y), [Yu Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+Y), [Julian McAuley](https://arxiv.org/search/cs?searchtype=author&query=McAuley,+J)
Recent benchmarks for Large Language Model (LLM) agents primarily focus on evaluating reasoning, planning, and execution capabilities, while another critical component-memory, encompassing how agents memorize, update, and retrieve long-term information-is under-evaluated due to the lack of benchmarks. We term agents with memory mechanisms as memory agents. In this paper, based on classic theories from memory science and cognitive science, we identify four core competencies essential for memory agents: accurate retrieval, test-time learning, long-range understanding, and selective forgetting. Existing benchmarks either rely on limited context lengths or are tailored for static, long-context settings like book-based QA, which do not reflect the interactive, multi-turn nature of memory agents that incrementally accumulate information. Moreover, no existing benchmarks cover all four competencies. We introduce MemoryAgentBench, a new benchmark specifically designed for memory agents. Our benchmark transforms existing long-context datasets and incorporates newly constructed datasets into a multi-turn format, effectively simulating the incremental information processing characteristic of memory agents. By carefully selecting and curating datasets, our benchmark provides comprehensive coverage of the four core memory competencies outlined above, thereby offering a systematic and challenging testbed for assessing memory quality. We evaluate a diverse set of memory agents, ranging from simple context-based and retrieval-augmented generation (RAG) systems to advanced agents with external memory modules and tool integration. Empirical results reveal that current methods fall short of mastering all four competencies, underscoring the need for further research into comprehensive memory mechanisms for LLM agents.
```

-

-
