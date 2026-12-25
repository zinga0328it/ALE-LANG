# ALE-LANG v0.4 — Mobile agent interface

Agreed research direction, 25 December 2026.

The developer can use a smartphone and a personal AI agent as the control interface for distributed computing infrastructure, without needing a desktop workstation for routine orchestration.

Architecture: smartphone → ALE-HUMAN virtual keyboard → personal agent (Lia) → ALE-NET / MCP → authorized swarm nodes (ALE, RAGNO, ZINGA).

Embed a symbolic keyboard directly in the agentic social web interface rather than building a native Android keyboard. Support mathematical symbols, agent names, resource names, indentation, editing and explicit submission. Natural language remains available for conversation, literature, art, entertainment and open-ended collaboration. Formal notation targets precise operational instructions.

Example:
```
→ZINGA
  ?CPU
  ?RAM
  ?NET
  ε →RAGNO
```
Proposed meaning: query ZINGA resources and notify RAGNO on error. Error semantics remain to be formalized.

Personal agent parses and validates instructions, resolves authorized capabilities, delegates tasks, and returns verifiable results. Routine authorized read-only checks should avoid unnecessary manual intervention; sensitive operations retain explicit authorization. Independent verification can be delegated to another authorized node where appropriate. Do not bypass approval boundaries.

ALE-DNA provides shared semantics; ALE-BINARY provides machine encoding; ALE-PHOTON is a future optical transport research track. Existing computers and servers remain necessary for execution.

Status: interactive chat keyboard simulation demonstrated; no production keyboard, parser, live swarm integration or optical transport implemented. Benchmark task completion time, errors, manual interventions and learning effort against natural-language workflows.

Related project: https://github.com/zinga0328it/Lia/tree/main/sogni-nel-cassetto/ale-net
