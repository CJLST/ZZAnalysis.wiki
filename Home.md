# General information

Information on checking out the package is given in the [project main page](https://github.com/CJLST/ZZAnalysis).

# Branches/tags
Currently active branches/tags: 
* [**Run3**](https://github.com/CJLST/ZZAnalysis/tree/Run3/): Current default branch. **HIG-24-013** and subsequent Run3 papers. Port to CMSSW 13/14 and python3; intended to run on Run3 data/MC with the new fwk based on nanoAODs [(NanoAnalysis)](https://github.com/CJLST/ZZAnalysis/tree/Run3/NanoAnalysis). The Run2 miniAOD fwk is only partially supported, for cross-checks and validation, but not actively developed.
* [**Run2UL_22**](https://github.com/CJLST/ZZAnalysis/tree/Run2UL_22/):  Final version for Run2 UL analyses (miniAOD framework)

Branches used for past results:
* [**Run2_CutBased_BTag16**](https://github.com/CJLST/ZZAnalysis/tree/Run2_CutBased_BTag16/): Used for **HIG-19-001**. Frozen.
* [**Run2_CutBased_UL**](https://github.com/CJLST/ZZAnalysis/tree/Run2_CutBased_UL/): Run II differential analysis (**HIG-21-009**). Samples: `RunIIUL/` (tag: [UL-DifferentialProd](https://github.com/CJLST/ZZAnalysis/tree/UL-DifferentialProd)). Different selection for the best ZZ candidate, byBestZ1bestZ2 instead of byBestKD.

for information on which tree sets were used for a given result, please refer to [this page](https://github.com/CJLST/ZZAnalysis/wiki/Central-tree-sets).

# NanoAOD framework (for Run3)
A simple nanoAOD framework based on nanoAODTools is maintained branch [Run3](https://github.com/CJLST/ZZAnalysis/tree/Run3). See [this page](https://github.com/CJLST/ZZAnalysis/wiki/nanoAOD-analysis-framework) for details.

## Synchronization
In order to run synchronization as described in [the sync wiki page](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsZZ4lRunIII#Synchronization_Exercise), customize and run the script [runSync.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/runSync.py). This produces a trimmed-down tree `ZZ4lSync.root` and the corresponding html documentation file, `ZZ4lSync.html`

**Important:** Please note that the result will include the effect of any local modification in the working area, but not any variables/customizations that are used in specific csv files for a given analysis, so if these need to be included in the sync they have to be imported in the script.

# Processing samples
See the [Submitting Jobs page](SubmittingJobs) for instructions on how to use batch scripts for processing samples.

