A simple H4l analysis framework based on nanoAODs is being developed in branch [Run3](https://github.com/CJLST/ZZAnalysis/tree/Run3/) under the "package" [ZZAnalysis/NanoAnalysis](https://github.com/CJLST/ZZAnalysis/tree/Run3/NanoAnalysis). This version can be used to run on both Run2 and Run3 nanoAODs. The only caveat is that current centrally-prouced Run2 nanoAODs are done in nanoAODv9, which does not include full information on FSR and on HZZ electron ID.

Quick pointers:
* The steering file is [NanoAnalysis/python/nanoZZ4lAnalysis.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/nanoZZ4lAnalysis.py). This specifies which modules are runs, cuts, etc.
* To run local tests, sync etc, an example is provided in [ZZAnalysis/NanoAnalysis/test/runLocal.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/runLocal.py). (run with `./runLocal.py`)
* For full production using condor batches, csv files are located in [ZZAnalysis/NanoAnalysis/test/prod](ZZAnalysis/NanoAnalysis/test/prod). Submission works in the same way as for the miniAOD framework (see [documentation](https://github.com/CJLST/ZZAnalysis/wiki/SubmittingJobs)).
**IMPORTANT**: contrary to what happens with the miniAOD tree maker, they python executable in the batch scripts depends directly on the .py code 
in the working area. **The py code should therefore not be modified while production is being run**.
* Corrections and calibrations are applied during processing: see the [Corrections and calibrations](Corrections_and_calibrations) page.

## `Event` tree format
Output files are nanoAOD files, **skimmed** to keep only interesting events (for the signal or control region, **filtered** to include only the variables relevant to the analysis, and **extended** with additional variables for leptons, FSR, ZZ candidates, Z candidates, ZLL and ZL control regions. 

The **full documentation** of the tree content is available [in this auto-generated file](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md). Additional details:

#### Signal region candidates ([ZZCand](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#zzcand) block)
Filled in [ZZFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/ZZFiller.py).
**Each event may contain zero, one, or more SR candidates**, depending on how the job is configured.  The "best candidate" in the event is the one with index `bestCandIdx`. A value of -1 means the event has no SR candidate; bestCandIdx should therefore always be checked:
```
theZZ = None
if bestCandIdx >=0 :
   ZZs = Collection(event, 'ZZCand')
   theZZ = ZZs[bestCandIdx]
```
Only for the best candidate in the event, some extra information is addedx added in [ZZExtraFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/ZZExtraFiller.py), to be used for categorization:
* `ZZCand_nExtraLep`: number of extra leptons
* `ZZCand_nExtraLep`: number of extra Zs
(more to be added; eg jets etc)

#### Z+LL control region candidates ([ZLLCand](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#zllcand) block) 
Also filled in [ZZFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/ZZFiller.py).

ZLL CR candidates for all CRs (SS, 2P2F, 3P1F, SIP) are stored toghether in this block, and only for events with no SR candidate.
At most 1 candidate per CR is stored. The block can therefore contain between zero, and 4 candidates. The candidate to be used for each specific CR is given by the variables:
    * `ZLLbestSSIdx` : index of the SS CR candidate in the ZLL block (-1 if none)
    * `ZLLbest2P2FIdx`: ditto, for 2P2F CR
    * `ZLLbest3P1FIdx`: ditto, 3P1F CR
    * `ZLLbestSIPCRIdx`: ditto, for SIP method CR

#### Z candidates passing full selection ([ZCand](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#zcand) block) 
Also filled in [ZZFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/ZZFiller.py).

This block includes Z candidates passing the SR selection requirements (full lepton selection, mass cuts). It is stored so that other collections can refer to Zs in the event (eg: Z+L collection, extra Zs in categorization).
The variable `bestZIdx` stores the index of the "best Z" in the event, defined as the one with mass closest to m_Z.

#### Z+L control region candidates ([ZLCand](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#zlcand) block) 
Also filled in [ZZFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/ZZFiller.py).

Z+L candidates are made in events with a Z passing the full selection + exactly one lepton passing the relaxed selection. By construction, an event with a Z+L candidate can therefore not contain SR or ZLL CR candidates.
For this CR, 
* `ZLCand_lepIdx` is the index of the extra lepton in the merged Electron+Muon collection. A value of -1 means that no Z+L candidate is present in the event.
* The Z of the ZL candidate is always the best Z in the event, ie: `ZCand[bestZIdx]`

#### Additional Lepton variables ([Electron](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#electron) and [Muon](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#muon) blocks)
These are filled in [lepFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/lepFiller.py)
* `[Muon|Electron]_ZZFullSel`: lepton passes the full selection criteria (including isolation)
* `[Muon|Electron]_ZZFullSelNoSIP`: lepton passes the full selection criteria (including isolation), except for SIP; to be used for the SIP CR
* `[Muon|Electron]_ZZFullID`: lepton passes all ID criteria (excluding isolation)
* `[Muon|Electron]_ZZRelaxedId`: lepton passes the relaxed ID criteria; to be used for 3P1F, 2P2F and SS CRs
* `[Muon|Electron]_ZZRelaxedIdNoSIP`: same as above but, with no SIP cut. This is the minimum subset of requirements for all CRs.
* `[Muon|Electron]_passIso`: lepton passes isolation. This is currently always true for electrons since isolation is included in the electron BDT)
* `[Muon|Electron]_pfRelIso03FsrCorr`: isolation value
* `[Muon|Electron]_fsrPhotonIdx`: index of associated photon in the FSR collection (overridin the original association in input nanoAODs)
* `[Muon|Electron]_dataMC*`: data/MC scale factor and systematics. These is filled in [lepDataMCWeight.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/lepDataMCWeight.py)


#### `Lepton` collection
Given that lepton indices in ZZ, Z and ZL collections refer to the merged Electron+Muon collection, a subset of lepton branches is copied in the `Lepton` collection so that it can be referenced directly. 

#### `Jets` collection 
Filled in [jetFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/jetFiller.py).
A set of variable is added for quick selection of Jets and retrieval of jet-related info:
* `Jet_ZZId`: jet pass ID criteria (`TightID + TightLeptonVeto + |eta| < 5`)
* `Jet_ptThreshold`: jet pass the pT threshold (30 GeV except for some forward regions in some eras where this is raised to 50 according to JME recommendations)
* `Jet_ZZMask`: Jet cleaning. If interpreted as a bool, True = jet overlaps with a P lepton, or with the F leptons of all CR candidates present in the event ("inclusive" cleaning).
The value can also be interpreted a bitmask in ZLL CR, so that it is possible to clean only jets that overlap with F leptons of one specific CR candidate (as well as all P leptons in the event); for this purpose, jets with `Jet_ZZMask&(1|1<<CR_BIT)` should be discarded, where CR_BIT is: 2 for SS CR; 3 for 2P2F CR; 4 for 3P1F CR.  

The standard jet selection should therefore be: 

```Jet_ZZId and Jet_pt>Jet_ptThreshold and Jet_ZZMask&(1|1<<CR_bit)``` 

"Inclusive" CR cleaning is an acceptable approximation, with slight over-cleaning in events that contain ZLL candidates in different CRs; it corresponds to: 

```Jet_ZZId and Jet_pt>Jet_ptThreshold and bool(Jet_ZZMask)```
 
The following per-event variables are also pre-computed for jets passing the above requirements with "inclusive" cleaning of CRs):
* `nCleanedJetsPt30`: number of jets
* `JetLeadingIdx`, `JetSubleadingIdx`: index of leading and subleading jets

#### Trigger selection info 
Filled in [triggerAndSkim.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/triggerAndSkim.py)
We store information on passed paths, taking into accound precedence rules for data PDs based on triggers (to avoid double-counting of the same events in different PDs):
  * `HLT_passZZ4l`: the event passes the trigger and the PD precedence veto rules
  * `HLT_passZZ4lEle`, `HLT_passZZ4lMu`, `HLT_passZZ4lMuEle`: the event passes the ele, mu, or MuEle triggers

#### MC truth information ([GenZZ](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#genzz) block)
Filled in [mcTruthAnalyzer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/mcTruthAnalyzer.py):
  * `GenZZ_FinalState` = product of pdgId's of the four leptons from ZZ
  * `GenZZ_mass` = mass of the 4l system (pre-FSR)
  * `GenZZ_Z1l1Idx` etc. = index of the 4 gen leptons in the GenPart collection (pre-FSR)
  * `FsrPhoton_genFsrIdx`: index of GenPart matched to photons in the FsrPhoton collection (closest gen FSR from Z->l)
  * *to be added: associated leptons, bosons...*

#### Gen-level information for fiducial measurements ([FidZ](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#fidz), [FidZZ](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#fidzz) and [FidDressedLeps](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/ZZ4lNanoDoc.md#fiddressedleps) blocks)
Filled in [genFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/genFiller.py)
  * `FidZZ_*: gen-level ZZ candidate for the fiducial selection
  * `FidZ_*: gen-level Z candidates for the fiducial selection
  * `FidDressedLeps_*`: dressed leptons for the fiducial sel
  * `passedFiducial`: true for events that pass fiducial sel

#### Event weights for MC
Filled in [weightFiller.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/weightFiller.py)
* `overallEventWeight` : this is the product of all relevant weights, **except for the data/MC efficiency correction** (computed from lepton SFs), which depends on the candidate being considered. It includes:
```overallEventWeight = XS * Generator_weight * puWeight * K```
where:
* `XS` is propagated from the XS*BR value in the csv file (note: this is not stored as a separate variable in the tree)
* `Generator_weight` is the event weight from the generator, present in the imput nanoAOD
* `puWeight` is the PU reweighting weight, computed in [puWeightProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/puWeightProducer.py)
* `K` is the product of the following variables, which are stored in the tree for debugging purposes, if relevant for the specific sample being processed (controlled by options in the csv file):
  * `KFactor_QCD_qqZZ_M_Weight` : QCD K-factor for qqZZ only
  * `KFactor_QCD_ggZZ_Nominal_Weight`: QCD K-factor for ggZZ only
  * `KFactor_EW_qqZZ_Weight`: EW K-factor for qqZZ only. **NOTE:** implementation of this is currently missing, so this is currently 1.
  * `ggH_NNLOPS_Weight`: reweighting of ggH for njets and pT

**Note that `overallEventWeight` should be multiplied by the data/MC efficiency for the chosen candidate**, i.e.:
```ZZCand_dataMCWeight[bestCandIdx]```

### Normalization of event weights
The sum of weights for all events is stored in the Runs tree in the nanoAOD file.
A helper to extract the normalization is available [here](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/tools.py#L82).

Cf [usage example](https://github.com/CJLST/ZZAnalysis/blob/02d116c45c56da8be40c8e4d9f7119f10dcc0fe5/NanoAnalysis/test/NanoPlotter/H4l_fill.py#L78).

## The `AllEvents` tree
For MC signals, it is often required to keep selected generator-level information on all events, with no filtering or selection (e.g. for fiducial studies, reweighting etc.) To avoid keeping in the trees all reco-level quantities for all events, which would result in very large trees, selected information is cloned in a separate tree, `AllEvents`, for all events.


## Re-producing nanoAODs from miniAODs
For testing and development, it may be necessary to privately produce nanoAODs with additions/changes. Instructions are available [here](https://gitlab.cern.ch/cms-nanoAOD/nanoaod-doc/-/wikis/Instructions/Private%20production). 

Specifically, for nano v12 MC (current version of our datasets):

`setenv GT 130X_mcRun3_2022_realistic_v5
setenv ERA Run3
cmsDriver.py NANO -s NANO --mc --conditions ${GT} --era ${ERA} --eventcontent NANOAODSIM --datatier NANOAODSIM --customise_commands="process.add_(cms.Service('InitRootHandlers', EnableIMT = cms.untracked.bool(False)));process.MessageLogger.cerr.FwkReport.reportEvery=1000" -n -1 --no_exec
`

This produces a configuration `NANO_NANO.py` that can be edited to set the input sample and run with `cmsRun`.

## Synchronization
In order to run synchronization as described in [the sync wiki page](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsZZ4lRunIII#Synchronization_Exercise), customize and run the script [runSync.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/test/runSync.py). This produces a trimmed-down tree `ZZ4lSync.root` and the corresponding html documentation file, `ZZ4lSync.html`

**Important:** Please note that the result will include the effect of any local modification in the working area, but not any variables/customizations that are used in specific csv files for a given analysis, so if these need to be included in the sync they have to be imported in the script.



