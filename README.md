### Chris Blaschke

Founder & CEO at [Ax0s](https://ax0s.io).

Self-taught. I like simple solutions to complicated problems, and given two fixes I take the one that deletes code. I love finding products better than mine so I can learn how to improve my own apps. I also do AI security research.

### What I build

- ax0s-memory and custom apps for MSPs and the businesses they serve. Public test rig: [ax0s-bench](https://github.com/ax0s-io/ax0s-bench), August 2026 self-run evaluations.
- [t3code-upstream](https://github.com/chrisblaschke/t3code-upstream/tree/pi): my fork of T3 Code that runs Pi across my Ubuntu boxes. T3 Code and Pi are other people's projects.
- [web-retrieval](https://github.com/chrisblaschke/web-retrieval): self-hosted search and page reading for coding agents over HTTP and MCP, built on SearXNG.
- [pi-extensions](https://github.com/chrisblaschke/pi-extensions): five extensions for Pi.
- [agents-md](https://github.com/chrisblaschke/agents-md): macOS app for agent instruction files and skills.

### Research preprints and packages

[What can the evidence tell us?](https://github.com/chrisblaschke/research) is a guide to independent research in math and computer science. Start with two examples: how changing the frequencies of six possible outcomes can rule out a causal model, and how two models can match two studies' reports exactly yet favor opposite treatments. Each example includes tables you can check by hand and a short Python script.

These are unrefereed preprints. Human peer review and external priority verification have not occurred. AI systems contributed to the research, developed proofs, wrote code and drafted manuscripts. I take full responsibility for all claims and proofs.

- [nary-causal-hypergraphs](https://github.com/chrisblaschke/nary-causal-hypergraphs) (`v1.0.0`, [Zenodo](https://doi.org/10.5281/zenodo.24771030)): umbrella hub and open barriers compendium for the four Dec 3, 2026 releases below.
- [causal-latent-hyperedges](https://github.com/chrisblaschke/causal-latent-hyperedges) (`v1.0.0`, [Zenodo](https://doi.org/10.5281/zenodo.24771020)): 28-page preprint settling the three remaining four-node Table III mDAGs (`G_e`, `G_f`, `G_g`), confirming Henson-Lal-Pusey necessity through four observed nodes, refuting Ansanelli-Wolfe-Spekkens Conjectures 1 and 3, and proving `tau(2) = 1`, `tau(m) = 2` (`m >= 3`), and calibrated two-read resolution (`k_obs = 3`), with exact CPU checks in CI.
- [hypergraph-mincut-cut-queries](https://github.com/chrisblaschke/hypergraph-mincut-cut-queries) (`v1.0.0`, [Zenodo](https://doi.org/10.5281/zenodo.24771022)): 16-page preprint on randomized exact global hypergraph min-cut in `n r^O(1) log^O(1)(2n)` CUT queries (subquadratic for `r <= n^c`, `c < 1/36`; weighted-graph algorithms already cover rank at most 3, and a truly subquadratic CUT-query bound for exact unrestricted-rank min-cut remains open), unrestricted-rank `(1 + eps)`-approximation in `2^O(1/eps^2) n^(9/5) log^O(1)(2n/eps)` or `2^O(1/eps^2) n^(21/11) log^O(1)(2n/eps)` queries, and `Omega(n^2)` bits / `Omega(n^2 / log n)` CUT-query sketching bounds.
- [sfm-certificates-one-round](https://github.com/chrisblaschke/sfm-certificates-one-round) (`v1.0.0`, [Zenodo](https://doi.org/10.5281/zenodo.24771024)): 11-page preprint on `O(m log(2m))` value-query SFM base-polytope certificates with a sparse zonotope `s-t` max-flow verifier, `O(n log^3 n)` global symmetric-SFM certificates, and tight one-round min-cut bounds for simple unweighted hypergraphs of fixed rank, with exact GMP checks in CI.
- [hypercancel](https://github.com/chrisblaschke/hypercancel) (`v1.0.0`, [Zenodo](https://doi.org/10.5281/zenodo.24771026)): MIT Python package (`9/9` `python -O` checks) and 8-page applied methods preprint with four separate, assumption-gated tools for routed confounder audits, three-way screening, signed multi-lever contrasts under non-ignorable proxies (complete-case AIPW still wins on clean MCAR data), and pinned hypergraph cuts.
- [hypergraph-cut-certificates](https://github.com/chrisblaschke/hypergraph-cut-certificates) (`v1.1.0`, [Zenodo](https://doi.org/10.5281/zenodo.24732319)): deterministic polynomial-time truncated hypergraph CUT certificates above a weight floor, NP-hardness of integral certificates, 389 exact Python checks, and a 14-declaration Lean 4 + Mathlib formalization (zero `sorry`, standard axioms).
- Earlier lower-bound preprints: [square-grid-dimers](https://github.com/chrisblaschke/square-grid-dimers) (`v1.0.2`, [Zenodo](https://doi.org/10.5281/zenodo.24328533)) and [expander-spanning-trees](https://github.com/chrisblaschke/expander-spanning-trees) (`v2.0.1`, [Zenodo](https://doi.org/10.5281/zenodo.24328535)).

### Merged upstream

- [scalar/scalar #11125](https://github.com/scalar/scalar/pull/11125) (TypeScript): Postman imports failed when a query parameter description was an object instead of plain text.
- [svelte-check-native #78](https://github.com/harshmandan/svelte-check-native/pull/78) and [#79](https://github.com/harshmandan/svelte-check-native/pull/79) (Rust): package-import resolution and parse-error reporting.
- [T3 Code #18933](https://github.com/pingdotgg/t3code/pull/18933) (TypeScript): landed upstream with a maintainer's help. Fixed T3 overwriting other extensions' prompt changes.

### Get in touch

chris@ax0s.io · [LinkedIn](https://www.linkedin.com/in/chrisblaschke) · [ax0s.io](https://ax0s.io)
