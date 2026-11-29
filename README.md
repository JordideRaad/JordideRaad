### Hi, I'm Jordi 👋

**Population geneticist building reliable, evaluated AI workflows for biology and conservation.**

I've spent 8+ years in conservation genetics: genetic management of captive breeding programmes, biobanking, and the full NGS chain from DNA extraction and library prep (WGS, ddRAD, Nanopore) to analysis and management advice. I now combine that domain knowledge with data engineering and AI system design.

My guiding question:

> *How can AI systems perform complex biological workflows reliably, transparently and with appropriate scientific oversight?*

My working principle: **code does the maths, AI checks and explains, a scientist decides.**

---

### Featured projects

#### 🧬 [ConsGen Scientific Agent Framework](https://github.com/JordideRaad/ConsGen-Scientific-Agent-Framework)
A scientific agent framework for conservation genetics that combines software engineering practices with a scientific layer: labelled choices, planted-error evals, independent scientific review and human approval. The workflow is designed to be reusable for other scientific code. Its first tool is a **genomics QC assistant** for population-genomic data: sample-sheet validation, variant and sample QC, kinship and replicate checks, PCA, and a PDF report with full provenance.

- **Connected to LLMs through MCP:** a read-only MCP server gives an LLM client five tools to inspect a finished QC report, its statistics and its provenance, confined to the folders it is given. Contract tests check it without an LLM.
- **Evaluated, not assumed:** an eval suite of planted errors on simulated data. Undeclared duplicates and sample swaps between groups: 100% caught. Contamination: 70% (10%) to 100% (30%) caught. Clean data: 3.3% of samples with a false-positive flag.
- **Checked on real data:** on the full SNP set of a published ddRAD study, the kinship values match the authors' published matrix (Pearson r = 1.000 over 9,870 pairs). There is no truth file, so this is not a catch rate.
- **Scientific oversight built in:** every analytical choice labelled as decision, standard practice, assumption or parameter; an independent scientific-review step; human approval before any result is used.
- *Python · PLINK 2 · MCP · pytest · Claude Code*

#### 🧊 [Synthetic Biobank](https://github.com/JordideRaad/biobank-data-quality)
A relational data model, Python data generator and PostgreSQL database for a conservation biobank: animals, species, samples, storage and Material Transfer Agreements. A clean dataset and a deliberately corrupted copy with a logged ground truth of 14 error types; constraints guard the clean data, and SQL validation queries find every injected error type.

- *Python · PostgreSQL · SQL · data quality*

#### 🧪 Genome assembly & population-genomics pipeline *(coming soon)*
The Bash pipelines from my PhD, rebuilt as 16 tested, configurable steps: genome assembly and annotation, read mapping, variant calling, population structure, PSMC, phylogenomics and introgression tests. Fail-early checks, atomic outputs, tool-version logging, and ShellCheck and bats tests in CI. Being reviewed for scientific rigour before release.

- *Bash · Linux/HPC · bats · ShellCheck*

---

### How the building blocks of an AI system fit together

I made this figure to explain agentic systems to biologists:

![How the building blocks of an AI system fit together](assets/ai-system-building-blocks.png)

---

### Toolbox

**Analysis and engineering:** Python · R · SQL (PostgreSQL, SQLite) · Git · pytest · Bash
**Genomics:** PLINK 2 · Stacks · ddRAD and WGS workflows · population genetics, kinship and inbreeding
**AI systems:** Claude Code · skills and tool calling · MCP servers · evaluation design
**Domain:** conservation breeding programmes · biobanking · genetic management

---

### Get in touch

My LinkedIn and ORCID links are in my profile details. Based in Antwerp, Belgium.
