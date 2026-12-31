# Awesome Weight-Space Programming

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A paper-first collection of research on **Weight-Space Programming** (WSP): using language models or other learned systems to read, understand, construct, repair, and edit neural-network weights.

This repository distinguishes peer-reviewed papers and arXiv preprints from blog posts, because the evidence standards and publication statuses differ.

## Contents

- [Starter](#starter)
- [Papers on Direct Weight-Space Programming](#papers-on-direct-weight-space-programming)
- [Papers Citing the Starter Blog](#papers-citing-the-starter-blog)
- [Empirical Evaluations and Replications](#empirical-evaluations-and-replications)
- [Projects and Open Artifacts](#projects-and-open-artifacts)
- [Weight-Space Representation and Weight Reading](#weight-space-representation-and-weight-reading)
- [Weight Generation and Constructed Networks](#weight-generation-and-constructed-networks)
- [Related Model Editing](#related-model-editing)
- [Citation Status](#citation-status)
- [Contributing](#contributing)

## Starter

The starting point for this collection is:

- **[Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/)** — Rikiya Takehi, Jayden Teoh, Alex Zhang, and Omar Khattab, 2026. MIT CSAIL blog post and released experiment logs.
  - [Experiment logs and networks](https://github.com/RikiyaT/lm_understand-logs)
  - Covers weight reading, control-policy repair, network construction, and language-model weight editing.
  - This is a blog post, not a peer-reviewed paper. Report its experimental evidence separately from later preprints and published work.

## Papers on Direct Weight-Space Programming

### 2026

- **[Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114)** — arXiv:2611.18114, 2026.
  - Introduces interpretable weight-space programming (iWSP), where an LLM agent iteratively builds transparent transformers and brain encoding models by explicitly hand-crafting weights and features in code.
  - Uses no backpropagation for parameter construction; prior knowledge, agent feedback, and trial iterations replace gradient training.

- **[WeightCode: Installing New Capabilities into Neural Networks via Weight Programming](https://arxiv.org/abs/2611.25476)** — arXiv:2611.25476, 2026.
  - Frozen language models synthesize executable weight programs that install new capabilities, preserve existing behavior, and can be replayed on compatible networks.
  - Includes separate evidence for held-out acceptance, replay across trained networks, and sequential editing.

- **[Consistency Is Not Understanding: Orbit Audits for Neural Field Weight Readers](https://arxiv.org/abs/2611.05798)** — arXiv:2611.05798, 2026.
  - Audits whether weight readers recognize represented functions when function-preserving neuron permutations and positive ReLU rescalings change raw tensor coordinates.
  - A useful replication and evaluation reference for claims about LLM weight understanding.

- **[Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?](https://arxiv.org/abs/2612.04093)** — arXiv:2612.04093, 2026 (preprint).
  - LLM editors try to fix 65 faulty domain classifiers (ResNet-18, DistilBERT, MLP) by editing their weights, while labeled examples, tool access and fault disclosure are varied.
  - Citation status: cites the starter blog (Takehi et al., 2026) in its references.
  - [Code and data](https://github.com/HeartyHaven/Bench-DoReMi)
  - Caveat: small classifiers with constructed faults, one run per editor and condition; not independently reproduced.

- **[Weight-Space Programming for Medical Imaging: Do We Still Need Training Data?](https://arxiv.org/abs/2611.12066)** — arXiv:2611.12066, 2026 (preprint).
  - Evaluates language-model-written CNN weights on seven medical-imaging classification tasks, with trained-network and zero-shot baselines.
  - [Code, prompts, weights, and results](https://github.com/MaximilianLindholz/weight-space-programming-medical)
  - Caveat: small CNNs and task-specific datasets; this is a preprint, not a peer-reviewed publication.

- **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432)** — arXiv:2612.41432, 2026 (preprint).
  - Reports language-model-written, repeatedly applied transformer weights for algorithmic tasks, with released weights, prompts, and runnable demos.
  - [Code and artifacts](https://github.com/mbzuai-oryx/LoopedWSP)
  - Caveat: results are reported by the authors; independent replication is separate evidence.

## Papers Citing the Starter Blog

The following papers or preprints are candidates for this section because public manuscript text, repositories, or project documentation cite or discuss the starter blog.

| Paper | arXiv / venue | How it relates |
| --- | --- | --- |
| [Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114) | arXiv:2611.18114 | Related concurrent approach; public project documentation distinguishes iWSP from the MIT CSAIL Sparks blog. |
| [WeightCode: Installing New Capabilities into Neural Networks via Weight Programming](https://arxiv.org/abs/2611.25476) | arXiv:2611.25476 | Cites the Sparks of Weight-Space Programming blog as related direct weight-editing work. |
| [Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?](https://arxiv.org/abs/2612.04093) | arXiv:2612.04093 | Cites the Sparks of Weight-Space Programming blog as prior work on LLMs editing network weights directly. |

> Before adding a citation row, verify it in the paper PDF or arXiv source rather than relying only on a blog, README, GitHub summary, or model card.

## Empirical Evaluations and Replications

- **[Generalization, Explainability and Limitation of Weight-Space Programming](https://arxiv.org/abs/2611.37841)** — Ali Sharifi-Zarchi and Amir Bahmani, arXiv:2611.37841, 2026 (preprint).
  - Introduces WEBench, a 210-task benchmark spanning network construction, repair, merging, compression, and verification.
  - [Benchmark tasks, harness, and reported results](https://github.com/StanfordBioinformatics/WEBench)
  - Caveat: benchmark conclusions are those reported by the preprint; inspect task definitions and scoring criteria when comparing results.

- **[Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?](https://arxiv.org/abs/2611.38097)** — Xinye Yang, Yuli Wang, and Harrison Bai, arXiv:2611.38097, 2026 (preprint).
  - Re-examines weight edits for reasoning models and separates newly solved problems from answers recovered by changing decoding behavior.
  - [Paper project, outputs, and analysis code](https://github.com/Yangxinyee/steering-out-of-the-loop)
  - Caveat: a preprint's evaluation and conclusions should be read alongside its released protocols and baselines.

- **[Initial Controlled Studies of Weight Space Programming in Biological Foundation Models](https://arxiv.org/abs/2612.02470)** — Daanish Qureshi et al., arXiv:2612.02470, 2026 (preprint).
  - Tests weight edits and network construction on biological foundation-model tasks, with explicit simple baselines and released experiment records.
  - [Code, prompts, logs, and edits](https://github.com/daanishaqureshi/weight-space-biology)
  - Caveat: the authors describe these as initial controlled studies and do not claim new biological findings.

## Projects and Open Artifacts

- **[AHA: Weight-Space Programming Without LLMs](https://github.com/Eppy-EpHard/AHA)** — project and experiment artifacts, 2026.
  - Builds rank-one weight edits from a model's own sampled outputs and a linear program, without an external language model or gradient-based training.
  - [Project write-up](https://haithamb.github.io/aha/)
  - Status: the repository presents this as a project/blog release; do not treat it as a peer-reviewed paper.

## Weight-Space Representation and Weight Reading

- **[Permutation Equivariant Neural Functionals](https://arxiv.org/abs/2302.14040)** — Allan Zhou et al., NeurIPS 2023.
  - Neural layers for processing weights while respecting permutation symmetries.
  - [Code](https://github.com/AllanYangZhou/nfn)

- **[Neural Functional Transformers](https://arxiv.org/abs/2305.13546)** — Allan Zhou et al., NeurIPS 2023.
  - Attention-based permutation-equivariant models over weight spaces.
  - [Code](https://github.com/AllanYangZhou/nfn)

- **[Equivariant Deep Weight Space Alignment](https://arxiv.org/abs/2310.13397)** — Aviv Navon et al., ICML 2024.
  - Learns network alignments under permutation symmetries, relevant to comparing parameter representations.
  - [Code](https://github.com/AvivNavon/deep-align)

## Weight Generation and Constructed Networks

- **[HyperNetworks](https://arxiv.org/abs/1609.09106)** — David Ha, Andrew Dai, and Quoc V. Le, 2016.
  - Generates the weights of another network with a learned weight generator.

- **[Parameter Prediction for Unseen Deep Architectures](https://arxiv.org/abs/2110.13100)** — Boris Knyazev et al., NeurIPS 2021.
  - Predicts parameters for unseen architectures from architecture graphs.
  - [Code and dataset](https://github.com/facebookresearch/ppuda)

- **[Thinking Like Transformers](https://arxiv.org/abs/2106.06981)** — Gail Weiss, Yoav Goldberg, and Eran Yahav, ICML 2021.
  - Introduces RASP for expressing computations that can be compiled into attention-style mechanisms.

- **[Tracr: Compiled Transformers as a Laboratory for Interpretability](https://arxiv.org/abs/2301.05062)** — David Lindner et al., NeurIPS 2023.
  - Compiles readable programs into transformer weights with known structure.
  - [Code](https://github.com/google-deepmind/tracr)

- **[Learning Transformer Programs](https://arxiv.org/abs/2306.01128)** — Dan Friedman, Alexander Wettig, and Danqi Chen, NeurIPS 2023.
  - Learns constrained transformers that can be converted into human-readable programs.
  - [Code](https://github.com/princeton-nlp/TransformerPrograms)

## Related Model Editing

These papers are useful baselines or mechanisms, but their algorithms are generally not direct LLM weight-programming claims.

- **[Locating and Editing Factual Associations in GPT](https://arxiv.org/abs/2202.05262)** — Kevin Meng et al., NeurIPS 2022.
  - Localizes factual associations and updates them through targeted feed-forward weight edits.
  - [Code](https://github.com/kmeng01/rome)

- **[Editing Models with Task Arithmetic](https://arxiv.org/abs/2212.04089)** — Gabriel Ilharco et al., [ICLR 2023](https://openreview.net/forum?id=6t0Kwf8-jrj).
  - Forms and combines task vectors from fine-tuned weight differences.
  - [Code](https://github.com/mlfoundations/task_vectors)

## Citation Status

The starter blog is a 2026 release, and the field is advancing rapidly. The collection therefore separates:

1. **Directly cited by the blog or released experiment notes** — links and data from the original release.
2. **Papers that cite the blog** — papers with a verified reference in the PDF, arXiv source, or bibliography.
3. **Related papers** — foundational or comparable work that does not necessarily cite the blog.

Record verification evidence in every pull request. For a paper, cite:

- Official arXiv or venue page
- PDF or arXiv source reference section
- Exact title and year
- Whether it cites the blog, uses weight-space programming terminology, or is only foundational/related

## Contributing

We especially welcome paper additions and corrections.

Please open a pull request that:

- Adds one paper per entry or organizes several under the appropriate heading
- Links the paper's official arXiv, conference, or journal page
- Links code or released artifacts only when relevant
- States whether it cites the starter blog, performs direct weight-space programming, or is related work
- Distinguishes a preprint from a peer-reviewed publication
- Records limitations and whether results have been independently reproduced

**Good proposal format**

```markdown
- **[Paper title](official-url)** — Authors, venue/year.
  - One-sentence summary of the contribution.
  - Citation status: cites the starter blog / does not cite the blog / foundational relation.
  - [Code or artifact](url), if available.
  - Key limitation or evidence caveat.
```
