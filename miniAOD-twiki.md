Recipe to compile is in checkout_70X.csh

//RH marks the code pieces removed for running on minAOD

Keep a look at the sync twiki here (plots as well):
https://twiki.cern.ch/twiki/bin/viewauth/CMS/ImplementationOfThe4lAnalysisFlowOnMiniAODs

**Removed:**
* Mu/Ele scale corrections (not sure they work with miniAOD format)
* Rho for electron effective area corrections using fixedGridRhoFastjetAll. Not clear if fixedGridRhoFastjetCentralNeutral should be used instead. (note: muons use deltabeta)
    * Retune EA for electrons
    * Try PF-weighted isolation, for both electrons and muons. cf: [Giovanni's implementation](https://github.com/gpetruc/cmg-cmssw/commit/37f6ec824d9c3f6d162ffa8e81e7fc9953850144#diff-d41d8cd98f00b204e9800998ecf8427e)
    * iso Cuts to be retuned
* BDT removed from eleFiller (mvaNonTrigV0 is not a PAT::EGamma member)
* prePathCounter not added anymore to Nevt_Gen in HZZ4lNtupleMaker (not working when lumisection changes)
* FSR/Photons removed (#define USE_FSR in ZCandidateFiller). CF recipe from Hengne

**Other remarks:**
* No requiremerents (apart from selection cuts) on leptons, just using the slimmedMuons/Electrons label from miniAOD
* JETs
    * in VBFCandidateJetSelector looseJetID disabled (I think it is already requested by miniAOD format, but need TBC)
    * Jet energy scale correction removed (PFJetCorrector)
    * No uncOn4Vector information in pat::Jet, set to 0 everywhere
    * Can we use reco::PFJet instead of pat::Jet?
* Changed SIP in muon, now done the same way as ele (should be fine)

**Ongoing issues:**
* Some events get the warning: _"All preselection flags are false, either the data is too old or electrons were not preselected."_ Is it serious? 
This comes from [GsfElectron::ecalDriven()](https://cmssdt.cern.ch/SDT/lxr/source/DataFormats/EgammaCandidates/src/GsfElectron.cc?v=CMSSW_7_0_6#151), which is called in CompositeCandMassResolution.cc. It seems that  passingMvaPreselection() is always false. Probably the ecalDriven() should check for passingPflowPreselection() as well? cf. https://cmssdt.cern.ch/SDT/lxr/source/DataFormats/EgammaCandidates/interface/GsfElectron.h?v=CMSSW_7_0_6#622
* 50% Higgs candidates apparently have no daughter in MC history. Moreover, with/without daughter Higgses are alternated in the event. Fishy. How should we treat them?
* **ATTENTION**: as visible in the implementation twiki, lepton RECO efficiency is way too low. Nor FSR nor correction can explain this. The issue is in the GoodLeptons flag: only 34% Z candidates pass ZLEPTONSEL flag in the miniAOD, against 83% in the old powheg samples. This is more likely to me to be an issue with the ZISO requirements than with the isGood (isGood would have been noticed by lots of people by now)
