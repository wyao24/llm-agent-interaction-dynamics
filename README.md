# LLM Agent Interaction Dynamics

A research repository for studying **how internal latent representations and observable text diverge during multi-agent LLM interactions**, with an emphasis on **quantitative measurement, probing, and dynamical systems framing**.

This project is currently notebook-driven and explores two linked questions:

1. **Measurement question:** Do latent states encode agent opinions more faithfully than generated text?
2. **Dynamics question:** How do opinion trajectories evolve under LLM-mediated interaction rules versus classical baselines (e.g., DeGroot-style updates)?

The current experiments and notes indicate that latent-state probes can outperform lexical sentiment baselines (VADER) for recovering underlying numeric opinions, suggesting that part of the inconsistency may arise in output projection from latent space to tokens.

---

## Research Motivation

In multi-agent LLM systems, “what the model internally represents” and “what the model says” are not necessarily equivalent. That gap matters for:

- interpretability,
- reliability of text-only evaluations,
- and alignment of simulated agent behavior in social/market-like settings.

This repository studies that gap as a **quantitative estimation problem**:

- Ground-truth latent opinion variable: \(m \in [0,1]\)
- Observations:
  - generated text,
  - hidden-state embeddings (typically last-layer representations)
- Goal: compare estimators \(\hat m\) derived from text vs latent states

---

## Core Experimental Themes

### 1) Latent-vs-Token Opinion Recovery

Primary setup (from the LV notebooks):

- Generate synthetic samples across **5,001** uniformly spaced opinion values \([0,1]\), with persona-conditioned prompting.
- Run Llama-3.2-3B generation.
- Build two estimator families:
  - **Text baseline:** VADER compound sentiment, normalized to \([0,1]\)
  - **Latent probe:** supervised regressor from hidden states to opinion
- Compare estimation quality using MAE-oriented metrics (including signed error variants in later notebooks), variance, and CV procedures.

Observed direction in notes/report artifacts: latent probes tend to have smaller error than VADER-based text estimates.

### 2) Probing Model Variants and Validation

The probing pipeline evolves across notebooks with:

- Ridge / RidgeCV baselines,
- 10-fold CV and train/test isolation variants,
- statistical testing notes (t-test),
- MLP and XGBoost with Bayesian hyperparameter sweeps,
- experiment tracking through Weights & Biases.

This progression is useful for quantitative researchers who want to move from simple linear probes to more expressive nonlinear estimators while controlling variance and overfitting.

### 3) Collision / Divergence Diagnostics

The collision notebook explores whether nearby starting conditions (including forced equal opinions) can still produce layer-level divergence and downstream textual mismatch, motivating additional analysis of where inconsistency appears in the generation stack.

### 4) Dynamical-System Framing of Interactions

`LLM_Dynamics_Model.ipynb` examines multi-agent interaction dynamics and compares LLM-updated trajectories with DeGroot-like updates in controlled settings (including 2-agent toy dynamics), with logging/plotting infrastructure for trajectories and sentiment evolution.

---

## Repository Structure

```text
.
├── notebooks/
│   ├── LLM_Dynamics_Model.ipynb
│   ├── LV_test_(23_3).ipynb
│   ├── LV_test_3_(9_3).ipynb
│   └── LV_test_collision_(9_3).ipynb
├── reports/
│   └── LLM_Dynamics.pdf
├── docs/
│   └── Inspiration presentation.pptx
└── INVENTORY.md
```

---

## Reproducibility and Execution Notes

Because the project is in an exploratory stage, execution is notebook-centric rather than package-centric.

### Typical dependencies used in notebooks

- `transformers`, `torch`, `numpy`, `pandas`, `scikit-learn`, `scipy`
- `vaderSentiment`
- `xgboost`
- `wandb`
- `huggingface_hub`
- (for interaction simulations) `camel-ai`, `matplotlib`, and OpenAI-compatible clients for Ollama endpoints in some cells

### Data/artifact expectations inside notebooks

Some evaluation cells expect local run outputs such as:

- `runs/diagnostic_llama/text_data_llama.csv`
- `runs/diagnostic_llama/latent_states_llama.npy`
- `runs/crossing_test/crossing_data.csv`
- `runs/crossing_test/crossing_latents.npy`

If these artifacts are absent, you should rerun generation/extraction cells or adapt paths.

### Practical guidance for quantitative users

- Treat notebook outputs as **research logs**, not finalized benchmarks.
- Use fixed random seeds and explicit split logic for comparability.
- Prefer CV summaries (mean ± dispersion) over single split performance.
- Keep token-based and latent-based estimators evaluated on identical sample partitions.

---

## How to Navigate as a Quant Researcher

1. **Start with conceptual context:**
   - `reports/LLM_Dynamics.pdf`
   - `docs/Inspiration presentation.pptx`
2. **Replicate baseline latent-vs-token comparison:**
   - `notebooks/LV_test_(23_3).ipynb`
3. **Replicate expanded model-selection workflow:**
   - `notebooks/LV_test_3_(9_3).ipynb`
4. **Inspect divergence/collision analysis:**
   - `notebooks/LV_test_collision_(9_3).ipynb`
5. **Explore interaction dynamics and mechanistic toy models:**
   - `notebooks/LLM_Dynamics_Model.ipynb`

---

## Recommended Next Steps (Quant-Focused)

To make this repository publication-grade for quantitative work:

- **Standardize datasets and splits**
  - Introduce versioned dataset manifests and deterministic split indices.
- **Unify evaluation protocol**
  - Single metrics module for MAE, signed error, calibration, and uncertainty summaries.
- **Formalize statistical inference**
  - Pre-register primary comparisons; add bootstrap CIs and multiple-comparison controls when sweeping models.
- **Promote code out of notebooks**
  - Move generation, feature extraction, and evaluation into `src/` modules + CLI entrypoints.
- **Add experiment registry**
  - Track run config hashes, model versions, and artifact lineage for full reproducibility.

---

## Current Status

This repository is an **active research workspace** with meaningful early quantitative evidence and multiple experiment variants, but it is not yet packaged as a stable benchmark suite. The strongest current value is in its probing workflows, diagnostics, and hypothesis trail across notebooks and report materials.
