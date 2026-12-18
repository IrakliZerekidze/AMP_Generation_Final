# Organism-specific AMP classification and generation

Bachelor's project, Free University of Tbilisi — also the final project for a generative
models course (Stanford CS236 materials).

**Authors:** Gvantsa Vakhtangishvili and Irakli Zerekidze (pair project — we present and
hand in together).
**Supervisor:** Luka Jincharadze.
**Status:** Week 16 of the course. Classifier-reading phase complete; generative half in
progress. The Phase 1 paper was nominally due Week 15 and is not written yet.

This file is the orientation document for a new session (human or agent). It says what the
project is, what the course requires, what we have read, what we concluded, and what comes
next. Working rules, deck specs and design constraints live in
`claude/project-brief.md` inside the Claude project — read that too before touching a deck.

---

## 1. What the project is

### The problem

Antibiotic resistance. Antimicrobial peptides (AMPs) are a candidate answer: short peptides
that kill bacteria, with a different mechanism from small-molecule antibiotics.

### What we are building

Two halves, joined:

1. **A classifier** for antibacterial activity against a *named organism*, plus hemolysis
   (is it toxic to blood cells) and proteolytic stability (does it survive in serum).
2. **A conditional generator** on top of it that writes new peptide sequences satisfying all
   three criteria at once — and then an honest measurement of how genuinely *novel* those
   sequences are, rather than memorised copies of the training data.

The title was settled in December 2026 as **"Organism-specific AMP classification and
generation"**, replacing an earlier "AMP classification and organism-specific regression".

### The data source

**DBAASP** — the Database of Antimicrobial Activity and Structure of Peptides. Chosen over
DRAMP. Two facts make it central:

- DBAASP V4 (*Nucleic Acids Research*, gkag1050, 31 Oct 2026) now ships **systematic SMILES**
  for most structurally defined entries: >25,000 entries, 8,287 chemically modified, 3,324
  cyclic, 5,690 with nonproteinogenic residues, 1,896 with terminal modifications, >600
  nonproteinogenic monomers, >500 terminal modification groups.
- It is **maintained in Tbilisi**, at the Ivane Beritashvili Center of Experimental
  Biomedicine (Pirtskhalava, Vishnepolsky, Grigolava, Chubinidze, Alimbarashvili). Terms
  permit unrestricted download and redistribution with attribution.

### The thesis, in one sentence

Build the first organism-conditioned AMP generator in a **chemical** representation — because
every organism-conditioned generator published works on the plain 20-letter amino-acid
alphabet, while DBAASP now ships SMILES for thousands of chemically modified peptides — and
evaluate it with the first real specificity audit and the first real memorization audit in the
field, against a genetic-algorithm baseline nobody has ever published.

---

## 2. The course requirement and the supervisor's extra task

### The course (CS236-based generative models)

A professor-defined, two-phase research project: **a proposal paper first, then execution**.
`Final Project Guide.pdf` in the project files is the official guide. We handed in a Week 10
progress report; the first document was meant to cover everything through Week 11.

### The supervisor's additional assignment

Beyond the common course assignment, the supervisor set us a deeper reading task: survey the
AMP classifier literature and map out **which models exist and what the real design choices
are**. Every paper analysis and every slide deck maps onto the eight axes he named, so the
papers become comparable:

```
data · negatives · model · clustering · task · peptide representation · analyses · metrics
```

Weeks 6–12 were **classifiers only**, by his instruction. That instruction is now superseded —
generators are live as of Week 16. Decks 1–3 were built under the old instruction, which is
why their coverage of generative halves is deliberately thin.

### SOAMP — the in-house baseline

`AMP_Classification.pdf` is **the supervisor's own prior work**, SOAMP, which he is actively
improving in parallel. Treat it as the in-house baseline, not as an outside paper. Criticism
of it should be specific, actionable, and paired with why the choice was reasonable.

SOAMP in brief: binary, MIC-thresholded (≤32 µM active, ≥128 µM inactive, **middle excluded**).
SMILES in (RDKit descriptors or frozen PeptideCLM), species name in. 24,630 pairs over 12,371
peptides but only **3 organisms**. Four clustering methods that barely agree (all pairwise
ARI ≤ 0.124). Production split is a Morgan–Tanimoto ≥ 0.8 **OR** sequence identity ≥ 60% union
graph → Leiden → 673 clusters. 2 tokens + 1-layer 4-head self-attention. Best cell 0.835 AUROC.
Data is **84.2% active**, so always-predict-active already scores 82.0% accuracy — models beat
the baseline on AUROC only.

Two open items on SOAMP we raised and have not closed:

- **The 34% leakage figure.** Reported results use the QMAP split, in which 34.0% of test
  peptides have a ≥0.9 similarity neighbour in train. This is incompatible with QMAP's own
  protocol, which post-filters such peptides. Most likely cause: Leiden optimises modularity
  rather than enforcing the edge constraint, so SOAMP's union graph has the hole QMAP's
  post-filter closes. **One measurement settles it.**
- **PeptideCLM is 44M parameters, not 23M** — "23M" names the pretraining corpus. SOAMP's
  representation slide has the label wrong.

---

## 3. What we have read so far

Three decks and a stack of analysis documents. Everything below has been read in full unless
marked otherwise.

### Phase A — classifiers and predictors (weeks 6–12, complete)

| Paper | What it is | Where our analysis lives |
|---|---|---|
| **Termini** | SMILES → molecular graph → species-specific Chemprop D-MPNN. Classification, MIC regression, toxicity, from DBAASP. 15 species × 10 folds = 150 classifier networks. 120 peptides synthesised, 111 active — strongest wet-lab evidence in the survey | Deck 1 (48 slides) |
| **SOAMP** | The supervisor's own classifier. See §2 | `claude/weeks-6-11-deck.md` |
| **QMAP** | Homology-aware MIC/HC50 benchmark; SOAMP's data source | `claude/qmap-peptideclm-analysis.md` |
| **PeptideCLM-1 / -2** | The chemical representation SOAMP actually uses, and its 3×3 scaling grid. **No decoder exists** — nine BERT encoders, generation named only as future work | `claude/qmap-peptideclm-analysis.md`, `claude/amphgt-peptideclm2-correction.md` |
| **AmpHGT** | Heterogeneous graph over atoms/fragments/residues. Deliberately declines CD-HIT; uses a *chemistry* holdout instead. CC BY-NC-ND — **no adapted figures** | Deck 3, `claude/qmap-peptideclm-analysis.md` |
| **PathoMIC** | Cross-species MIC regression, 74,751 records / 11,125 peptides / 424 species. Organism representation is the subject: Wikipedia text via PubMedBERT, plus an NCBI taxonomy DAG via GCN, with **two negative controls** (Shuffle, GNN-RI) | `claude/classification-paper-candidates.md` |
| **CARP** | Joint binary + per-organism MIC. No organism representation, no cluster split. Its transfer gain traced to 84% peptide overlap between organisms. Value: the leakage demonstration and its 4×5 negative-sampling sweep | `claude/carp-tsamp-analysis.md` |
| **tsAMP** | Organism-conditioned binary potency over 33 species + 279 strains. Organism = mean ESM-1v embedding over the strain's proteome. **CD-HIT 40% cluster split, BLASTP-verified.** Sequence-only, canonical-only | `claude/carp-tsamp-analysis.md` |
| **AMPBench-MT** | Homology-controlled multi-endpoint benchmark. Classification part only | `claude/ampbench-mt-analysis.md` |
| **APEX** | Multi-task strain-specific MIC over 34 strains; one output head per strain, no organism encoder | `claude/amp-drugs-approved-analysis.md` |
| **ApexOracle** | SELFIES + genome (Evo2) + text conditioning, 5,632 strains, predictor-guided discrete diffusion. Considered and not chosen for deck 2 — **no peptide clustering at all** | `claude/apexoracle-analysis.md` |

### Phase B — generators (week 16, current)

Five picked, then settled into **the six** for the supervisor meeting. Full analysis in
`claude/generative-papers-analysis.md`.

| # | Paper | Why it is in the set |
|---|---|---|
| 1 | **ApexOracle** | The only generator that is organism-conditioned *and* chemical. Our generator-side baseline |
| 2 | ***Cell* 2025 antibiotics** | Existence proof that graph generation with message passing works for antibacterials, with wet lab and mice. Also our control condition: per-organism scorer + filter |
| 3 | **PepALD** (AAAI 2027) | The residue-level chemical middle path — HELM monomers, frozen Uni-Mol embeddings, covalent graph, explicit ring closure |
| 4 | **AMPGAN v3** | **The motivation.** DBAASP + species conditioning + non-canonical alphabet — and the negative result that conditioning failed at the bench |
| 5 | **PepTune** (ICML 2025) | **The one we can actually run.** Apache-2.0, our PeptideCLM vocabulary, multi-objective MCTS guidance |
| 6 | **Termini** | In-house pipeline baseline. Best end-to-end system, canonical-only generator — the gap we fill |

Reserve bench (cite, do not present): AMP-RL, OmegAMP, MOG-DFM, ProT-Diff, Kaushal et al.,
Kwak et al., CVAE-BIO, PeptideCLM-2, Sidorczuk et al.

---

## 4. What we concluded — the four gaps

These are the findings. They are what the paper argues.

**Gap 1 — nobody conditions a chemical-representation generator on an organism.**
Every organism-conditioned AMP generator found works on the 20-letter alphabet. AMPGAN v3 comes
closest with a 48-token alphabet and is still not chemical. The data exists in DBAASP V4 and no
generator uses it. Stated as a 2×2:

| | 20-letter or physicochemical | Chemical (SMILES / HELM / monomer) |
|---|---|---|
| **Uses DBAASP** | AMPGAN v3, OmegAMP, AMP-RL | **— empty —** |
| **Does not use DBAASP** | KPPepGen, ProT-Diff, MOG-DFM, HydrAMP | PepTune, PepINVENT, PepALD |

**Gap 2 — organism conditioning has never been shown to work.** AMPGAN v3 synthesised 5
peptides, 2 were active, and **neither inhibited the species it was conditioned on**. The
pathogen-context paper measures a specificity ratio of **1.075** — conditioning moves the
output distribution about 7% — and finds its free-text slot moves outputs 3–4× more than its
genome slot, suggesting the model reads *words about* pathogens rather than biology. Nobody has
run the obvious experiment: generate for A, score on A *and* B, report the off-target rate.

**Gap 3 — novelty audits use the wrong metric.** Standard practice is "share of generations not
exactly matching the reference set", which returns 98–99.99% trivially. Hard evidence it hides
memorisation: Kaushal et al. got **validity 0.9977 with novelty 0.0198** on ~1,000 canonical
SMILES — near-total memorisation that looks healthy on every reported metric. GP-MolFormer
reports novelty 0.167 at 10B samples. **No AMP paper reports a Tanimoto-based memorization
audit on chemical structures** — which a SMILES pipeline gives us free.

**Gap 4 — no modern deep generative AMP paper benchmarks against a tuned genetic algorithm.**
In the molecule world a plain GA wins (MOL_GA 14.708 vs REINVENT 14.196 on PMO). Note the
narrowing: evolutionary AMP design *predates* deep learning (*PLOS Comput. Biol.* 2013), so the
defensible claim is about modern deep papers specifically — cite 2013 as the lineage we revive.

**Why these are one project.** A chemical representation is what makes organism conditioning
worth doing (non-canonical residues and terminal modifications are the route to both protease
resistance and species selectivity, and only a chemical representation expresses them); it is
also what makes a Tanimoto memorization audit possible; and the GA baseline is what makes any
claim about the generator credible.

**The cleanest statement of our contribution.** Termini is the best *pipeline* and an
unremarkable *generator* — its generator emits canonical amino-acid tokens decoded through the
ESM-2 LM head, and chemistry enters afterwards as a four-way cap enumeration. Our contribution
is precisely the move Termini did not make: **push the chemistry and the organism from the
scoring side into the generating side.**

---

## 5. The combined design

Everything here fits free Colab.

```
DBAASP V4 SMILES ──► CHUCKLES / PepFoundry ──► randomised-SMILES augmentation
  (native, no conversion)  (residue↔atom bridge)      (anti-memorisation)
         │
         ├──► CLASSIFIERS (ours): activity · hemolysis · stability-proxy
         │         ├──► as sampling-time guidance  (MOG-DFM mechanism)
         │         └──► as post-filter cascade     (novelty gate placed EARLY)
         │
         └──► GENERATOR: PepMDLM/PepTune masked diffusion, PeptideCLM vocabulary
                   + FiLM organism conditioning  (AMPGAN v3)
                   + classifier-free guidance, averaged null prompt  (KPPepGen)
                        ▼
              EVALUATION: specificity audit · memorization audit · GA baseline
```

| Layer | Choice | Borrowed from |
|---|---|---|
| Data | DBAASP V4 native SMILES | DBAASP V4 (NAR 2026) |
| Representation | Peptide SMILES in the PeptideCLM 586-token vocabulary, CHUCKLES as the residue↔atom bridge | PepTune + PepINVENT/PepFoundry |
| Augmentation | Randomised (non-canonical) SMILES; canonical kept only for dedup | Kaushal et al. |
| Generator | PepMDLM/PepTune masked diffusion, Apache-2.0 | PepTune |
| Organism conditioning | FiLM on a species embedding + classifier-free guidance with averaged null prompt. Per-strain LoRA is the fallback | AMPGAN v3 + KPPepGen |
| Multi-objective | Pareto-MCTS over unmasking steps, our three classifiers as reward heads | PepTune + MOG-DFM |
| Negatives | DBAASP inactives (MIC ≥128) primary, length-matched UniProt secondary; MMseqs2 90% near-duplicate removal | Sidorczuk et al.; OmegAMP |
| Split | MMseqs2 30–40% identity **and** an ECFP split, reported side by side | PepBenchmark; pathogen-context paper |
| Post-filter | 10-stage cascade, **novelty gate placed before the predictor cutoff** | our decision, deviating from published practice |

**The third property is the weak leg.** Activity and hemolysis are fine (DBAASP has the data;
HemoPI-2 is pip-installable). **Proteolytic stability has neither usable data nor a free
predictor** — DRAMP 4.0 ships 110 stability entries. Our answer: make it a **rule-based
descriptor** (counted protease cleavage sites, D-amino-acid and non-canonical content, terminal
modifications — all recorded in DBAASP), stated openly as a limitation. Claiming a learned
stability predictor on 110 records is the easiest thing for a reviewer to attack.

**String or graph?** Graphs *encode* cheaply and *generate* expensively — generating a graph
means deciding every possible edge, so cost grows with the square of the atom count. Our own
RDKit measurement: 8.35 heavy atoms per in-chain residue, so a 25-mer is 210 atoms and 44,100
edge variables — already past where DiGress was measured to degrade. The answer is a
**residue-level** graph (25 nodes, 625 edge variables, ~70× smaller), which PepFoundry already
emits. Atom-level graph diffusion is viable for short AMPs and breaks exactly where the
interesting ones live.

---

## 6. Next steps

In order.

1. **Write the Phase 1 paper.** It is overdue (nominally Week 15). `claude/generative-papers-analysis.md`
   §1, §4 and §6 are its spine.
2. **Run the supervisor meeting** on the six generative papers. Three decisions to put to him:
   - Which contribution is the headline — the chemical-representation generator, or the audit?
     The paper's spine changes with the answer.
   - PepTune off the shelf (fast, honest, Apache-2.0) or our own small decoder (slower, more
     ours)? **Recommendation: both** — PepTune as the Week 16 baseline, our own as the Week 19
     extension.
   - Does the specificity audit replace or supplement the memorization audit as deliverable 3?
3. **Week 16 baseline: run PepTune.** Apache-2.0 weights, pretrained on 11M peptide SMILES, our
   vocabulary. Working tomorrow. Present it as a baseline, not a result.
4. **Settle the SOAMP 34% question.** One measurement.
5. **Get PepSMILES.** The DBAASP team's own sequence-to-SMILES converter, built for exactly the
   annotations our data carries. Almost certainly a better fit than p2smi or Pept-X. Full text
   not yet retrieved.
6. **Check DBAASP V4's genome-informed strain-specific prediction service.** It is a baseline we
   would have to beat and should not discover late.
7. **Week 19 extension: residue-graph generation.** A graph-classifier-guided genetic algorithm
   over CHUCKLES residues is the version that will finish — it is the graph-based generator we
   wanted, needs no GPU, has a *Cell* 2025 precedent, and *is simultaneously the GA baseline of
   gap 4*. One build delivers both the control and a graph-driven design method.

---

## 7. What is in this project

### Papers (PDFs)

| File | What it is |
|---|---|
| `AMP_Classification.pdf` | **SOAMP** — the supervisor's own deck. In-house baseline |
| `termini.pdf` / `Termini.pdf` | The Termini paper, and (capital T) **the user's own notes** on it |
| `generaciuli 1.pdf` | Landscape survey + the Georgian-language project description |
| `Final Project Guide.pdf` | The course's project guide |
| `qmap.pdf` | QMAP — homology-aware MIC/HC50 benchmark |
| `2024.08.09.607221v2.full.pdf` | PeptideCLM-1 |
| `2026.01.06.697994v3.full.pdf` | PeptideCLM-2 |
| `AmpHGT.pdf` | AmpHGT (CC BY-NC-ND — no adapted figures) |
| `2507.07862v1.pdf` | ApexOracle |
| `AMPBench-MT.pdf` · `APEX.pdf` · `PathoMIC.pdf` · `tsAMP.pdf` · `CARP.pdf` | As named |
| `2606.14510v2.pdf` | PepALD |
| `nihms-2127187.pdf` | *Cell* 2025 antibiotics |

### Analysis and planning documents

| File | What it is |
|---|---|
| `claude/project-brief.md` | **Read first.** Working rules, deck specs, design system, academic standards |
| `claude/generative-papers-analysis.md` | The generative half — the six papers, the four gaps, the combined design, the meeting brief |
| `claude/classification-paper-candidates.md` | Lecturer's feedback and the replacement-paper assessment; PathoMIC in full |
| `claude/carp-tsamp-analysis.md` | CARP and tsAMP; the mechanism argument for the chemistry axis |
| `claude/qmap-peptideclm-analysis.md` | Deck 2's analysis: QMAP + PeptideCLM-1/-2 + AmpHGT |
| `claude/apexoracle-analysis.md` | ApexOracle — considered and not chosen for deck 2; a full generative analysis already paid for |
| `claude/ampbench-mt-analysis.md` · `claude/amp-drugs-approved-analysis.md` · `claude/amphgt-peptideclm2-correction.md` | As named |
| `claude/deck2-slide-plan.md` · `claude/deck3-slide-plan.md` · `claude/termini-predictors-slide-plan.md` | Deck plans |
| `claude/*-speaker-script.md` | Per-slide speaking scripts |
| `claude/parked-slides.md` | Slides cut but kept |
| `claude/weeks-6-11-deck.md` | Notes behind the Weeks 6–11 progress deck |

### Decks

| Deck | Link |
|---|---|
| **Termini: the predictor half** (48 slides) | https://claude.ai/artifact/N16kZaHf7VN7eoKFVonvhu |
| **Weeks 6–11 progress** | https://claude.ai/artifact/9ZkDvqY1RGfkKLMTW6moKw |
| **Representation and clustering: SOAMP's open questions** (69 slides, 13 sections) | https://claude.ai/artifact/AAFpvz67u1ZvcftJvGbNX6 |

All three are Claude Slides artifacts. To revise one, pass its URL or slug to the Artifact tool
rather than creating a new deck.

---

## 8. How we work

Condensed from `claude/project-brief.md` — that file is authoritative.

**Per-paper workflow.** Read the whole paper → write `claude/<paper>-analysis.md` into the
project → build the deck from that analysis → then the script, assembled from the deck's own
slide notes. From deck 2 onward **Claude owns the critical analysis**; the analysis document
replaces Gvantsa's notes, it does not wait for them.

**What "analysis" means here.** Not a summary. The useful output is what the paper does not say
about itself: recompute what it reports, find the missing baseline, check what the split
actually protects, check class balance against the headline metric, look for silent difficulty
reduction, look for independent convergences between papers. Deck 2's best finding was a
**subtraction of two cells in AmpHGT's own ablation table** that the paper never performs.

**The FLAG convention.** A plain slide or paragraph is **what the paper says**. An amber **FLAG**
box is **our own reading, calculation or objection**. Never blur the two. If a flag turns out to
be wrong, withdraw it **in place** and say so — a withdrawn flag stays visible as a withdrawal
rather than being quietly deleted.

**Academic standards.** Do not reuse the papers' figures — Termini forbids reuse without
permission and AmpHGT is CC BY-NC-ND. Draw every visual from scratch and cite the figure or
table number so it can be cross-checked. **Never invent a number**: where a paper reports no
value, draw a band labelled "exact value not reported". Verify a search snippet against the
paper before flagging anything on it — one deck 2 flag was wrong for exactly that reason.

**Language and register.** Reply in English even when Gvantsa writes in Georgian. Simple
language, always — but ML terminology is expected and wanted (task type, representation,
architecture, splits). Keep the prose plain, not the content. Decks are for a supervisor /
research meeting and must be understandable to someone who is not a biologist and knows nothing
about the project — which means *more* detail, not less.

**When the user and the documents disagree,** say so and follow the documents. When a project
document is edited, update the matching deck in the same turn, without being asked.