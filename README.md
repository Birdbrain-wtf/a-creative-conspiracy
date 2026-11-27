# A Creative Conspiracy

**Birdbrain Working Paper Nº 1 · draft for discussion**

**Renamed *A Creative Conspiracy: How groups remember, reason and decide* from edition 0.2.0 (27 November 2026). Its home is [Birdbrain-wtf/publications](https://github.com/Birdbrain-wtf/publications/tree/main/content/articles/a-creative-conspiracy), with Birdbrain's other papers, and it reads on the web at [birdbrain.wtf/paper](https://birdbrain.wtf/paper).** New editions are published there. This repository keeps the first edition, published as *People as Weights*, so existing links still work.

A group that works together long enough builds shared context none of its members holds alone. This paper proposes a collective in which that context is kept in an open, attested record, a published router reads each question against it, and the members themselves are the weights: each person's judgement counts per question, not by a fixed rank. It is a thesis setting out a research direction, not a specification. It covers the idea, how a router would work in outline, six constraints any weighting must meet before it governs anything, the failure modes we expect, and a path from one member, one vote, through shadow weights, to live weights.

- First edition (0.1.0, *People as Weights*): [`people-as-weights.pdf`](people-as-weights.pdf)
- Source: [`people-as-weights.tex`](people-as-weights.tex), [`references.bib`](references.bib)

## Building

Needs LuaLaTeX, BibTeX, Latin Modern Roman and Latin Modern Math and Inter. Set the Inter path in the preamble if yours differs.

```bash
bash build.sh
```

## Status

A working paper, revised as the experiments report. No routing or weighting function is in use: Birdbrain decides one member, one vote. Corrections and objections are welcome as issues or pull requests.

## Licence

Text and figures: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Build script: MIT.
