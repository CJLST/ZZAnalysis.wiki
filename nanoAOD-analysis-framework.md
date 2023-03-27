A simple H4l analysis framework based on nanoAODs is being developed in branch [Run2_UL22_nano](https://github.com/CJLST/ZZAnalysis/tree/Run2UL_22_nano/) under the "package" ZZAnalysis/NanoAnalysis.

Quick pointers:
* The steering file is [NanoAnalysis/python/nanoZZ4lAnalysis.py](https://github.com/CJLST/ZZAnalysis/blob/Run2UL_22_nano/NanoAnalysis/python/nanoZZ4lAnalysis.py). This specifies which modules are runs, cuts, etc.
* To run local tests, sync etc, an example is provided in [ZZAnalysis/NanoAnalysis/test/runLocal.py](https://github.com/CJLST/ZZAnalysis/blob/Run2UL_22_nano/NanoAnalysis/test/runLocal.py). (run with `python runLocal.py`)
* For full production using condor batches, csv files are located in [ZZAnalysis/NanoAnalysis/test/prod](ZZAnalysis/NanoAnalysis/test/prod). Submission works in the same way as for the miniAOD framework (see [documentation](https://github.com/CJLST/ZZAnalysis/wiki/SubmittingJobs)). 

Output files are nanoAOD with additional variables for leptons, FSR, ZZ candidates, Z candidates, ZLL control regions:
* [Muon|Electron]_ZZFullSel : lepton passes the full selection criteria (including isolation)
* [Muon|Electron]_ZZFullID : lepton passes all ID criteria (excluding isolation)
* [Muon|Electron]_ZZRelaxedId : lepton passes the relaxed ID criteria for extra leptons in CRs
* [Muon|Electron]_ZZRelaxedIdNoSIP : same as above but, with no SIP cut (for the SIP method CR)
* [Muon|Electron]_passIso : lepton passes isolation. This is currently always true for electrons (isolation is in the BDT)
* [Muon|Electron]_pfRelIso03FsrCorr : isolation value
* [Muon|Electron]_fsrPhotonIdx: index of associated photon in the FSR collection (override the original association in nanoAODs)
* ZZ_* : collection of 4l candidates.





