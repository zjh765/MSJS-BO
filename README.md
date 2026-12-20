# MSJS-BO

**Multi-source candidate generation and joint batch selection for evaluation-efficient constrained multi-objective Bayesian optimisation**

[Download the MSJS-BO core package](https://raw.githubusercontent.com/zjh765/MSJS-BO/dc760f7244177fb786a095993fb7a2d5775d8c03/MSJS-BO_GitHub_Core.zip) · [License](LICENSE)

Extract `MSJS-BO_GitHub_Core.zip` first. Open the folder containing `reproduce.py` and run the commands below there. Keep `data/primary.zip` compressed. The MATLAB entry point is `algorithm/MSJS_BO.m` and the primary statistical analysis is in `analysis/verify.py`.

中文说明：下载并解压上方的核心代码包，打开其中的 **如何运行代码.md**。请在含有 `reproduce.py` 的目录中运行命令，保留 `data/primary.zip` 原样。

MSJS-BO allocates 40 proposals to preference-conditioned diffusion, 64 to dispersed elite walks and 40 to acquisition optimisation. A greedy selector scores extensions of the current batch using joint qLogNEHVI. Any source can fill all eight evaluation slots. The primary configuration projects to the variable bounds and evaluates objectives and constraints together.

## Reproduce the paper from saved observations

Use Python 3.12 in a clean virtual environment. Run from the extracted package folder. Keep the ZIP files under `data/` intact. MATLAB and a GPU are unnecessary for this analysis.

```bash
python -m pip install -r requirements.txt
python reproduce.py
python work/quota.py
python work/verify.py
python work/artwork/render.py
```

The first analysis checks 720 EGBO batches, reconstructs six search configurations and their comparator (420 trajectories), audits 40 engineering runs and writes the files below. The next commands recompute quota ranks, secondary scores and seven figures. Generated files in `work/` are replaceable. Run without Python's -O flag because the audit scripts use assertions.

| Paper content | Output or entry point |
|---|---|
| Table 1 and primary tests | `work/search/runs.csv`, `effects.csv` and `by_problem.csv` in the same directory |
| Table 2 and external comparison | `work/search/egbo_cases.csv`, `egbo_posthoc.csv` and `problem_swaps.csv` |
| Table 3 and post hoc sensitivity | `work/search/terminal.csv` and `posthoc.csv` |
| Table 4 and historical controls | `python work/verify.py` using stored per-run metrics and `work/newstats.json` |
| Table 5 | `work/search/engineering_10.csv` from seeds 60–69, checked against raw RCM21 and RCM27 records |
| Figures 1–7 | `work/artwork/rendered/` |
| Supplementary methods, protocols and endpoints | `work/extended/NOTES.md` |

Expected mean archive gains per round are **4.53056** for multi-source generation versus uniform sampling and **0.87083** for joint selection versus individual ranking. The 20,000-draw paired bootstrap preserves the two panels of ten seed blocks. The two primary one-sided tests use all 2^20 block sign assignments and Holm adjustment. The interaction, comparison with EGBO, HV time windows and separation thresholds are exploratory.

## Run the optimiser

Use the same Python environment, a licensed MATLAB installation on PATH and the initial records created by `python reproduce.py`. The launcher uses a CPU worker. The development environment used Python 3.12, PyTorch 2.11.0, BoTorch 0.12.0, GPyTorch 1.13 and MATLAB R2020a on Windows.

```bash
python -m pip install -r requirements-optimizer.txt
python algorithm/run.py 48 20 0 --smoke
python algorithm/run.py 48 20 0
```

The smoke test performs one batch, the second command performs 12. Results go to separate folders under `results/`. The launcher refuses to overwrite an existing run. It loads 18 paired initial observations, counts these toward the budget, then evaluates eight new designs per round. Reproduction uses the original first-round pool checks for arms 2 and 4. Numerical differences between library versions can affect these checks.

| ID | Problems | Paired seeds |
|---|---|---|
| 48, 49, 50 | MW3, MW5, MW7 | 20–29 |
| 101, 102, 103 | linear-g CTP1, C2-DTLZ2 (radius 0.2), TNK | 681020–681029 |

Arms 0–5 are MSJS-BO, uniform/joint, multi-source/individual, uniform/individual, best intact block and joint selection without acquisition proposals. The six-problem EGBO comparator uses the acquisition-only branch of the matched runner with novelty disabled. Its audited selections and trajectories are included. Fresh runs of the third-party code require its own setup.

## Additional records and naming

The core package includes the primary trajectories and stored secondary results. Four optional raw-data archives referenced in the offline guide are outside this distribution. Use `python reproduce.py` for this download.

The archive uses historical labels. MSCR-BO-P (P, MultiJoint in the search study) maps to **MSJS-BO**. MSCR-BO in the separate-query comparisons maps to **MSJS-BO + CASR**. The optional `casr/` functions use extra constraint information and are outside the primary launcher. The historical studies are supplied for replay from data. Their original campaign launchers are not required. Engineering EGBO files store maximisation objectives. The engineering audit reverses their signs and applies the original 1e-12 dominance tolerance. The six primary problems use minimisation objectives and strict dominance.

## Attribution

Jiahao Zhao, Shilin Liu, Yabin Li, Yifang Wu, Yuxin Zheng, Tizheng Jia, Liying Zhang, Mingyang Pan and Qinwen Wei. Correspondence: weiqinwen@nciae.edu.cn.

The [upstream EGBO implementation](https://github.com/shorthouse-lab/Aqeeli_NoveltyAware_EGBO) by Aqeeli and collaborators is preserved in `third_party/EGBO/` with its MIT notice (`third_party/EGBO/License.md`). The two script fingerprints are documented in `work/egbo_audit/README.txt`. The plotting helper by Chen Liu (Figures for Papers) retains its CC BY-NC 4.0 notice in `work/artwork/LICENSE`. These third-party terms apply to their respective components. See `RIGHTS_NOTICE.md` in the extracted package.
