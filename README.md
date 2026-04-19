# nMonte3 — Community Fork with Quality-of-Life Improvements

## Credit and Attribution

**The nMonte algorithm and all core code are the work of Mark A.J. Huijbregts** (Mark Antonius Jan Huijbregts), Professor of Integrated Environmental Assessment at Radboud University, Nijmegen, Netherlands. Prof. Huijbregts is widely recognized for his research on uncertainty analysis and environmental impact assessments, including the application of Monte Carlo simulation techniques.

The original script is **nMonte3.R v10.4** (8 January 2018) by M.A.J. Huijbregts. This fork exists solely because no upstream repository could be found to submit these changes to. If such a repository exists or is created, these modifications should be contributed there instead.

**This fork adds no new algorithmic work.** The two changes are small wrappers around existing functionality that the original author had already implemented as separate utilities.

## What is nMonte?

nMonte is an R script that estimates genetic admixture composition using Monte Carlo simulation. Given a reference dataset of ancient and modern population samples (scored on admixture components) and a target individual, nMonte finds the mixture of reference populations that best approximates the target's admixture profile by minimizing the Euclidean distance, with a penalty term to discourage implausible distant admixtures.

### How it works

1. A batch of reference samples is randomly drawn from the dataset.
2. Over many iterations (cycles), the algorithm swaps individual samples in the batch, keeping a swap only if it reduces the objective function (squared distance to target + penalty × squared distance of the swapped sample).
3. The final batch composition is tallied by population label to produce percentage estimates.

## What This Fork Changes

Two parameters have been added to `getMonte()`. No original logic has been altered.

### `aggr` — Built-in Population Aggregation

The original script includes `aggr_pops()`, a utility that averages all individual samples belonging to the same population (splitting on `:` in row labels like `Orcadian:HGDP00806`). However, `aggr_pops()` returns a matrix while `getMonte()` expects a filename, so they could not be composed in a single call.

The `aggr` parameter integrates this step:

```r
# Aggregate with mean (default), then fit
getMonte('K36 - Reich 1240K.csv', 'target.csv', aggr=T)

# Aggregate with median instead
getMonte('K36 - Reich 1240K.csv', 'target.csv', aggr=median)

# Original behavior — no aggregation
getMonte('K36 - Reich 1240K.csv', 'target.csv')
```

### `minpct` — Filter Low-Percentage Noise

When using large reference datasets, the output often contains dozens or hundreds of populations contributing less than 1%, which can obscure the meaningful results. The `minpct` parameter hides populations below a given percentage threshold from the output:

```r
# Only show populations contributing 1% or more
getMonte('K36 - Reich 1240K.csv', 'target.csv', Nbatch=5000, minpct=1)

# Combine both features
getMonte('K36 - Reich 1240K.csv', 'target.csv', Nbatch=5000, aggr=T, minpct=1)

# Default behavior — show everything (minpct=0)
getMonte('K36 - Reich 1240K.csv', 'target.csv', Nbatch=5000)
```

The omitted populations are noted with a count in the output, e.g.:
```
(187 populations below 1% omitted)
```

## Full Parameter Reference

| Parameter | Default | Description |
|-----------|---------|-------------|
| `datafile` | *(required)* | CSV file with reference population admixture data |
| `targetfile` | *(required)* | CSV file with the target individual's admixture data |
| `omit` | `''` | Population name to exclude from the reference data |
| `Nbatch` | `500` | Number of samples drawn per batch (higher = slower but more stable) |
| `Ncycles` | `1000` | Number of optimization iterations |
| `save` | `F` | Filename to save output, or `F` to print to console only |
| `pen` | `0.001` | Penalty coefficient for distant admixtures |
| `aggr` | `F` | `T` to aggregate populations by mean, or pass a function (e.g. `median`) |
| `minpct` | `0` | Minimum percentage threshold for displaying populations in output |

## Example Usage and Output

```r
source('nMonte3_aggr.R')
getMonte('K36 - Reich 1240K.csv', 'aimsmall_superkit_k36.csv', Nbatch=5000, aggr=T, minpct=1)
```

Example output (abbreviated):

```
[1] "1. CLOSEST SINGLE ITEM DISTANCE%"
 Scotland_Viking_o.SG          Orcadian.SDG   England_IA_Roman.SG
             10.16755              10.20144              10.33642

[1] "2. FULL TABLE nMONTE"
[1] "penalty= 0.001"
[1] "Ncycles= 1000"
[1] "distance%=8.2746"

	 AimSmall

Scotland_Viking_o.SG,25.3
Orcadian.SDG,11.52
England_IA_Roman.SG,6.96
Norway_Viking_o2.SG,5.2
Iceland_Viking_1d.rel.VK110.VK230.SG,4.78
GBR.SG,2.8
England_LBA,2.7
Faroes_EarlyModern.SG,2.4
CEU.SG,1.84
Orcadian,1.56
Scotland_MBA,1.56
Scotland_Viking.SG,1.26
Germany_EBA_Unetice_published,1.1
Poland_BellBeaker_published,1
(187 populations below 1% omitted)
```

## Utility Functions (Unchanged)

These utilities from the original script are preserved as-is:

- **`aggr_pops(fileName, myFunc=mean)`** — Standalone population aggregation (still available for other uses).
- **`subset_data(dataFile, saveFile, ...)`** — Extract specific populations from a dataset into a new CSV.
- **`tab2comma(tabFile, commaFile)`** — Convert tab-separated to comma-separated CSV.

## Input File Format

Both data and target files must be comma-separated CSV with:
- First column: row labels (population names, optionally with `:sampleID` suffixes)
- Remaining columns: numeric admixture component values
- A header row with component names
- Column names must match exactly between data and target files

## Licensing

The original nMonte3.R script by Mark A.J. Huijbregts was distributed without an explicit license. Out of respect for the original author's rights, this fork does not impose any new license. If you use or redistribute this code:

1. **Credit Mark A.J. Huijbregts** as the original author of nMonte.
2. Do not misrepresent these modifications as the original author's work.
3. If an official repository or license for nMonte is established, defer to it.

The modifications in this fork are offered freely to the community with no claim of ownership. If Prof. Huijbregts or any authorized maintainer wishes to incorporate, relicense, or request removal of these changes, that request will be honored.
