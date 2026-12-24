# ALE-LANG — experimental grammar v0.1

Proposal agreed 2026-12-24 by Alessandro Pepe and Lia. Not implemented or validated.

Design: mathematical notation inspired by Lean 4, indentation inspired by Python, inherited context inspired by modular DNA, Rust runtime. Avoid redundant delimiters and repeated context.

```text
Φ ?Ψ
```
Greeting followed by a status query.

```text
→RAGNO
 Σ
  ?CPU
  ?RAM
  ?NET
  ε →ALE
```
Illustrative inherited recipient and system context; error routing to ALE. Conditional and routing semantics remain to be formally specified.

| Symbol | Proposed meaning |
|---|---|
| Φ | Greeting |
| Ψ | Agent status |
| → | Destination |
| ? | Query |
| ! | Notification |
| ∧ | AND |
| ∨ | OR |
| ¬ | Negation |
| ∀ | Universal quantification |
| ∃ | Existential quantification |
| Δ | Change |
| Σ | System |
| ε | Error |
| ⊕ | Composition |

Two layers: ALE-LANG textual mathematical notation and ALE-BINARY compact wire encoding. Specify indentation, scope, types, conditionals, context inheritance, versioned vocabulary and canonical AST. Use Lean 4 to verify semantics and encoding/decoding properties; Rust for parser and runtime. No execution without authorization.

Benchmark UTF-8 bytes, actual model tokenizer counts, binary payload plus framing, latency, cost and semantic accuracy. Unicode and indentation do not inherently save bytes or tokens. No efficiency or interoperability claims until tested.
