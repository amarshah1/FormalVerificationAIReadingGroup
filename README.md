# formal verification + AI

> In the next decade, we will see machines to surpass humans in general reasoning. Our best chance to achieve this is by creating a super-human mathematician first via autoformalization.
>
> — Christian Szegedy, *[A Promising Path Towards Autoformalization and General Artificial Intelligence](https://link.springer.com/chapter/10.1007/978-3-030-53518-6_1)* (CICM 2020)

There is a lot of excitement in the promise of formal methods to ensure *absolute correctness* — both in academia and in Silicon Valley. There is much more work to make these tools actually deployable.

Formal methods have been 5 years away from mass deployment for the last 20 years — are they finally ready? This is a tentative schedule for a reading group that tries to answer two questions:

- Can formal methods be used to ensure the outputs of AI systems are more reliable?
- Can AI tools help formal methods finally reach maturity?

We focus on historical techniques from formal methods and if (and how) recent advancements in AI have
changed things.

## schedule

### week 1 — the limits of formal methods and the promise of AI

*Why have formal methods not been widely deployed yet, and what (if anything) has changed?*

- [Social Processes and Proofs of Theorems and Programs](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/social.pdf) (De Millo, Lipton, Perlis, 1979)
  - *supplemental:* [Dijkstra's response](https://dl.acm.org/doi/epdf/10.1145/1005888.1005890)
- [A Few Billion Lines of Code Later](https://web.stanford.edu/~engler/BLOC-coverity.pdf) (Coverity, 2010)
  - *supplemental:* [On Making Mathematic Proof a Business](https://www.youtube.com/watch?v=zoE3DqglcgM) (Cook, 2023)
  - *supplemental:* [A Billion Queries a Day](https://www.amazon.science/publications/a-billion-smt-queries-a-day) (Rungta, 2022)
- [Formal Mathematical Reasoning: A New Frontier in AI](https://arxiv.org/abs/2412.16075) (Welleck et al., 2024)

*discussion:*

- De Millo et al. argue formal verification will always be hindered by "the absence of continuity, the inevitability of change, and the complexity of specification." Is this still the case?
- De Millo et al. argue proofs are accepted via *social processes*, not mechanical checking. What is 
the 
social process change when the proofs are not written by humans?
- Coverity's lesson is that its much more difficult to "sell" verification than it is to deploy it in an academic setting. How should the companies of today sell verification?
- How does Coverity's business strategy in the 2000s differ from Amazon's today? What's next?
- What would Djikstra say about LLM-generated "proofs" that no human ever inspects?

### week 2 — AI and formally verified code

*Can (and should) we verify our slop?*

- [AlphaVerus: Bootstrapping Formally Verified Code Generation through Self-Improving Translation and Treefinement](https://arxiv.org/abs/2412.06176) (Aggarwal, Parno, Welleck, 2024)
  - *supplemental*: what a similar paper for non-verified code looks like [Competition-Level Code Generation with AlphaCode](https://arxiv.org/abs/2203.07814) (Li et al., DeepMind, 2022)
- [VeruSAGE: A Study of Agent-Based Verification for Rust Systems](https://arxiv.org/abs/2512.18436) (Yang et al., 2025)
  - *supplementary:* [AutoVerus: Automated Proof Generation for Rust Code](https://arxiv.org/abs/2409.13082) (OOPSLA 2025)
- [SAFE: Automated Proof Generation for Rust Code via Self-Evolution](https://arxiv.org/abs/2410.15756) (Chen et al., ICLR 2025)

*discussion:*

- AlphaCode filters with tests; AlphaVerus filters with a verifier. What does the strength of the filter buy you, and what does it cost (spec-writing burden, expressivity of Verus vs arbitrary Python)?
- VeruSAGE works on actual deployed Verus codebases, not toy benchmarks. What does the 80% number actually tell us — is the remaining 20% the interesting part, or is "LLMs can finish 4 out of 5 proof obligations in real systems" already a deployment story?
- VeruSAGE closed 33 sorries humans hadn't finished. Does that mean LLMs are doing real proof engineering, or that humans had ranked those proofs as not-worth-the-time?
- All three Verus papers use verifier feedback but in different places: AlphaVerus does inference-time tree search, SAFE bakes the feedback into training-time self-evolution, VeruSAGE wraps it in an agent. Which axis is doing the real work, and which would generalize first to a different verifier (Dafny, F*, Lean)?
- For code we actually ship (not Codeforces problems), what fraction of bugs would a Verus-style spec catch? What kinds of bugs would it miss entirely?

### week 3 — AI and formally verified mathematics

*Olympiad medals make headlines; what does it take to do real math?*

- [Solving olympiad geometry without human demonstrations](https://www.nature.com/articles/s41586-023-06747-5) (AlphaGeometry; Trinh et al., DeepMind, Nature 2024)
- [AI achieves silver-medal standard solving International Mathematical Olympiad problems](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) (AlphaProof, DeepMind, 2024)
  - *supplementary:* [Olympiad-level formal mathematical reasoning with reinforcement learning](https://www.nature.com/articles/s41586-025-09833-y) (Nature, 2025)
- [LeanAgent: Lifelong Learning for Formal Theorem Proving](https://arxiv.org/abs/2410.06209) (Kumarappan et al., ICLR 2025)

*discussion:*

- AlphaGeometry trains entirely on synthetic data from a symbolic engine. Does this generalize beyond domains where you can cheaply generate ground truth? What's the next domain where this trick works?
- AlphaProof reportedly took days per IMO problem. Is "silver medal in 60 hours" actually a step toward useful mathematics, or a benchmark stunt? What would change your mind?
- LeanAgent closed 162 sorries across real Lean projects. How does this compare to a human formalizer's throughput, and what kinds of sorries did it leave untouched?
- Olympiad problems have known-true statements. How much of the difficulty in *real* math research is conjecturing rather than proving — and do these systems help at all with that?

### week 4 — building agents for proof

*Does it make sense to have dedicated agents for proof?*

- [Aristotle: IMO-level Automated Theorem Proving](https://arxiv.org/abs/2510.01346) (Harmonic, 2025)
  - *supplementary:* [Gauss](https://www.math.inc/gauss), [Aleph Prover](https://logicalintelligence.com/aleph-prover.html), [LeanDojo / ReProver](https://arxiv.org/abs/2306.15626), [DeepSeek-Prover-V2](https://arxiv.org/abs/2504.21801), [Kimina-Prover](https://arxiv.org/abs/2504.11354)
- [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) (Sutton, 2019)


*discussion:*

- Aristotle uses Monte Carlo graph search + a transformer policy + a separate geometry solver. Is that "bitter lesson"-compliant, or a stack of hand-engineered scaffolding that scale will erase?
- Compare Aristotle (search-heavy) to Kimina-Prover (internal reasoning replaces external search). Which bet looks better in 3 years?
- Aleph hit 99.4% on PutnamBench but has no paper. How much should we update on benchmark numbers from closed systems without methodology details?
- Gauss formalized the Prime Number Theorem. What's the actual blocker to formalizing a randomly chosen recent annals paper — autoformalization, library coverage, or human review of the formal statement?

### week 5 — Search

*Are AI theorem provers still just doing search with an insane amount of compute?*

Three positions, four papers. Read them as a debate.

- *position A — it's search at scale:* [DeepSeek-Prover-V1.5: Harnessing Proof Assistant Feedback for Reinforcement Learning and Monte-Carlo Tree Search](https://arxiv.org/abs/2408.08152) (Xin et al., DeepSeek, 2024) — explicit MCTS variant (RMaxTS) on top of a learned policy
- *position B — reasoning replaces search:* [Kimina-Prover Preview: Towards Large Formal Reasoning Models with Reinforcement Learning](https://arxiv.org/abs/2504.11354) (Wang et al., 2025) — RL-trained "formal reasoning pattern" emits whole proofs; no MCTS at inference
- *position C — it's just inference-time scaling:* [Goedel-Prover-V2: Scaling Formal Theorem Proving with Scaffolded Data Synthesis and Self-Correction](https://arxiv.org/abs/2508.03613) (Lin et al., Princeton/NVIDIA, 2025) — clean pass@N curves let you read off compute vs. accuracy
- *historical anchor:* [Formal Mathematics Statement Curriculum Learning](https://arxiv.org/abs/2202.01344) (Polu, Han, Zheng, Baksys, Babuschkin, Sutskever, OpenAI 2022) — establishes that at *matched compute*, expert iteration (search + learning) dramatically beats search alone. The result every modern paper either extends or pushes back against.

*discussion:*

- DeepSeek-Prover-V1.5 wins by adding MCTS; Kimina-Prover wins without it. Are these comparable runs, or is one paper measuring a different thing? What experiment would actually adjudicate?
- Polu et al. 2022 showed search + learning beats search alone *at matched compute*. None of the 2024-2025 papers report matched-compute ablations against a pure-LLM baseline. Is that an oversight, or is the question now uninteresting?
- Goedel-Prover-V2's pass@N curves keep climbing. If pass@1024 gets you 90% on miniF2F, is the system "solving math" or is it expensive guess-and-check? Does the distinction matter?
- Kimina claims internal reasoning supplants search, but it still uses large pass@N at evaluation. Is "reasoning" here just search the model does inside the forward pass — and if so, are positions A and B the same thing dressed differently?
- If the answer is "yes, it's mostly search + compute," does that demote the field, or is that exactly what the bitter lesson predicted?

### week 6 — formal methods + RL, MCTS, self-play

*when the formal system IS the environment*

- [DeepSeekMath / GRPO](https://arxiv.org/abs/2402.03300) (Shao et al., DeepSeek, 2024)
- [Peano: Learning Formal Mathematical Reasoning](https://arxiv.org/abs/2211.15864) (Poesia & Goodman, 2023)
- [Certified Deductive Reasoning with Language Models](https://arxiv.org/abs/2306.04031) (Poesia et al., 2023) — the LogicGuide paper
- [Learning Formal Mathematics From Intrinsic Motivation](https://arxiv.org/abs/2407.00695) (Poesia et al., NeurIPS 2024)
- [Propose, Solve, Verify: Self-Play Through Formal Verification](https://arxiv.org/abs/2512.18160) (2025)

*discussion:*

- GRPO drops the critic and estimates baselines from sampled groups. Is this a fundamental insight or an engineering shortcut that happens to work because the verifier gives a dense binary signal?
- LogicGuide constrains decoding to logically valid steps. Is this the right place to enforce correctness, or does it just push errors into the choice of what to prove?
- "Intrinsic motivation" + "Propose, Solve, Verify" both let the agent pick its own training data. What stops them from getting stuck proving easy tautologies — is it the verifier, the difficulty estimator, or the base model's taste?
- AlphaZero in Go had perfect self-play because the win/loss signal was free. Is the Lean checker as good a signal, or does the absence of negative examples (failed proofs are just "not yet") matter?

### week 7 — the challenge of specification

*Formal methods assume you can write a spec. For most real software (and all AI behavior), the spec IS the hard part.*

- [Programming as Theory Building](https://pages.cs.wisc.edu/~remzi/Naur.pdf) (Naur, 1985)
- [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html) (Lamport, 2002) — read the intro chapters
- [Clover: Closed-Loop Verifiable Code Generation](https://arxiv.org/abs/2310.17807) (Sun, Sheng, Padon, Barrett, 2023)
- [nl2spec: Translating Natural Language to Temporal Logics with LLMs](https://arxiv.org/abs/2303.04864) (Cosler et al., CAV 2023)
  - *supplementary:* [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) (Amodei et al., 2016)
  - *supplementary:* [Goal Misgeneralization in Deep RL](https://arxiv.org/abs/2105.14111) (Langosco et al., ICML 2022)

*discussion:*

- Naur says the program is a theory in the developers' heads; the spec is a lossy artifact. If LLMs lack the theory entirely, can they ever write a spec that captures intent, or only one that captures examples?
- Clover assumes consistency between code, docstrings, and Dafny annotations implies correctness. What's the failure mode — when can all three agree and still be wrong?
- Goal misgeneralization shows capabilities transfer OOD but goals don't. Does any amount of formal verification help, given that the spec we verified may not be the spec we wanted?
- If you had to write a formal spec for "this LLM is aligned," what would even be on the left-hand side of the implication?

### week 8 — beyond code and math: where "verification" gets fuzzy

*Two threads: science (where the experimental loop IS the verifier) and other domains where formal verification doesn't help today but conceivably could.*

- [The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](https://arxiv.org/abs/2408.06292) (Lu et al., Sakana AI, 2024)
- [Automated Hypothesis Validation with Agentic Sequential Falsifications](https://arxiv.org/abs/2502.09858) (2025)
- [Towards LLM-Based Generation of Formal Specifications from Natural-Language Contracts](https://arxiv.org/abs/2411.15898) (Abdelnabi et al., 2024) — *law*
- [FVEval: Understanding Language Model Capabilities in Formal Verification of Digital Hardware](https://arxiv.org/abs/2410.23299) (Berkeley + NVIDIA, 2024) — *hardware*
- [Approaching Human-Level Forecasting with Language Models](https://arxiv.org/abs/2402.18563) (Halawi et al., NeurIPS 2024) — *forecasting*
- [Trust but Verify: Lessons from Postmarketing Drug Safety AI at the FDA](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11190620/) — *medicine*

*discussion:*

- Rank these domains by how far they are from "we could write a real spec." Where does formal verification stand a chance in 5 years, and where is the spec itself the moving target?
- Hardware already has formal verification — model checkers ship in commercial flows. Why hasn't software followed, and does AI change that calculus?
- Contracts ARE specs, written in English. If we can extract formal specs from contracts, can we run the same trick on laws, terms-of-service, or RFCs? Where does it break?
- Forecasting evaluates claims after the fact; falsification papers try to break claims before. Is "the LLM tried to falsify it and failed" stronger or weaker evidence than a single human grad student trying the same?
- The FDA paper treats "verification" as a regulatory process, not a proof. Is that a cop-out, or is it actually what verification means in domains where the ground truth is a population statistic?

### week 9 — verification and safety

*The closing question: when "just verify the model" turns out to be intractable, where does that leave guaranteed-safe AI?*

- [Towards Guaranteed Safe AI](https://arxiv.org/abs/2405.06624) (Dalrymple, Bengio, Russell, Tegmark, Seshia et al., 2024) — read with a critical eye
- [Your Compiler is Backdooring Your Model](https://arxiv.org/abs/2509.11173) (Chen, Peng, He, Yang, Ray — Columbia, S&P 2026)
  - *supplemental:* [Claude Mythos Preview cybersecurity capabilities](https://red.anthropic.com/2026/mythos-preview/) (Anthropic, April 2026) — Claude Mythos autonomously identified and exploited zero-day vulnerabilities in major OSes and browsers, including a 27-year-old OpenBSD bug. What does "verifying safety" mean when the model itself is the attacker?
  - *supplemental:* [LLMs Can't Plan, But Can Help Planning in LLM-Modulo Frameworks](https://arxiv.org/abs/2402.01817) (Kambhampati et al., ICML 2024) — argues LLMs are unreliable reasoners and must be wrapped in symbolic verifiers; a less ambitious cousin of GS-AI

*discussion:*

- GS-AI requires a world model + formal safety spec + verifier. Which of the three is furthest from existing, and is the gap a research problem or a category error?
- The DL-compiler backdoor paper shows the toolchain itself is unverified. Does proving the model safe matter if the compiler can silently insert behavior? Where does the trust chain actually have to start?
- VNN-COMP benchmarks max out at networks orders of magnitude smaller than frontier models. Is direct NN verification a dead end at scale, or is it useful precisely for the small safety-critical components where it does scale?
- If "verifying the model" is intractable, where does that leave GS-AI's verifier? Does the framework collapse, or does it just push the verification target up a level (world model, spec, runtime monitor)?
- Lipton's critique is that "interpretability" is whatever you want it to be. Does the same critique apply to "safety" and "alignment" in the GS-AI agenda?
