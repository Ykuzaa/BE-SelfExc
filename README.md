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

The project splits along the questions of the BE. Each part has some theory, some code and a result to present.

| | Person A — the model | Person B — what changes compared with Poisson | Person C — ruin and course results |
|---|---|---|---|
| Notebook sections | 1, 2, 3 | 4, 5, 6.1 | 6.2, 6.3, 7 |
| Theory | Cramér–Lundberg and Poisson reminders, construction by thinning, meaning of $\mu$, $\alpha$, $\beta$, conditions and chosen values, $\mathbb{E}[N_t]$ with the Mecke formula | Role of each parameter (clusters, simultaneous claims), discrete and continuous claim size distributions, ruin checked after jumps, expected value premium | Ruin with both premiums, effect of $\alpha$ and of the claim law on ruin, jumps of size $k>1$, what becomes of the course properties (Wald, net profit, Lundberg) |
| Code | Algorithm 1, `sauts_N`, `simule_impact`, `esperance_impact`, Monte Carlo check of $\mathbb{E}[N_t]$ | Table of configurations, sample paths, the five claim size distributions, `marge_min`, `psi` | Comparison of Poisson and impact model with both premiums and the five laws, ruin as a function of $\alpha$ |
| Main result | How the model works and how many claims it produces | What the model brings compared with Poisson, and how ruin is computed | How much to charge, what risk is taken, which course results still hold |
| Depends on | — | A | A, B (`psi`) |
| Slides at the oral | 3, 4, 5, 6 | 7, 8 | 9, 10, 11 |

How to organise:

1. Together at the start: fix the parameters ($\mu$, $\alpha$, $\beta$, $T$, $\eta$, `facteur`) and the function names.
2. Person A delivers the simulation functions first. Person B then delivers the ruin function `psi`, which C uses for the results. Meanwhile, C can prepare the table of course properties.
3. Together at the end: the summary, the conclusion and the report layout. Everyone reads the other parts to be able to answer any question at the oral.
4. At the oral the slides follow the report: A (3–6), B (7–8), then C (9–11). Slides 1, 2 and 12 (title, question and takeaways) are presented together.
