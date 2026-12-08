# Self-Exciting Claim Arrivals in a Cramér–Lundberg Model

BE *Poisson Processes and Applications in Actuarial Science and Reliability* — 5 ModIA, ENSEEIHT – INSA Toulouse (2026–2027).

Study of a Cramér–Lundberg model where the Poisson claim process is replaced by a self-exciting impact model built from a Poisson random measure (thinning). We compute the expected number of claims at any date, study the role of the parameters, and analyse the ruin probability with discrete and continuous claim size distributions.

## Files

- `BE_SelfExc.ipynb` — notebook with all simulations, figures and results
- `rapport.pdf` — project report
- `presentation.pdf` — oral presentation (Beamer)

## Running the notebook

```bash
pip install numpy matplotlib jupyter
jupyter notebook BE_SelfExc.ipynb
```

The random generator is seeded, so all results of the report can be reproduced (about 30 seconds).

## Splitting the work between three people

The project splits along the questions of the BE. Each part has some theory, some code and a result to present,.

| | Person A — the model | Person B — what changes compared with Poisson | Person C — ruin and premium |
|---|---|---|---|
| Notebook sections | 1, 2, 3, 7 | 4, 5, effect of $\alpha$ on ruin (end of 6.2) | 6.1, 6.2, 6.3 |
| Theory | Poisson reminders, construction by thinning, $\mathbb{E}[N_t]$ with the Mecke formula, weight 2 of the second chaos | Role of $\mu$, $\alpha$, $\beta$, conditions on the parameters, discrete and continuous claim size distributions | Ruin checked after jumps, expected value premium principle, jumps of size $k>1$, Lundberg |
| Code | Algorithm 1, `sauts_N`, `simule_impact`, `esperance_impact`, Monte Carlo check of $\mathbb{E}[N_t]$ | Table of configurations, sample paths, the five claim size distributions, ruin as a function of $\alpha$ | Ruin computation (`marge_min`, `psi`), comparison of Poisson and impact model with both premiums and the five laws |
| Main result | How the model works, table of course properties | What each parameter does and what the model brings compared with Poisson | How much to charge and what risk is taken |
| Depends on | — | A, then C (`psi`) | A |
| Slides at the oral | 2 to 5 | 6, 7, 10 | 8, 9, 11 |

How to organise:

1. Together at the start: fix the parameters ($\mu$, $\alpha$, $\beta$, $T$, $\eta$, `facteur`) and the function names.
2. Person A delivers the simulation functions first. Person C then delivers the ruin function `psi`. Meanwhile, C can test the ruin code with the Poisson model and B can work on sections 4 and 5, which do not need it.
3. Together at the end: the summary, the conclusion and the report layout. Everyone reads the other parts to be able to answer any question at the oral.
4. At the oral, slides 1 and 12 (title and takeaways) are presented together.
