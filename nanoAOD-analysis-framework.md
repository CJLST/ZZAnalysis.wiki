A simple H4l analysis framework based on nanoAODs is being developed in branch [Run2_UL22_nano](https://github.com/CJLST/ZZAnalysis/tree/Run2UL_22_nano/) under the "package" ZZAnalysis/NanoAnalysis.

Quick pointers:
* The steering file is ZZAnalysis/NanoAnalysis/python/nanoZZ4lAnalysis.py. This specifies which modules are runs, cuts, etc.
* To run local tests, sync etc, an example is provided in ZZAnalysis/NanoAnalysis/test/runLocal.py. (run with `python runLocal.py`)
* For full production using condor batches, csv files are located in ZZAnalysis/NanoAnalysis/test/prod. Submission works in the same way as for the miniAOD framework (see [documentation](https://github.com/CJLST/ZZAnalysis/wiki/SubmittingJobs)). 
