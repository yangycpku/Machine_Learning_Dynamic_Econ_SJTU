# Mini-Course on Machine Learning for Dynamic Economic Models (2026)

<p align="center">
  <img src="sjtu_acem_logo.png" alt="Shanghai Jiao Tong University, Antai College of Economics and Management" height="80">
</p>

This is the teaching repository for the mini-course **Machine Learning for Dynamic Economic Models**, taught at the **Department of Economics, Antai College of Economics and Management (ACEM), Shanghai Jiao Tong University**, on **December 30–31, 2026**.

**Instructor:** [Yucheng Yang](https://sites.google.com/site/yangyucheng1993/home) — University of Zurich · <yucheng.yang@uzh.ch>

Lecture slides, code, and readings are posted here as the course approaches.

## Schedule

The lectures take place in the **Pao Sui-Loong Library, Xuhui Campus, Shanghai Jiao Tong University**:

| Lecture | Date | Time | Room |
|---|---|---|---|
| 1. Deep Learning for Solving Heterogeneous Agents Models | Wednesday, December 30 | 12:00–13:30 | Pao Sui-Loong Library A409 |
| 2. Deep Learning for Strategic Equilibrium: Dynamic Oligopoly Models | Wednesday, December 30 | 15:30–17:00 | Pao Sui-Loong Library A409 |
| 3. Deep Learning for Continuous Time Models and Structural Estimation | Thursday, December 31 | 12:00–13:30 | Pao Sui-Loong Library A503 |

Space is limited: please [register here](https://wj.sjtu.edu.cn/q/mEk2rMcm).

- **[Reading List (PDF)](Reading_List.pdf)** — suggested preparation plus core and background readings

### Related seminar

**Structural Reinforcement Learning for Heterogeneous Agent Macroeconomics** — Tuesday, December 29, 2026, 14:00–15:30, Room A503, Antai College of Economics and Management, Xuhui Campus, Shanghai Jiao Tong University ([announcement](https://www.acem.sjtu.edu.cn/academic/100167.html)).

A new approach to formulating and solving heterogeneous agent models with aggregate risk: replace the cross-sectional distribution with low-dimensional prices as state variables, and let agents learn equilibrium price dynamics directly from simulated paths. Paper: [Yang, Wang, Schaab & Moll (2025)](Readings/SRL_paper.pdf) · [arXiv](https://arxiv.org/abs/2512.18892) · tutorial code: [github.com/StructuralRL/SRL](https://github.com/StructuralRL/SRL).

---

## The three lectures

The course covers three deep-learning methods for dynamic economic models with high-dimensional states: heterogeneous agent models with aggregate shocks, Markov perfect equilibria of dynamic oligopoly models, and continuous-time models with structural estimation.

| # | Lecture | Slides | Method | Core reading | Code |
|---|---------|:---:|--------|--------------|------|
| 1 | **Deep Learning for Solving Heterogeneous Agents Models** | *Coming soon* | Use neural networks to parameterize high-dimensional value and policy functions in heterogeneous agent models, with the cross-sectional distribution represented by *learned generalized moments*; trained along simulated paths. | [Han, Yang & E (2026)](Readings/DeepHAM_paper.pdf), *Quantitative Economics* | [Tutorial 1: DeepHAM on Colab](Tutorials/Tutorial1) |
| 2 | **Deep Learning for Strategic Equilibrium: Dynamic Oligopoly Models** | *Coming soon* | Markov perfect equilibria of dynamic oligopoly models (Ericson–Pakes) by value function iteration in which neural networks replace the table over industry states, training states and expectations are sampled from simulated industries, and a least-squares fit replaces the table update. | Xu & Yang (2026), *Markov Perfect Industry Dynamics with Deep Learning* ([project page](https://yangycpku.github.io/DeepIO/)) | [Tutorial 2: DeepIO notebooks](https://github.com/yangycpku/DeepIO) |
| 3 | **Deep Learning for Continuous Time Models and Structural Estimation** | *Coming soon* | Search and matching with two-sided heterogeneity in continuous time: general equilibrium as a high-dimensional PDE with the distribution as a state variable, solved globally by deep learning and estimated via SMM. | [Payne, Rebei & Yang (2026)](Readings/DeepSAM_paper.pdf), *conditionally accepted, Econometrica* | [Tutorial 3: DeepSAM on Colab](Tutorials/Tutorial_DeepSAM) |

Materials: [`Lectures/`](Lectures) (slides) · [`Tutorials/`](Tutorials) (code walkthroughs) · [`Readings/`](Readings) (papers).

---

## Before the course

The lectures will be easier to follow if you have looked at the two suggested items in the [Reading List](Reading_List.pdf):

1. **Heterogeneous-agent models** — Dirk Krueger, [*An Introduction to Macroeconomics with Household Heterogeneity*](https://www.uni-bielefeld.de/fakultaeten/wirtschaftswissenschaften/einrichtungen/bigsem/profiles/economics/winter-term-2025-2026/HeteroBookLatex2025.pdf) (lecture notes), Chapter 6.
2. **Coding** — Python notebooks on solving simple Brock–Mirman models with neural networks: [deterministic](https://github.com/sischei/Deep_Learning_for_Solving_And_Estimating_Dynamic_Economic_Models/blob/main/lectures/lecture_03_deep_equilibrium_nets/code/lecture_03_01_Brock_Mirman_1972_DEQN.ipynb) and [stochastic](https://github.com/sischei/Deep_Learning_for_Solving_And_Estimating_Dynamic_Economic_Models/blob/main/lectures/lecture_03_deep_equilibrium_nets/code/lecture_03_02_Brock_Mirman_Uncertainty_DEQN.ipynb).

New to Python? See the [Python refresher](https://github.com/yangycpku/ML_Macro_Finance_Summer2026/tree/main/python_refresher).

If you plan to run the code, a [Google Colab](https://colab.research.google.com/) account with GPU access is the easiest setup — the tutorial notebooks open in Colab directly and need no local installation. Colab needs access to Google services; if that is not available on your network, each tutorial's README explains how to run the notebooks locally.

---

## Related courses

Earlier versions of this mini-course were taught at [Duke University](https://github.com/yangycpku/Machine_Learning_Macro_Duke) and [Penn State](https://github.com/yangycpku/Machine_Learning_Macro_PSU) in September 2026. A longer, five-day treatment of machine learning for macro-finance more broadly: the [PKU–Zurich PhD Summer School on Machine Learning for Macroeconomics and Finance](https://github.com/yangycpku/ML_Macro_Finance_Summer2026) (Beijing, July 2026).

---

## License

Teaching materials in this repository are released under the [Creative Commons CC0 1.0 Universal](LICENSE) license, except where individual files state otherwise (e.g. third-party code retained under its original license).
