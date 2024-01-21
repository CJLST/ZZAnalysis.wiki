A simple H4l analysis framework based on nanoAODs is being developed in branch [Run3](https://github.com/CJLST/ZZAnalysis/tree/Run3/) under the "package" ZZAnalysis/NanoAnalysis. This version can be used to run on both Run2 and Run3 nanoAODs. The only caveat is that current centrally-prouced Run2 nanoAODs are done in nanoAODv9, which does not include full information on FSR and on HZZ electron ID.

Quick pointers:
* The steering file is [NanoAnalysis/python/nanoZZ4lAnalysis.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/nanoZZ4lAnalysis.py). This specifies which modules are runs, cuts, etc.
* To run local tests, sync etc, an example is provided in [ZZAnalysis/NanoAnalysis/test/runLocal.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/runLocal.py). (run with `python runLocal.py`)
* For full production using condor batches, csv files are located in [ZZAnalysis/NanoAnalysis/test/prod](ZZAnalysis/NanoAnalysis/test/prod). Submission works in the same way as for the miniAOD framework (see [documentation](https://github.com/CJLST/ZZAnalysis/wiki/SubmittingJobs)).
**IMPORTANT**: contrary to what happens with the miniAOD tree maker, they python executable in the batch scripts depends directly on the .py code 
in the working area. The py code should therefore not be modified while production is being run.

Output files are nanoAOD with additional variables for leptons, FSR, ZZ candidates, Z candidates, ZLL control regions:
* Lepton variables, added in [lepFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/lepFiller.py)
  * `[Muon|Electron]_ZZFullSel`: lepton passes the full selection criteria (including isolation)
  * `[Muon|Electron]_ZZFullSelNoSIP`: lepton passes the full selection criteria (including isolation), except for SIP; to be used for the SIP CR
  * `[Muon|Electron]_ZZFullID`: lepton passes all ID criteria (excluding isolation)
  * `[Muon|Electron]_ZZRelaxedId`: lepton passes the relaxed ID criteria; to be used for 3P1F, 2P2F and SS CRs
  * `[Muon|Electron]_ZZRelaxedIdNoSIP`: same as above but, with no SIP cut. This is the minimum subset of requirements for all CRs.
  * `[Muon|Electron]_passIso`: lepton passes isolation. This is currently always true for electrons since isolation is included in the electron BDT)
  * `[Muon|Electron]_pfRelIso03FsrCorr`: isolation value
  * `[Muon|Electron]_fsrPhotonIdx`: index of associated photon in the FSR collection (overridin the original association in input nanoAODs)
* Collections of Z, ZZ, ZLL candidates, created in (ZZFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/ZZFiller.py)
  * `ZZCand_*`: Signal region candidates. The "best candidate" in the event is the one with index `bestCandIdx`
  * `ZCand_*`: Z candidates passing the full selection. The "best Z" in the event (defined as the one with mass closest to m_Z) is the one with index `bestZIdx`. This collection is used to tag events with extra Zs in categorization.
  * `ZZLLCand_*`: Control region candidates. The indices of selected CR candidates are:
    * `ZLLbestSSIdx` : SS CR
    * `ZLLbest2P2FIdx`: 2P2F CR
    * `ZLLbest3P1FIdx`: 3P1F CR
    * `ZLLbestSIPCRIdx`: SIP method
* Extra information for selected candidates, to be used for categorization, added in [ZZFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/ZZExtraFiller.py)
  * `ZZCand_nExtraLep`: number of extra leptons
  * `ZZCand_nExtraLep`: number of extra Zs
  * (more to be added; eg jets etc)
* Trigger selection: [triggerAndSkim.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/triggerAndSkim.py): stores information on passed paths, handles precedence rules for data PDs based on triggers
  * `HLT_passZZ4l`: the event passes the trigger the PD precedence vetoes
  * `HLT_passZZ4lEle`, `HLT_passZZ4lMu`, `HLT_passZZ4lMuEle`: the event passes the ele, mu, or MuEle triggers
* MC truth information: [mcTruthAnalyzer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/mcTruthAnalyzer.py)
  * `GenZZ_FinalState` = product of pdgId's of the four leptons from ZZ
  * `GenZZ_mass` = mass of the 4l system (pre-FSR)
  * `GenZZ_Z1l1Idx` etc. = index of the 4 gen leptons in the GenPart collection (pre-FSR)
  * `FsrPhoton_genFsrIdx`: index of GenPart matched to photons in the FsrPhoton collection (closest gen FSR from Z->l)
  * *to be added: associated leptons, bosons...*
* gen-level information for fiducial measurements: [genFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/genFiller.py)
  * `FidZZ_*: gen-level candidate for the fiducial selection
  * `FidDressedLeps_*`: dressed leptons for the fiducial sel
  * `passedFiducial`: true for events that pass fiducial sel

**Full, up-to-date auto-generated documentation of all tree content is available [here](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md).**




