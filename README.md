# Offline RL for treatment dosing under imbalanced data

Reproducibility project based on
[DTR-Bench](https://arxiv.org/abs/2405.18610) (Luo et al., 2024). We

1. reproduce the paper's online RL baselines,
2. train CQL and IQL offline on logged data with balanced, moderate and severe dose imbalance, and compare off-policy estimates with the true return,
3. add a safety penalty to the reward and measure the trade-off with return.

All data is simulated. Results do not transfer to clinical use.

## Team

Ines, Soundous, Manel, Randa, Asma (Will add yall links later on)

## Setup

Use Python 3.10.

```bash
(Get-Content README.md) -replace "<this repo's URL>", 'https://github.com/Bencherif-Ines/dtr-offline-rl.git' -replace '<repo folder>', 'dtr-offline-rl' -replace '^python3\.10 -m venv (\S+)$', 'python3.10 -m venv $1        # Windows: py -3.10 -m venv $1' | Set-Content README.md -Encoding ascii
git add README.md
git commit -m "Fix setup instructions"
git push
```

FQE needs its own environment, because d3rlpy and DTRGym require different NumPy versions:

```bash
python3.10 -m venv .venv-ope
source .venv-ope/bin/activate    # Windows: .venv-ope\Scripts\activate
pip install -r requirements-ope.txt
```

The tuned hyperparameters come from the authors'
[Kaggle dataset](https://www.kaggle.com/datasets/mingchengzhu/dtr-bench-hyperparameters-and-test-results).
Put the `.db` files in `data/hparams/`.

## Folders

| Folder | Content |
| --- | --- |
| `configs/` | All settings, including seeds |
| `src/` | Shared code: logger, datasets, algorithms, estimators, rewards |
| `experiments/` | One script per experiment |
| `results/` | One CSV per experiment |
| `figures/` | Plots made from `results/` |
| `data/` | Generated datasets, not in git |
| `notes/` | Half a page of notes per paper |
| `report/` | Final report |
| `external/` | DTR-Bench, as a git submodule |

## Experiments

| Script | Owner | Status |
| --- | --- | --- |
| `experiments/01_reproduce_discrete.py` | Soundous | to do |
| `experiments/02_reproduce_continuous.py` | Ines | to do |
| `experiments/03_generate_datasets.py` | Manel | to do |
| `experiments/04_train_offline.py` | Randa | to do |
| `experiments/05_behavior_cloning.py` | Manel | to do |
| `experiments/06_off_policy_evaluation.py` | Asma | to do |
| `experiments/07_reward_shaping.py` | Soundous | to do |
| `experiments/08_make_figures.py` | Manel | to do |

## Team rules

- One branch per task, merged by pull request after one review.
- Call `set_seed(seed)` at the start of every run and take seeds from `configs/base.yaml`.
- Never commit datasets, model weights or API keys.
- Save every result as a CSV in `results/` with columns `experiment, env, algo, dataset, seed, metric, value`.

## Credits

Built on [DTR-Bench](https://github.com/GilesLuo/DTR-Bench), [DTRGym](https://github.com/GilesLuo/DTRGym), [EpiCare](https://github.com/Grosenick-Lab-Cornell/EpiCare) and [d3rlpy](https://github.com/takuseno/d3rlpy). Code adapted from EpiCare keeps its Apache 2.0 notice.
