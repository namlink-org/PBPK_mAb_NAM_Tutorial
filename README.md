<div align="center">

# PBPK mAb NAM Tutorial

**A priori PBPK predictions for monoclonal antibodies, and model-based reduction of monkey PK studies.**

[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)](docker/README.md)
[![R](https://img.shields.io/badge/r-%23276DC3.svg?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![Quarto](https://img.shields.io/badge/quarto-%2339729E.svg?style=flat&logo=quarto&logoColor=white)](https://quarto.org/)
[![OSP Suite](https://img.shields.io/badge/OSP%20Suite-PK--Sim%20%7C%20MoBi-0F4C81.svg?style=flat)](https://www.open-systems-pharmacology.org/)
[![Python](https://img.shields.io/badge/python-3.10+-blue.svg?style=flat&logo=python&logoColor=white)](mcp/README.md)
[![MCP](https://img.shields.io/badge/MCP-server-6E56CF.svg?style=flat)](mcp/README.md)
<br>
[![Tests](https://github.com/namlink-org/PBPK_mAb_NAM_Tutorial/actions/workflows/ci.yml/badge.svg)](https://github.com/namlink-org/PBPK_mAb_NAM_Tutorial/actions/workflows/ci.yml)
[![Code: MIT](https://img.shields.io/badge/code-MIT-blue.svg?style=flat)](LICENSE)
[![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-lightgrey.svg?style=flat)](https://creativecommons.org/licenses/by/4.0/)
[![NAMLink](https://img.shields.io/badge/NAMLink-namlink.org-1F6F5C.svg?style=flat)](https://namlink.org/)

[Quick start](#quick-start) · [Key results](#key-results) · [Ways to use](#ways-to-use-this-repository) · [Workflow](#workflow-at-a-glance) · [Full analysis](#run-the-complete-analysis) · [Citation](#citation)

<br>

| **8** IV mAbs | **5** targets | **2** species | **132** scenario-endpoints | **96 / 109** evaluable within 2-fold |
|:---:|:---:|:---:|:---:|:---:|

</div>

---

## Overview

This repository contains an end-to-end tutorial for using physiologically based
pharmacokinetic (PBPK) models to predict monoclonal antibody (mAb)
pharmacokinetics and to explore reduced monkey pharmacokinetic (PK) study
designs. The workflow combines PK-Sim and MoBi model development with
programmatic simulation, evaluation, and study-design analysis in R.

The supplied analysis has two primary objectives:

1. Generate monkey and human mAb PK predictions with PK-Sim/MoBi without
   calibrating the models with in vivo PK profiles.
2. Use the PBPK models to explore opportunities to reduce the number
   of animals and dose groups in exploratory monkey PK studies.

A secondary objective is to evaluate the prediction workflow retrospectively
using eight intravenously administered mAbs across five targets. The analysis
compares predicted and observed concentration-time profiles and PK endpoints.
The study-design reanalysis then uses Golimumab and Nivolumab truth models to
show how between-monkey variability and uncertainty in mechanistic inputs affect
the performance of candidate reduced-study designs.

> [!NOTE]
> Observed concentration data are not used to fit or calibrate the a priori PBPK
> models. They are used retrospectively to define the evaluated dose scenarios
> and to compare predictions with observations after simulations have been
> completed. The study-design analysis is model-conditional: its true simulations
> use the nominal, uncalibrated Golimumab model and the calibrated Nivolumab model.
> The Nivolumab model retains the a priori Anti-PD1 structure but uses an FcRn
> binding-affinity center of 0.39 micromol/L. Uncalibrated Nivolumab is not
> simulated in this exercise.

---

## Quick start

The fastest way to reproduce the a priori results is the Docker image. It
packages R, Quarto, .NET 8 and the OSP R packages at fixed versions, so no
manual software installation is needed.

**Prerequisites:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (running) and Git.

> [!NOTE]
> The workflow has only been tested on Windows. The macOS and Linux commands
> below are provided but have not yet been verified.

```bash
git clone https://github.com/namlink-org/PBPK_mAb_NAM_Tutorial.git
cd PBPK_mAb_NAM_Tutorial
```

**Windows (PowerShell or Command Prompt):**

```powershell
powershell -ExecutionPolicy Bypass -File docker\pbpk.ps1 apriori
```

**macOS (Intel and Apple Silicon) and Linux:**

```bash
bash docker/pbpk.sh apriori
```

A successful run ends with:

```text
MATCH: all fold errors reproduce the published results.
```

The initial image build requires 15-30 minutes and approximately 1 GB of
downloads; subsequent runs start immediately. See
[`docker/README.md`](docker/README.md) for the full command reference
(`sensitivity`, `compare`, `summary`, `versions`), platform notes and pinned
software versions.

---

## Key results

A priori predictions (no in vivo PK used for calibration) for eight IV mAbs,
from `02_APriori_PBPK_Workflow/SimsOutputs/Tables/Supplement_Fold_Error_Tornado_Data.csv`.
Fold error = predicted / observed; within 2-fold = 0.5 to 2.0.

| Species | Endpoint | Evaluated | Within 2-fold |
|---|---|---:|---:|
| Monkey | Cmax | 14 | 13 (93%) |
| Monkey | AUC0-tlast | 14 | 12 (86%) |
| Monkey | Clearance | 6 | 3 (50%) |
| Human | Cmax | 30 | 29 (97%) |
| Human | AUC0-tlast | 30 | 29 (97%) |
| Human | Clearance | 15 | 10 (67%) |
| **All** | | **109** | **96 (88%)** |

The table has 132 rows; 23 clearance rows are not evaluable because more than
20% of the observed AUCinf was extrapolated. Clearance is the weakest
endpoint. The study-design results are summarised under
[`03_Study_Simulations`](#03_study_simulations).

<details>
<summary><b>Show every prediction (fold-error tornado plot, monkey and human)</b></summary>
<br>

![A priori PBPK prediction fold errors in monkeys and humans](02_APriori_PBPK_Workflow/SimsOutputs/Figures/Supplement_Fold_Error_Tornado_Monkey_Human.png)

</details>

---

## Ways to use this repository

| You want to | Use |
|---|---|
| Read the results without installing anything | The rendered HTML reports in each `Scripts/` folder |
| Reproduce the a priori results with one command | [Docker](docker/README.md), ends with `MATCH` |
| Inspect or edit the models | PK-Sim/MoBi projects in [`01_Models`](01_Models/README.qmd) |
| Query the results or run the pipeline from an AI assistant | The [MCP server](mcp/README.md) (`.mcp.json` at the repository root) or the [agent skill](.claude/skills/pbpk-apriori/README.md) |

---

## Workflow at a glance

```mermaid
flowchart LR
    D["<b>00_Data</b><br/>observed PK and six<br/>mechanistic inputs per mAb"]
    M["<b>01_Models</b><br/>PK-Sim + MoBi TMDD<br/>compiled .pkml"]
    subgraph A["02_APriori_PBPK_Workflow"]
        direction TB
        S1["Stage 1 · configure"] --> S2["Stage 2 · simulate"] --> S3["Stage 3 · evaluate fold errors"]
        S2 -.-> S4["Stage 4 · sensitivity (optional)"]
        S3 -.-> S5["Stage 5 · tornado plot (optional)"]
    end
    subgraph B["03_Study_Simulations"]
        direction TB
        S6["Stage 6 · inputs and populations"] --> S7["Stage 7 · truth simulations"] --> S8["Stage 8 · candidate designs"]
    end
    D --> M --> A
    M --> B
```

1. Collect and format observed PK data and molecule- and target-specific
   mechanistic inputs.
2. Build species- and target-specific large-molecule PBPK models in PK-Sim,
   add target-mediated drug disposition (TMDD) reactions in MoBi, and export
   compiled PKML simulations.
3. Use R to configure and run a priori monkey and human predictions.
4. Compare the saved predictions with observed PK data.
5. Cross between-monkey variability in body weight and target reference
   concentration with replicate-level uncertainty in five shared mechanistic
   inputs, simulate candidate studies, and compare reduced designs with both
   replicate-matched dense truth and a separate nominal typical-subject
   reference.

---

## Repository organization

```text
PBPK_mAb_NAM_Tutorial/
|-- 00_Data/
|   |-- Monkey/                  Prepared monkey PK and parameter inputs
|   |-- Human/                   Prepared human PK and parameter inputs
|   `-- Extra/                   Ancillary data not read by the main workflow
|-- 01_Models/
|   |-- PK-Sim_Mobi_Files_*/     Editable PK-Sim and MoBi projects
|   |-- PKML_Files_*/            Simulation files used by R to simulate different scenarios and parameters
|   `-- Snapshots/               Not used in workflow
|-- 02_APriori_PBPK_Workflow/
|   |-- Configurations/          esqlabsR configuration workbooks
|   |-- Scripts/                 A priori simulation and evaluation tutorial scripts
|   `-- SimsOutputs/             Simulation runs and exported results
|-- 03_Study_Simulations/
|   |-- Scripts/                 Three-step monkey study-design reanalysis
|   `-- SimsOutputs/             Checkpoints, profiles, tables, and figures
|-- docker/                      Pinned Docker environment and launchers
|-- mcp/                         MCP server and HTTP API for AI assistants
|-- skills/                      Agent skill for the a priori workflow
`-- README.md                    This master guide
```

A local `04_Docs/` directory (formerly `07_Docs/`) may contain manuscript and
reference materials. It is intentionally excluded from version control and is
not required to run the analysis.

### `00_Data`

The main workflow reads the following prepared inputs:

- `Monkey/mAb_data.csv`: monkey concentration-time data and study metadata,
  used by the a priori configuration and evaluation workflow and by the
  study-design input step (to recover the Golimumab and Nivolumab molecular
  weights);
- `Human/mAb_data_human.csv`: human concentration-time data and study metadata;
- `Monkey/Parameters.xlsx`: monkey molecule- and target-specific mechanistic
  inputs and their sources;
- `Human/Parameters_human.xlsx`: corresponding human inputs.

`Extra/mAb_data_evolocumab.csv` is not read by the current executable workflow.
Preserve the column and worksheet structures of the files that are read because
the Quarto scripts validate expected fields.

### `01_Models`

This folder contains editable PK-Sim (`.pksim5`) and MoBi (`.mbp3`) projects,
compiled PKML simulations, and the illustrated model-building tutorial. Models
are organized by species and target: IL-6R, PD-1, PD-L1, TNFA, and VEGFA.

The compiled target-specific PKML files are the hand-off to the R workflow.
The supplied files can be used directly to reproduce the analysis. Rebuilding
them is necessary only when changing model structure, target expression, or
other graphical model definitions. See the detailed
[`01_Models` tutorial](01_Models/README.qmd) or its rendered
[`README.html`](01_Models/README.html).

### `02_APriori_PBPK_Workflow`

This is the executable workflow for a priori monkey and human PBPK predictions.
It creates configuration workbooks, runs the configured simulations, calculates
PK endpoints and fold errors, and provides optional sensitivity and
supplementary analyses. See the
[`02_APriori_PBPK_Workflow` README](02_APriori_PBPK_Workflow/README.md).

### `03_Study_Simulations`

This folder contains the current Golimumab and Nivolumab reanalysis for
exploring smaller monkey PK studies. It prepares the uncertainty draws and
virtual populations, runs checkpointed truth simulations, and evaluates sparse
candidate designs against replicate-matched dense population truth. A separate
secondary comparison uses fixed nominal typical-subject endpoints. See the
[`03_Study_Simulations` README](03_Study_Simulations/README.md).

In the bundled full-scale results, every primary replicate-matched summary cell
met the prespecified 0.5- to 2-fold criterion. The corresponding secondary
nominal-reference fractions range from 0.86 to 1.00 across dose-level summary
cells. Two Golimumab 3 mg/kg profiles produced no concentration-time output
after retry and were excluded only from their matched dose cells; the other
doses for those monkeys remain in the analysis. These findings are conditional
on the configured truth models and simulation assumptions and should not be
generalized as universal study-design performance.


---

## Software and installation

The bundled reports and results were generated with the following versions
(as recorded in each rendered report):

| Component | Version used |
|---|---:|
| R | 4.6.1 |
| PK-Sim | 12.2 |
| MoBi | 12.2 |
| esqlabsR | 5.7.0 |
| ospsuite | 12.4.3 |
| rSharp | 1.2.2 |
| Quarto | Not pinned in this repository |

The a priori results were also reproduced exactly with R 4.5.1, `esqlabsR`
5.6.0 and `ospsuite` 12.4.2. The scripts accept `esqlabsR` 5.6.0 or later and
`ospsuite` 12.4.2 or later within the 12.4 series. **`ospsuite` 13 is not
supported:** its API changes stop `02_Run_Sims.qmd` with the error "cannot add
bindings to a locked environment". Retain the package versions recorded in
each rendered report.

For reproduction, the [Docker image](#quick-start) is the recommended route.
The steps below set up a native Windows installation, which is needed to edit
the PK-Sim/MoBi projects or to run the study-design stages (6-8).

<details>
<summary><b>Native installation on Windows (PK-Sim, MoBi, R, Quarto)</b></summary>

### 1. Install PK-Sim and MoBi

This workflow is designed for Windows because the editable OSP Suite projects
are built with the PK-Sim and MoBi desktop applications.

1. Follow the official [OSP Suite installation
   instructions](https://docs.open-systems-pharmacology.org/open-systems-pharmacology-suite/getting-started).
2. Install both PK-Sim and MoBi. Administrator access and a restart may be
   required.
3. To rebuild or inspect target-expression profiles, download the
   [PK-Sim gene-expression databases](https://github.com/Open-Systems-Pharmacology/Gene-Expression-Databases/releases),
   place them in a stable shared location, and connect them in PK-Sim Options.
4. Confirm that the required species and target genes can be queried before
   creating or modifying expression profiles.

Use OSP Suite 12.2 to edit the supplied project files when exact compatibility
is required. Opening and saving older projects in a newer release can update
their format. The R simulation workflow does not require the graphical projects
to be rebuilt when the supplied PKML files are used unchanged.

### 2. Install R and Quarto

Install 64-bit R 4.6.1 for the closest match to the recorded analysis, followed
by [Quarto](https://quarto.org/docs/get-started/). RStudio or another editor is
optional; the workflow can be run entirely from PowerShell with the Quarto
command-line interface.

The OSP R packages communicate with .NET through `rSharp`. Before installing
them, follow the current Windows prerequisites in the
[`rSharp` installation instructions](https://github.com/Open-Systems-Pharmacology/rSharp#installation),
including the required Microsoft Visual C++ Redistributable and .NET runtime.
Those external runtime versions are not pinned in this repository.

### 3. Install the R packages

Start R and run the following commands. The first command installs packages
used directly by the tutorial documents. The two `pak` commands select the
versions used for the manuscript analysis and install their dependencies.

```r
install.packages(c(
  "pak",
  "data.table",
  "dplyr",
  "ggplot2",
  "knitr",
  "openxlsx",
  "purrr",
  "readr",
  "rvest",
  "scales",
  "stringr",
  "tibble",
  "tidyr",
  "xml2"
))

pak::pak("Open-Systems-Pharmacology/OSPSuite-R@v12.4.2")
pak::pak("esqLABS/esqlabsR@v5.6.0")
```

Check that the installed `ospsuite` is in the 12.4 series. Some installation
routes resolve dependencies to the newest `ospsuite` release, which is not
supported:

```r
packageVersion("ospsuite")  # must be 12.4.x, not 13.x
# If it reports 13.x, reinstall the 12.4 release:
# pak::pak("Open-Systems-Pharmacology/OSPSuite-R@v12.4.3")
```

If exact tagged installation is not possible on the target computer, use the
official OSP R package installation guidance and install versions that meet the
minimum checks in the scripts. Record any deviation from the versions above.

### 4. Verify the installation

In R, verify that the two simulation packages load and record their versions:

```r
library(ospsuite)
library(esqlabsR)

packageVersion("ospsuite")
packageVersion("esqlabsR")
sessionInfo()
```

In PowerShell, verify that Quarto can find the R installation:

```powershell
quarto check
```

Microsoft Excel is not required to execute the scripts because the workbooks
are read and written with `openxlsx`. Excel is useful for inspecting the
configurations, but any generated workbook must be closed before it is
overwritten.


</details>

---

## Model inputs and the PKML hand-off

Each molecule-species combination requires six mechanistic inputs. The entity
names and units below must remain aligned between the input workbooks, the
PK-Sim/MoBi models, and the R configuration scripts.

| Input | Model entity | Expected unit |
|---|---|---:|
| FcRn binding affinity | `mAb` | micromol/L |
| Drug-target binding affinity (`Kd`) | `mAb-Target-InVitro` | micromol/L |
| Drug-target dissociation rate (`koff`) | `mAb-Target-InVitro` | 1/min |
| Complex internalization rate (`kint`) | `Complex Internalization` | 1/h |
| Target degradation rate (`kdeg`) | `Target degradation` | 1/h |
| Target reference concentration | `Target` | nmol/L |

The model-building sequence is:

```text
PK-Sim project (.pksim5)
  -> MoBi project extended with generic TMDD reactions (.mbp3)
  -> compiled target- and species-specific simulation (.pkml)
  -> R-based configuration, simulation, and evaluation
```

Do not rename the antibody, target, complex, reaction, or parameter entities
without making the matching changes in the R scripts. A PKML file may still
open after a rename while the programmatic hand-off fails because the scripts
look up these entities by exact path.

---

## Run the complete analysis

Run the commands from the repository root. The scripts can also locate the
project from a subfolder, but the folder names `00_Data`, `01_Models`,
`02_APriori_PBPK_Workflow`, and `03_Study_Simulations` must not be changed.

### Before starting

1. Confirm that the four main prepared data files and the compiled PKML files
   are present.
2. Close `ProjectConfiguration.xlsx` and the workbooks under `Configurations/`
   if they are open in Excel.
3. Decide whether to preserve the supplied outputs. Configuration files and
   fixed-name study-simulation outputs can be replaced by a rerun; a priori
   simulation results are written to timestamped run folders.
4. Use the supplied PKML files for direct reproduction. Follow the manual
   `01_Models` tutorial first only when the models themselves must be rebuilt.

### Stage 1: Build the a priori simulation configurations

```powershell
quarto render ".\02_APriori_PBPK_Workflow\Scripts\01_Setup_Configurations.qmd"
```

This step validates the prepared data and PKML paths, resolves administration
durations, and writes:

- `Configurations/Applications.xlsx`;
- `Configurations/ModelParameters.xlsx`;
- `Configurations/Scenarios.xlsx`;
- updated repository-relative paths in `ProjectConfiguration.xlsx`.

It deliberately replaces the three generated configuration workbooks. The
supplied `Individuals.xlsx` and `Populations.xlsx` remain inputs to later
steps.

Administration durations are derived from the route labels in the prepared
data. Monkey IV and IV-bolus records use a one-minute bolus approximation;
adalimumab and pembrolizumab human infusions use 30 minutes; human routes
explicitly labeled as one- or two-hour infusions use 60 or 120 minutes. The
script stops rather than inventing a duration for an unrecognized IV label.

### Stage 2: Run the a priori monkey and human simulations

```powershell
quarto render ".\02_APriori_PBPK_Workflow\Scripts\02_Run_Sims.qmd"
```

This step loads the compiled PKML models, applies the configured parameters,
and runs every monkey and human dose scenario. It writes scenario-level CSV and
PKML files to a timestamped folder under
`02_APriori_PBPK_Workflow/SimsOutputs/SimulationResults/` and records the
selected folder in `SimsOutputs/latest_simulation_run.txt`. Downstream scripts
use this manifest rather than guessing which run to process.

### Stage 3: Evaluate the a priori predictions

```powershell
quarto render ".\02_APriori_PBPK_Workflow\Scripts\03_Process_Sims_Outputs.qmd"
```

This step loads the run named by `latest_simulation_run.txt` and then introduces
the observed concentration data for evaluation. It produces a self-contained
HTML report containing:

- observed-versus-predicted concentration-time plots;
- Cmax, AUC0-tlast, AUCinf, and clearance calculations;
- predicted/observed fold errors and two-fold accuracy summaries;
- AUCinf extrapolation diagnostics;
- complete scenario- and profile-level result tables;
- the R session information.

Observed and predicted AUC0-tlast are evaluated on matched observed sampling
times. Clearance is treated as evaluable only when the extrapolated fraction of
the observed AUCinf is no greater than 20%.

### Optional Stage 4: Run the local sensitivity analysis

```powershell
quarto render ".\02_APriori_PBPK_Workflow\Scripts\04_LocalSensitivityAnalysis.qmd"
```

This optional analysis changes target reference concentration, `kint`, and
`kdeg` one at a time to 0.1 or 10 times the a priori value and evaluates the
effect on predicted clearance. It is a local one-way sensitivity analysis, not
parameter fitting or a global uncertainty analysis. It requires Stages 1 and 2;
Stage 3 is not a prerequisite.

### Optional Stage 5: Create the supplementary fold-error tornado plot

```powershell
quarto render ".\02_APriori_PBPK_Workflow\Scripts\05_Supplementary_Fold_Error_Tornado_Plot.qmd"
```

This script reads the complete scenario-level table embedded in
`03_Process_Sims_Outputs.html`. It does not rerun simulations or recalculate PK
endpoints. It writes the plot and its source table under
`02_APriori_PBPK_Workflow/SimsOutputs/Figures/` and `Tables/`.

### Stage 6: Prepare study-design inputs

```powershell
quarto render ".\03_Study_Simulations\Scripts\Step1_Prepare_Study_Design_Inputs.qmd"
```

Step 1 does not run concentration-time simulations. It creates the reviewed,
reproducible input record for two truth models:

- nominal, uncalibrated Golimumab; and
- calibrated Nivolumab, using the a priori Anti-PD1 model structure with FcRn
  `Kd` set to 0.39 micromol/L. No uncalibrated Nivolumab arm is included.

For each molecule and each 30% or 60% coefficient-of-variation scenario, one
draw of FcRn `Kd`, target `Kd`, `koff`, `kint`, and `kdeg` defines one replicate.
Those five values are shared by all 50 monkeys and all doses in that replicate.
Body weight and target reference concentration vary between monkeys; target
reference concentration is not also included in the replicate-level draw.
Endogenous IgG and FcRn abundance/function are fixed between monkeys.

The full-scale configuration uses 100 replicates per molecule and variability
scenario, 50 monkeys, and 10 replicates per simulation checkpoint. Step 1 saves
only the consolidated R input object and the three downstream CSV files for
parameter draws, body-weight population, and target population under
`03_Study_Simulations/SimsOutputs/Step1_Inputs/`. Diagnostics remain in its
self-contained HTML report.

### Stage 7: Run the checkpointed truth simulations

```powershell
quarto render ".\03_Study_Simulations\Scripts\Step2_Run_Study_Design_Simulations.qmd"
```

Step 2 crosses each replicate with the same 50-monkey population and simulates
0.1, 1, 3, 10, and 30 mg/kg. This produces 100,000 population profiles before
sparse sampling: 2 molecules x 2 variability scenarios x 100 replicates x 50
monkeys x 5 doses. The profiles are divided among 200 independent checkpoints,
each containing 10 replicates or 500 profiles at one molecule, variability
scenario, and dose. A separate dense nominal typical-subject profile is also
simulated for every molecule and dose.

Validated checkpoints under
`03_Study_Simulations/SimsOutputs/Step2_Simulations/Checkpoints/` are reused when
the render is restarted. Set `STUDY_DESIGN_FORCE_RERUN=true` only for a
deliberate complete recomputation. Checkpoint compatibility is tied to the
saved Step 1 input checksum, so changed inputs cannot be silently mixed with an
earlier run.

### Stage 8: Post-process endpoints and candidate designs

```powershell
quarto render ".\03_Study_Simulations\Scripts\Step3_Postprocess_Study_Design_Results.qmd"
```

Step 3 calculates AUC0-28d, Cmax, and terminal clearance on the dense and sparse
grids. Candidate designs contain 2, 3, or 5 dose groups and 2, 3, or 6 distinct
monkeys per dose group. The dose sets are 1 and 10 mg/kg; 0.1, 1, and 10 mg/kg;
or all five doses. Monkeys are sampled without replacement within a dose group,
independently between dose groups. Designs containing the same dose and group
size share the same selected monkeys for that replicate, and the selected set
is used for all three endpoints.

The primary fold error compares each sparse study mean with the arithmetic mean
of the evaluable replicate-matched dense individual endpoints for the same
molecule, variability scenario, replicate, and dose. This is normally all 50
monkeys. A profile that still has no concentration-time output after the Step 2
batch and single-profile retries is excluded only from its matched dose cell;
the other doses for that monkey remain eligible, and sparse sampling uses the
same evaluable pool. A separate secondary output compares the sparse estimate
with the fixed nominal typical-subject endpoint. The latter captures design
error plus the shift of that replicate's truth from the nominal model, so it is
not substituted for the primary design-performance metric. Tables, figures,
the explicit failed-profile exclusion record, endpoint checkpoints, and the
consolidated result object are written under
`03_Study_Simulations/SimsOutputs/Step3_Results/`.

The 0.5- to 2-fold interval is a prespecified tutorial criterion, not a
universal decision threshold. Results are conditional on the truth models,
input distributions, population, dose grid, sampling schedule, and endpoint
rules used here.

### Minimal reproduction command sequence

With the supplied PKML models and prepared data, the core end-to-end analysis is:

```powershell
quarto render ".\02_APriori_PBPK_Workflow\Scripts\01_Setup_Configurations.qmd"
quarto render ".\02_APriori_PBPK_Workflow\Scripts\02_Run_Sims.qmd"
quarto render ".\02_APriori_PBPK_Workflow\Scripts\03_Process_Sims_Outputs.qmd"
quarto render ".\03_Study_Simulations\Scripts\Step1_Prepare_Study_Design_Inputs.qmd"
quarto render ".\03_Study_Simulations\Scripts\Step2_Run_Study_Design_Simulations.qmd"
quarto render ".\03_Study_Simulations\Scripts\Step3_Postprocess_Study_Design_Results.qmd"
```

Add the two optional `02_APriori_PBPK_Workflow` scripts when reproducing the
local-sensitivity and supplementary tornado-plot analyses.


---

## Reproducibility and quality checks

- Every Quarto file contains its own purpose, inputs, outputs, validation
  checks, and interpretation notes; the reports embed figures and session
  information.
- The scripts locate the repository root instead of relying on a user-specific
  working directory.
- The a priori simulation step records the exact timestamped output folder in
  `latest_simulation_run.txt`.
- The study-simulation scripts use fixed seeds, record their settings, save the
  required parameter-draw and population records, and checkpoint expensive
  simulation and endpoint batches. Stored checksums prevent downstream steps
  from accepting incompatible upstream artifacts.
- The repository does not include an `renv` lockfile. Match the recorded
  package versions when exact reproduction matters.
- Review warnings, failed-profile logs, inventory tables, and package versions
  before interpreting any result.

---

## Troubleshooting

### Project root not found

Run Quarto from this repository or one of its subfolders and retain the four
main numbered directory names. The scripts identify the project from those
folders.

### A generated workbook cannot be replaced

Close the workbook in Excel and rerun Stage 1. The configuration script is
expected to overwrite its generated files.

### A downstream script cannot find a simulation run

Run `02_APriori_PBPK_Workflow/Scripts/02_Run_Sims.qmd` successfully and confirm that
`02_APriori_PBPK_Workflow/SimsOutputs/latest_simulation_run.txt` contains the
name of an existing timestamped folder.

### A PKML parameter or output path is missing

Check that the intended target-specific PKML file was used and that entity
names and paths match the six-input mapping above. If a PK-Sim or MoBi entity
was renamed, update the matching R path deliberately.

### The study-simulation render was interrupted

If Step 2 was interrupted, rerender
`Step2_Run_Study_Design_Simulations.qmd`; valid simulation checkpoints are
reused. Do not delete its checkpoint directory unless a fresh run is intended.
Use `STUDY_DESIGN_FORCE_RERUN=true` only for a deliberate complete simulation
recomputation. If Step 3 was interrupted, rerender
`Step3_Postprocess_Study_Design_Results.qmd`; valid endpoint checkpoints are
reused. Use `STUDY_DESIGN_FORCE_POSTPROCESS=true` only when all endpoint
checkpoints should be recalculated.

### Package or runtime loading fails

Confirm the R version, installed package versions, the Windows prerequisites
for `rSharp`, and the system locale guidance in the official OSP package
documentation. Run the small package-loading check before starting the full
simulation workflow.

---

## Applying the workflow to another mAb

The following items must be supplied or reviewed explicitly:

1. The mAb target, molecular weight, species, route, dose levels, infusion or
   bolus duration, and intended context of use.
2. The six mechanistic inputs, with units, species, assay conditions, source,
   method, and an evidence-based uncertainty description.
3. The target's tissue-expression pattern, reference concentration,
   localization, turnover, internalization, and any soluble-target or shedding
   behavior that changes the appropriate model structure.
4. A compatible species- and target-specific PK-Sim/MoBi model and compiled
   PKML file. A model can be reused for another antibody against the same target
   only after confirming that its structure and entity mappings remain
   appropriate.
5. New rows in the prepared PK data files and parameter workbooks, preserving
   their existing schema. Observed PK data are required for retrospective
   evaluation but should remain outside model calibration if the goal is an a
   priori prediction.
6. Dose, sampling, uncertainty, population, and decision criteria appropriate
   to the new question. The current `03_Study_Simulations` scripts explicitly
   configure Golimumab and calibrated Nivolumab, including truth-model roles,
   uncertainty centers, variability hierarchy, dose grid, sampling grid, and
   reference assumptions. These settings must be reviewed and changed together.

For a new mAb against one of the five existing targets, the a priori workflow
(Stages 1-5, including the Docker `apriori` command) needs no code changes: add
the new rows to `00_Data/Monkey/mAb_data.csv`, `00_Data/Human/mAb_data_human.csv`
and the `Included` sheet of both parameter workbooks, using the same molecule name
everywhere. The human Route must state the infusion duration (for example
`IV 1hr Infusion`). The Docker comparison still checks the eight published mAbs
and lists the added mAb separately, because it has no published values to
compare with. Its predictions and fold errors appear in the Stage 3 report and
the fold-error table.

### How to use the workflow for another mAb using Claude?

[Claude Code](https://claude.com/claude-code) can make the input edits, run the
simulations and render the reports for a new mAb, while the modeler supplies
and checks every scientific value. The repository includes an agent skill
(`.claude/skills/pbpk-apriori/`) that Claude Code loads automatically, so it
already knows the file schemas, parameter names, PKML paths and the rules below.

**Before you start**

- Clone the repository with `git clone` (not a ZIP download) and install
  [Git](https://git-scm.com/).
- For simulations outside Docker: R 4.5 or later, ospsuite 12.4.x (not 13),
  esqlabsR, ggplot2, openxlsx and Quarto (see
  [Software and installation](#software-and-installation)). For the full a priori
  workflow, Docker Desktop is enough.
- The mAb's target must be one of the five modeled targets (`PD-1`, `PD-L1`,
  `VEGFA`, `IL-6R`, `TNFA`). A new target needs a new PKML built in PK-Sim/MoBi
  first (see `01_Models/README.qmd`).
- Collect the six mechanistic inputs from primary sources, with citation and
  assay method, and the molecular weight.

**Step 1. Add the parameters.** Open the repository folder in Claude Code and
send a prompt such as the one below, replacing everything in `<...>`. The
parameter names must match the workbook exactly.

```text
Create a git branch called <molecule>. On that branch I explicitly authorize these edits:
in the "Included" sheet of 00_Data/Monkey/Parameters.xlsx add drug name "<molecule>",
target name "<PD-1 | PD-L1 | VEGFA | IL-6R | TNFA>", Source "<citation>", Analytical
Method "<assay>", with these values:
Kd (FcRn) in endosomal space = <value> uM
Kd = <value> uM
koff = <value> 1/min
kint = <value> 1/h
Reference concentration = <value> nM
kdeg = <value> 1/h
Commit the change.
```

**Step 2. Simulate monkey doses.** The template
`02_APriori_PBPK_Workflow/Scripts/Simulate_New_mAb_Monkey.qmd` reads the new
rows, maps the target to its monkey PKML, simulates single IV bolus doses and
plots the profiles. Ask Claude:

```text
Render Simulate_New_mAb_Monkey.qmd for <molecule> at <doses> mg/kg with a molecular
weight of <MW> g/mol, save the report with the outputs, and commit them on the branch.
```

or render it yourself from `02_APriori_PBPK_Workflow/Scripts`:

```bash
quarto render Simulate_New_mAb_Monkey.qmd -P molecule:<molecule> \
  -P "doses_mg_kg:0.3, 1, 3, 10" -P molecular_weight_g_mol:<MW> \
  --output <molecule>_Monkey_Simulations.html
```

The CSV of simulated profiles and the plot are written to `outputs/<molecule>/`.
The script stops with an explicit message if the molecule, a parameter, a unit
or the target model is missing. These are **predictions only**; no observed data
are used.

**Step 3 (optional). Evaluate against observed data.** To obtain fold errors,
also add the molecule's observed PK rows to `00_Data/Monkey/mAb_data.csv` (and,
for human predictions, rows to `00_Data/Human/mAb_data_human.csv` and
`Parameters_human.xlsx`), then ask Claude to run the Docker `apriori` command
(Stages 1-5). The new mAb appears in the Stage 3 report and the fold-error
table, listed separately from the eight published mAbs.

The optional MCP server ([`mcp/README.md`](mcp/README.md)) is not needed for
these steps. It is useful for running the Docker pipeline and querying fold
errors or study-design results as structured data.

**Appropriate uses of an LLM**

A large language model can accelerate the adaptation while the modeler retains
scientific control. Useful tasks include:

- extracting candidate parameter values and assay context from user-supplied
  documents into a structured evidence table;
- drafting code changes that replace molecule-specific constants and file names
  consistently across all three study-simulation scripts;
- creating validation checklists and small test cases before launching the full
  virtual-population run;
- documenting assumptions, uncertainty distributions, and changes
  made for the new mAb.

An LLM should not generate/make-up for missing biological parameters, choose a model structure
without domain review, or treat a literature value as transferable across
species, targets, assay formats, or disease settings without justification.
Every extracted value should be checked against the primary source; every unit
conversion and parameter path should be verified; and all generated code should
be reviewed in a version-controlled branch and exercised first with a small
test run. Do not send confidential or proprietary molecule information to an
LLM service that has not been approved for that data.

A productive request to an LLM should provide the existing file schemas, the
new mAb and target, the six sourced mechanistic inputs, intended species and
routes, the PKML entity paths, the proposed dose and sampling design, and the
decision criteria. Ask for a traceable change plan and validation report in
addition to code changes. This keeps the LLM focused on reproducible adaptation
instead of unsupported scientific inference.


---

## Citation

Use the **Cite this repository** button on GitHub (generated from
[`CITATION.cff`](CITATION.cff)), and cite the accompanying publication.

## License

- **Code** (R and Quarto scripts, configuration helpers): [MIT License](LICENSE).
- **Data, models, documentation and figures** (`00_Data/`, `01_Models/`,
  rendered reports, README files and images):
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
  Reuse is permitted with attribution to this repository and the accompanying
  publication.

The observed concentration-time data were digitised from the published
studies and regulatory documents cited in `00_Data`; please also cite those
original sources. Mechanistic input values retain the citations listed in the
parameter workbooks.

This repository does not redistribute PK-Sim, MoBi, `ospsuite`, `esqlabsR` or
`rSharp`. Those tools are distributed by their authors under their own
licenses (GPL-2.0 for the Open Systems Pharmacology Suite and its R packages).
