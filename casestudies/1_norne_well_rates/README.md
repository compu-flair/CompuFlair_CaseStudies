# Norne well-rate optimization with Everest

This case optimizes 10 years of well controls on the Norne field model with
[Everest](https://github.com/equinor/everest), using [OPM Flow](https://opm-project.org) as the simulator. The goal is to maximize the discounted net present value (NPV) of the field.

Norne is a real oil field in the Norwegian Sea. Its full-field simulation model was published by Statoil (now Equinor) and NTNU for the SPE Applied Technology Workshop 2013, and is distributed in [OPM's `opm-data`](https://github.com/OPM/opm-data) repository.

## The problem

- **History:** the published model runs from 6 November 1997 to 1 December 2006 with the field's recorded production and injection.
- **Prediction:** each candidate plan restarts from the end of history (report step 247) and runs to 1 January 2017, with monthly report steps.
- **Wells:** 11 producers and 5 injectors stay open. The other 20 wells in the model are shut for the whole prediction.
- **Controls:** the 10 years are split into 5 two-year intervals (`y1` … `y5`). Each well gets one value per interval, so there are 16 × 5 = **80 controls**:

| Control | Wells | Unit | Bounds |
|---|---|---|---|
| Producer minimum bottom-hole pressure (`prod_bhp`) | B-1BH, B-2H, B-3H, B-4DH, D-1CH, D-2H, D-3BH, E-1H, E-2AH, E-3CH, K-3H | bar | 60 – 250 |
| Gas injection rate | C-1H | Sm³/day | 0 – 4,500,000 |
| Gas injection rate | C-3H | Sm³/day | 0 – 5,500,000 |
| Gas injection rate | C-4AH | Sm³/day | 0 – 600,000 |
| Water injection rate | F-1H | Sm³/day | 0 – 17,000 |
| Water injection rate | F-2H | Sm³/day | 0 – 10,000 |

Injectors also have a 600 bar bottom-hole pressure limit, which can cut a rate below the value set by the control.

### Objective: NPV

The NPV is computed from field cumulative volumes by `everest/jobs/npv.py`:

$$
\text{NPV} = \sum_n \frac{\sum_k p_k \, \Delta V_{k,n}}{(1+b)^{(t_n - t_0)/365.24}}
$$

Here $\Delta V_{k,n}$ is the increase of field total $k$ over report step $n$, $p_k$ is its price, $b$ is the yearly discount rate, and $t_0$ is the end of history. Only the prediction period counts. Prices are in `everest/input/prices.yml`:

| Field total | Meaning | USD per Sm³ |
|---|---|---|
| FOPT | oil produced | +377 (≈ 60 USD/bbl) |
| FGPT | gas produced | +0.10 |
| FWPT | water produced | −6.0 |
| FGIT | gas injected | −0.12 |
| FWIT | water injected | −6.0 |

The discount rate is 8 % per year. The NPV is reported in million USD. These prices are illustrative placeholders, not Norne's actual economics.

### Optimizer

Everest's default gradient-based optimizer, `optpp_q_newton` (a quasi-Newton method), with gradients estimated from 7 perturbed runs per batch. The run stops after 80 batches or at a relative improvement below 10⁻⁴. Random seed 123; 8 Flow runs at a time.

## Folder layout

```
1_norne_well_rates/
├── data/
│   ├── NORNE_HIST.DATA         history deck
│   └── INCLUDE/                grid, faults, rock, fluid, VFP tables, history schedule
└── everest/
    ├── config_opt1.yml         Everest config: controls, bounds, optimizer, forward model
    ├── NORNE_PRED.DATA.tmpl    prediction deck, with a placeholder for each control
    ├── jobs/npv.py             NPV forward-model job
    └── input/prices.yml        prices and discount rate
```

## Requirements

- [OPM Flow](https://opm-project.org/?page_id=36), with `flow` on your `PATH`
- [Everest](https://github.com/equinor/everest) (part of the `ert` package)
- Python 3 with `numpy`, `pyyaml` and `resdata`

## How to run


### From the command line

**1. Run the history once.** Every plan restarts from it. This writes `data/hist/`
(about 320 MB) and takes a few minutes on one core.

```bash
cd data
flow NORNE_HIST.DATA --output-dir=hist
```

**2. Run the optimization.**

```bash
cd ../everest
everest run config_opt1.yml
```

Each Flow run renders `NORNE_PRED.DATA` from the template with the current controls, then
`npv.py` writes the NPV that Everest maximizes. Results go to `everest/everest_output/opt1/`.
To run fewer Flow jobs at a time, lower `simulator.queue_system.max_running` in the config.


### In the CompuFlair app

The app at [reservoir.compu-flair.com](https://reservoir.compu-flair.com) runs this case for you, with Flow
and Everest on its servers. Nothing needs to be installed.

**Anyone with a record of working in the oil and gas industry can use the platform for free. If interested, please send your gmail address (that you need to sign-in and to setup google cloud) in a LinkedIn DM to the following account.**
LinkedIn account: https://www.linkedin.com/in/ardavan-borzou/

**1. Upload the case.** Sign in, then upload the whole `1_norne_well_rates` folder with the folder button (📁).
Leave out `data/hist/` and `everest/everest_output/` if you have them: the app makes its own.

**2. Ask the assistant to reproduce the optimization**, for example:
*"Reproduce the Everest optimization in everest/config_opt1.yml."* The assistant then:
- runs `data/NORNE_HIST.DATA` once, as step 1 of the command-line instructions above (it shows in the **Runs** tab);
- reads `jobs/npv.py` and `input/prices.yml`, and sets up the app's NPV with the same prices, discount rate,
  start date (the end of history) and discounting;
- imports `config_opt1.yml`: the 80 controls, their bounds and starting values, the optimizer settings and the
  random seed carry over unchanged.

**3. Approve the settings.** The imported settings appear as one proposed file in the **Edits** tab. Read them
and approve them.

**4. Check the starting plan.** The app tests the prediction deck at the controls' starting values and at their
bounds. Then it runs the starting plan once and gives its NPV. It also runs your `npv.py` once on that run and
compares the two NPVs. They must agree, or the app refuses to start the optimization. In our run both gave
1,859 million USD (see the version note under [Result](#result)).

**5. Start it.** The **Optimize** tab shows the estimate: the number of runs, the hours and the maximum cost.
Start the optimization there with **Approve**; the tab shows its progress. When it finishes, the assistant runs the best
plan again and compares it with the starting plan.

How this differs from running it yourself: the app reads the config but does not run it, and it does not run
`npv.py` inside the optimization. It turns the config into its own settings and computes the NPV with its own
code, which is why it checks that code against `npv.py` in step 4. `simulator.max_running` is not used: the
app decides how many runs go at once, which changes only how fast the optimization runs, not its results.

## Result

In our latest run (OPM Flow 2026.04 and Everest 26.0.0rc0, in the CompuFlair app), this Everest config raised the NPV from **1,859 million USD** for the starting plan to **2,701 million USD**, an increase of 45 %. It stopped at its 80-batch limit after 315 Flow runs and 15.6 hours, on a 4-vCPU server running 2 simulations at a time.

Note: Optimizer results can vary slightly with the Flow and Everest versions. An earlier run, with an earlier Flow version, reached 2,660 million USD with 297 Flow runs.

## Benchmark: can your optimizer beat 3,016 million USD?

Use this case to test the optimizer you already have, from any vendor. Optimize the same 80 controls, then compare your best plan with the best plans below. Every number in the table is the NPV of a full OPM Flow run, computed by `everest/jobs/npv.py`.

| Method | Best NPV (million USD) | Notes |
|---|---|---|
| Starting plan | 1,859 | `initial_guess` values in `everest/config_opt1.yml` |
| AI proxy: adaptive kriging (Dakota `efficient_global`) | — | Stops with an error before the first simulation: 80 variables is above its limit of 64. Reproduce it with [compu-flair/reservoir_proxy_optimization](https://github.com/compu-flair/reservoir_proxy_optimization). |
| Everest (`config_opt1.yml`) | 2,701 | 315 Flow runs, 15.6 hours |
| CompuFlair AI surrogate | **3,016** | Plan found with the surrogate, then re-run in OPM Flow. 188 plans within 3 % of it, each re-run in OPM Flow; all of them beat Everest's best by at least $200 millions. |

All results use OPM Flow 2026.04 (Everest 26.0.0rc0 for the Everest run).

**Note: the search on the CompuFlair AI surrogate took 48 seconds. We stopped it there, because it had already beaten Everest's best by several hundred million USD. There are very likely better plans still: a few more minutes of search might find plans worth several hundred million USD more. That is the direct advantage of a surrogate that runs 100,000x faster than the simulator.**

### Rules

The test only means something if it matches what you can do on your own field. **There, you won't have anyone else's best plan.**

1. **Start from the starting plan** (the `initial_guess` values in `config_opt1.yml`), or from a random plan within the bounds. Never start from, or add, a plan you saw **in our posts or videos**.
2. **Keep the problem the same:** the 80 controls and their bounds, the prediction deck (`NORNE_PRED.DATA.tmpl`), the history run, `prices.yml` and `npv.py`. Do not shut in or open other wells, and do not change the dates or the intervals.
3. **Score your best plan in OPM Flow.** Put your controls into `NORNE_PRED.DATA.tmpl`, run it with `flow`, and compute its NPV with `npv.py`, as in the `forward_model` of `config_opt1.yml`:
   ```bash
   flow NORNE_PRED
   python jobs/npv.py -s NORNE_PRED -p input/prices.yml -o npv --start-case hist/NORNE_HIST
   ```
   If your optimizer uses another simulator or a proxy, its own NPV does not count; only the OPM Flow NPV does.
4. **Report how you got there:** your best NPV, the optimizer and its settings, the number of simulations, the wall-clock time and the hardware.

If you run it, we'd like to hear your result. Post it in the comments of our LinkedIn post.

## License and credit

The Norne model data is © 2015 Statoil (now Equinor) and is licensed under the Open Database License (ODbL). See [LICENSE.md](LICENSE.md) for details and the list of changes made to the published model.
