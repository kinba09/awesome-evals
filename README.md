# Awesome AI Evals

> A curated collection of high-quality resources for evaluating AI systems.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

## Start Here

If you are new to AI evaluation, begin with **[Evaluation Fundamentals](#evaluation-fundamentals)**,
then use the methodology and metrics sections to choose an approach that fits
your system and evaluation goals. Each entry should explain what the resource
is and why it is useful.

Use the [Technical Terms Glossary](GLOSSARY.md) for definitions of evaluation,
benchmarking, agent, reinforcement learning, and post-training terminology.

## Table of Contents

- [Evaluation Fundamentals](#evaluation-fundamentals)
- [Evaluation Methodology](#evaluation-methodology)
- [Metrics](#metrics)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [LLM-as-a-Judge](#llm-as-a-judge)
- [Agent Evaluation](#agent-evaluation)
- [Voice Evaluation](#voice-evaluation)
- [RL Environments](#rl-environments)
- [Safety and Red Teaming](#safety-and-red-teaming)
- [Evaluation Frameworks and Tools](#evaluation-frameworks-and-tools)
- [Research Collections](#research-collections)
- [Courses, Talks, and Guides](#courses-talks-and-guides)
- [Company Blogs and Case Studies](#company-blogs-and-case-studies)
- [Contributing](#contributing)
- [License](#license)

## Evaluation Fundamentals

Resources that explain the goals, scope, and core concepts of evaluating AI
systems. Start with the FAQ, then watch the lecture for a structured overview.

<!-- markdownlint-disable-next-line MD013 -->
- [AI Evals: Everything You Need to Know](https://hamel.dev/blog/posts/evals-faq/#how-to-use-this-faq) — A practical starting point explaining what evals are, how product evals
  differ from model benchmarks, and how to build a minimum viable evaluation
  setup. Also covers error analysis and validating automated evaluators.
  `FAQ` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Stanford CME 295: LLM Evaluation (Autumn 2025, Lecture 8)](https://youtu.be/8fNP4N46RRo) — A lecture introducing evaluation goals, human agreement, rule-based
  metrics, LLM judges and their biases, agent evaluation, and benchmarks.
  `Video` · `Free to watch`

## Evaluation Methodology

Resources on designing reliable evaluations, selecting test cases, comparing
systems, and interpreting results.

<!-- markdownlint-disable-next-line MD013 -->
- [A Comprehensive Guide to LLM Evaluations](https://caylent.com/blog/a-comprehensive-guide-to-llm-evaluations) — A vendor-authored overview of reference-based, programmatic, human, and model-based evaluation, with guidance on judge calibration and continuous regression testing. `Article` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Stanford CS329Z: Evaluation Fundamentals and Benchmark Design](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf) — Lecture slides introducing agent evaluation and benchmark design, with examples across coding, web, and interactive tasks. `Slides` · `Free to read`

## Metrics

Definitions and practical guidance for measuring quality, reliability,
efficiency, and other evaluation dimensions.

<!-- markdownlint-disable-next-line MD013 -->
- [LLM Evaluation Metrics: The Ultimate LLM Evaluation Guide](https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation) — A vendor-authored guide to selecting metrics across programmatic, model-based, RAG, agent, and multi-turn evaluations, with discussions of G-Eval and metric limitations. `Article` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [A List of Metrics for Evaluating LLM-Generated Content](https://learn.microsoft.com/en-us/ai/playbook/technology-guidance/generative-ai/working-with-llms/evaluation/list-of-eval-metrics) — A Microsoft overview of reference-based, reference-free, LLM-based, code, and RAG metrics; last updated in June 2024, and the page may require sign-in. `Article` · `Access may require sign-in`
<!-- markdownlint-disable-next-line MD013 -->
- [AI Eval Metrics: Beyond Accuracy Scores](https://www.statsig.com/perspectives/ai-eval-metrics-beyond-accuracy) — A vendor-authored guide to evaluating reliability, robustness, fairness, uncertainty, and user outcomes alongside accuracy, with suggestions for online experiments. `Article` · `Free to read`

## Datasets and Benchmarks

Curated datasets and benchmark suites for testing specific capabilities or
comparing model performance.

<!-- markdownlint-disable-next-line MD013 -->
- [30 LLM Evaluation Benchmarks and How They Work](https://www.evidentlyai.com/llm-guide/llm-benchmarks) — An overview of benchmark design and common LLM benchmarks, with links to datasets and papers; notes contamination, narrow coverage, and benchmark staleness as limitations. `Guide` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [250 LLM Benchmarks and Evaluation Datasets](https://www.evidentlyai.com/llm-evaluation-benchmarks-datasets) — A database of LLM benchmarks and public datasets tagged by capabilities such as reasoning, coding, safety, multimodality, and tool use; useful for discovery, but not a substitute for product-specific evaluations. `Database` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Artificial Analysis Evaluations](https://artificialanalysis.ai/evaluations) — A public catalog of independent model evaluations and benchmark leaderboards spanning reasoning, coding, tool use, long context, multimodality, and agentic capabilities. `Evaluation catalog` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Google DeepMind Evals](https://deepmind.google/research/evals/) — A catalog of Google DeepMind benchmarks covering robotics safety, factuality, grounding, deep search, reasoning, and long-context tasks, with links to papers, datasets, and leaderboards. `Benchmark catalog` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Coval Voice AI Benchmarks](https://benchmarks.coval.ai/overview) — A catalog comparing speech-to-text, text-to-speech, and speech-to-speech models using shared datasets and metrics; results reflect the benchmark's test conditions and may not predict production traffic. `Benchmark catalog` · `Free to read`

## LLM-as-a-Judge

Research and tools for using language models as evaluators, including guidance
on calibration, bias, and limitations.

<!-- markdownlint-disable-next-line MD013 -->
- [Building LLM Judges to Judge LLMs](https://builders.ramp.com/post/building-llm-judges-to-judge-llms) — Explains Ramp's multi-stage judge pipeline for comparing candidate code patches with engineer-reviewed references; it reports judge agreement alongside a human review check. `Article` · `Free to read`

## Agent Evaluation

Resources for evaluating systems that plan, use tools, interact with
environments, or complete multi-step tasks.

<!-- markdownlint-disable-next-line MD013 -->
- [Agent Evaluation: A Detailed Guide](https://cameronrwolfe.substack.com/p/agent-evals) — A long-form guide to agent evaluation covering system
  components, evaluation harnesses, graders, and benchmark case studies.
  `Article` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [How to Build and Maintain an Agentic Evaluation](https://huggingface.co/blog/agentic-evals) — A walkthrough of reusing open tasks and environments, validating graders, inspecting traces, and reporting repeated-run results; its worked comparison uses a small task set. `Guide` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Evaluating Agents on Highly Subjective Tasks](https://cameronrwolfe.substack.com/p/subjective-evals) — A practical guide to human review, calibrated LLM judges, uncertainty estimates, evaluation data selection, and production monitoring for subjective agent tasks. `Article` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [The Roadmap to Mastering AI Agent Evaluation](https://machinelearningmastery.com/the-roadmap-to-mastering-ai-agent-evaluation/) — A practical roadmap covering reasoning and action layers,
  deterministic and model-based grading, non-determinism, and production
  monitoring. `Article` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Building Closed-Loop Evals for a Multimodal Agent at Scale](https://www.youtube.com/watch?v=31GUkCBD-Uc) — A talk by Uber engineers on designing evaluations for a multimodal food-enhancement agent, including practical pitfalls and lessons learned. `Video` · `Free to watch`
<!-- markdownlint-disable-next-line MD013 -->
- [Stanford CS329A: Agentic Evaluations and Long-Horizon Tasks](https://www.youtube.com/watch?v=8JAqLnTaZu4) — A Stanford lecture covering METR task horizons, GDPval, DeepScholar-Bench, and recurring long-horizon agent failure modes. `Video` · `Free to watch`
<!-- markdownlint-disable-next-line MD013 -->
- [Step-level comparison of two n8n missions](https://github.com/neomundi-io/n8n-nodes-neomundi/blob/f6fb7e6b9d3621b271d114a2583435dce0dba342/examples/02_mission_passes.json) — Import a fixed-input workflow to locate a change in reported token usage across matching agent steps. `Worked example` · `MIT`

## Voice Evaluation

Resources for evaluating voice AI systems across speech, conversation, and
real-world call conditions.

<!-- markdownlint-disable-next-line MD013 -->
- [Voice AI Agent Evaluation: The Complete Guide](https://www.coval.ai/blog/voice-ai-agent-evaluation-guide/) — A vendor-authored guide to voice-agent evaluation, from call review and simulated personas to automated regression checks, human review, and production monitoring. `Article` · `Free to read`

## RL Environments

Resources on building, comparing, and scaling reinforcement learning
environments used to train and evaluate language model agents.

<!-- markdownlint-disable-next-line MD013 -->
- [RL Environments: Tutorial & Examples](https://www.patronus.ai/guide-to-rl-environments) — An introductory guide to environment components with a LangGraph chatbot example; its training demo updates prompts from reward signals rather than model weights. `Tutorial` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [The Ultimate Guide to RL Environments: Building and Scaling Them in the LLM Era](https://huggingface.co/spaces/AdithyaSK/rl-environments-guide#introduction) — A Hugging Face guide comparing environment frameworks, reward design, and scaling approaches for LLM training; it notes that framework APIs and ecosystem maturity are changing quickly. `Guide` · `Free to read`

## Safety and Red Teaming

Resources for testing harmful behavior, misuse resistance, robustness,
security, and other safety properties.

<!-- markdownlint-disable-next-line MD013 -->
- [Building Strong Safety Evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations) — Recommendations for safety eval design, validity, generalization, preregistration, safe execution, and transparent reporting, illustrated with Anthropic examples. `Research guide` · `Free to read`

## Evaluation Frameworks and Tools

Maintained frameworks, libraries, and utilities that support repeatable AI
evaluation workflows.

- [DeepEval](https://deepeval.com/docs/introduction) — An open-source Python
  framework for LLM application evaluation with unit-test-style assertions,
  ready-to-use metrics, component and end-to-end evaluations, and local
  execution. `Framework` · `Apache-2.0`

## Research Collections

Research indexes and collections of studies covering AI evaluation methods,
findings, and evidence.

<!-- markdownlint-disable-next-line MD013 -->
- [METR Research](https://metr.org/research/) — A research index from the nonprofit METR covering autonomous capability evaluations, long-horizon tasks, AI R&D benchmarks, evaluation integrity, and frontier AI safety. `Research index` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [Braintrust Eval Research](https://www.braintrust.dev/evals) — A vendor-published collection of model and agent evaluation studies with open methodologies, published datasets, and code to rerun studies. `Research collection` · `Free to read`

## Courses, Talks, and Guides

Educational material that helps practitioners learn how to design, run, and
interpret AI evaluations.

<!-- markdownlint-disable-next-line MD013 -->
- [Evals for AI Engineers](https://www.oreilly.com/library/view/evals-for-ai/9798341660717/) — A forthcoming O'Reilly book page about systematic testing
  and improving AI application reliability; its table of contents is marked
  not yet final and full access may require a subscription. `Book` ·
  `Paid/Subscription`
<!-- markdownlint-disable-next-line MD013 -->
- [AI Evals Advanced Masterclass in Under 57 Minutes](https://www.youtube.com/watch?v=ztN6bE_FuQQ) — A masterclass with Daniel McKinnon on building agentic evals, including offline testing, task-based evaluation, domain expertise, and repeated sampling. `Video` · `Free to watch`

## Company Blogs and Case Studies

Engineering and research writeups from companies that share practical
evaluation methods, infrastructure, and lessons from their own systems.

<!-- markdownlint-disable-next-line MD013 -->
- [Scaling Model Evaluation at Pinterest with Ray (Part 4)](https://medium.com/pinterest-engineering/scaling-model-evaluation-at-pinterest-with-ray-part-4-4a96cd12cc11) — A production case study on combining Ray and Spark to compute recommender-system metrics alongside inference, reporting up to 32% lower end-to-end evaluation time. `Engineering article` · `Free to read`
<!-- markdownlint-disable-next-line MD013 -->
- [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) — A production account of evaluating agent skills with golden cases, real prompts, trajectory grading, author-judged examples, isolated environments, and ablation tests. `Engineering article` · `Free to read`

## Contributing

Suggestions and improvements are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the submission format and review
guidelines.

## License

The curated list content is dedicated to the public domain under [CC0 1.0](LICENSE).
