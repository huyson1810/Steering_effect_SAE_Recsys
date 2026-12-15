# Steering Effect of SAE-based latent features on Recommender Systems — Findings

Findings for the paper "**Are We Really Validating Sparse-Autoencoder Feature Interpretations in Recommender Systems via Steering?**" at **ECIR 2027**, testing whether SAE (sparse autoencoder) steering is a valid way to "validate" neuron labels in recommender systems. Each figure ships as both `.png` (quick viewing) and `.pdf` (vector, used in the paper).

**Core finding.** Steering a user embedding toward a labeled neuron (`e_u + α·w_k`) fills the recommendation list with that neuron's own top-activating items regardless of whether the neuron's label means anything — the same effect appears for a **random, untrained SAE**. Success is predicted by geometry and item popularity, not concept purity, and it comes with side effects: it only works off the data manifold, it overrides light users first, and it concentrates exposure.

## Folder structure

```
steering_audit/figures/
├── paper/                 # figures used in the paper draft
├── full_results/          # full results across all runs (dataset × recommender model)
└── amazon-game-LightGCN/  # original per-run figure set (toy case, Fig1–Fig7)
```

### `paper/` — figures used in the paper

The current draft cites the **v5** set; earlier-numbered files (`fig0_*`, `fig1_*`, `fig2_*`, `fig3_*`, `fig4_*`, `v4_fig*`) are prior draft versions kept for provenance.

| File | Content |
|---|---|
| `fig0_overview` | Paper Fig. 1 — overview diagram of the steering/labeling setup |
| `v5_fig2_decomposition` | How a steering vector decomposes against a user's existing embedding |
| `v5_fig3_core` | Core measurement: activated items and top-30 activated items appearing in the top-20 recommendation list (trained vs. random SAE) |
| `v5_fig4_label_test` | Label test: change in label share for all vs. held-out items, and share of "certified" (circularly validated) features |
| `v5_fig5_geometry` | Why steering works: activation score vs. steering gain, success vs. margin |
| `v5_fig6_user_groups` | How success diverges with steering strength (α) and collapses with feature dominance |
| `v5_fig7_exposure` | Exposure effects: coverage, Gini, top-item share |
| `v5_fig8_popularity` | Item popularity as a confound for "meaningless" (random-SAE) neurons |

### `full_results/` — full results for the repository

Referenced from the paper as supporting evidence across all four runs (`{Game, Musical} × {LightGCN, DGCF}`).

| Pattern | Content |
|---|---|
| `all_runs_fig3_core` … `all_runs_fig9_exposure` | All four runs overlaid, one plot per measurement (core, mechanism, label test, popularity, off-manifold, unequal override, exposure) |
| `core_Musical`, `geometry_Musical`, `exposure_DGCF` | Counterparts of the main-text figures for the runs not shown in `paper/` |
| `user_groups_<dataset>_<model>` | Per-run version of the user-group (α / dominance) figure |
| `label_test_<dataset>_<model>` | Per-run version of the label test figure |
| `decomposition_<dataset>_<model>` | Per-run version of the steering-vector decomposition figure |

### `amazon-game-LightGCN/` — original toy-case figures

The first, single-run pass (Amazon Video Games, LightGCN) that established the result before it was extended to all four runs.

| File | Content |
|---|---|
| `Fig1_core_measurement` | Activated items and top-30 activated items in the top-20 list; TopShare; TopRatio (trained vs. random SAE) |
| `Fig2_grid_K_N` | TopRatio for K ∈ {10,20,30} × N ∈ {10,20,30} |
| `Fig3_geometry_not_meaning` | Activation score ≈ steering gain; success vs. margin; purity vs. margin terciles |
| `Fig4_popularity_confound` | Top-K activated sets skew popular; norm ≈ popularity; random-SAE success vs. item norm |
| `Fig5_off_manifold` | Re-encoded activation vs. natural range; own features kept; distance to real users |
| `Fig6_unequal_override` | Retention and TopRatio by user-activity quartile |
| `Fig7_exposure_concentration` | Coverage, Gini, share of users seeing the #1 item, exposure share of top-K activated items |

## Reading the metrics

- **TopRatio@20** — fraction of the top-20 recommendation list made up of the steered neuron's own top-30 activating items. High TopRatio after steering is the circularity signature: the "validation" just recovers the items that defined the label.
- **α (alpha)** — steering strength, `e_u + α·w_k`.
- **Dominance (D_u)** — how much the steering vector already dominates a user's natural embedding.
- **Random SAE** — an untrained control with the same architecture; if it reproduces the same effect, the effect cannot be attributed to meaningful, trained features.
