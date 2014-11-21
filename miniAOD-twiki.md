The onepathWorkflow/miniAOD implementation is now READY :) (with the caveats below, that affects both giacomo_miniAOD and miniAOD)

Use the giacomo_miniAOD for the old (legacy) workflow

Use the miniAOD branch for the onepath workflow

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
* FSR/Photons=>CF recipe from Hengne (to remove comment #define USE_FSR in ZCandidateFiller). 

**Other remarks:**
* No requiremerents (apart from selection cuts) on leptons, just using the slimmedMuons/Electrons label from miniAOD
* JETs
    * in VBFCandidateJetSelector looseJetID disabled (I think it is already requested by miniAOD format, but need TBC)
    * Jet energy scale correction removed (PFJetCorrector)
    * No uncOn4Vector information in pat::Jet, set to 0 everywhere
    * Can we use reco::PFJet instead of pat::Jet?
* Changed SIP in muon, now done the same way as ele (should be fine)
* for some reason affecting miniAOD only and not giacomo_miniAOD: I had to set SIP[i] = leptons[i]+"SIP" in hzz4lntuplemaker, otherwise lepton SIP is set to 0. (possibly I hardcoded it in some plugin?)

**Ongoing issues:**
* Some events get the warning: _"All preselection flags are false, either the data is too old or electrons were not preselected."_ Is it serious? 
This comes from [GsfElectron::ecalDriven()](https://cmssdt.cern.ch/SDT/lxr/source/DataFormats/EgammaCandidates/src/GsfElectron.cc?v=CMSSW_7_0_6#151), which is called in CompositeCandMassResolution.cc. It seems that  passingMvaPreselection() is always false. Probably the ecalDriven() should check for passingPflowPreselection() as well? cf. https://cmssdt.cern.ch/SDT/lxr/source/DataFormats/EgammaCandidates/interface/GsfElectron.h?v=CMSSW_7_0_6#622
* 50% Higgs candidates apparently have no daughter in MC history. Moreover, with/without daughter Higgses are alternated in the event. Fishy. How should we treat them?
* FSR is not applied to electrons for some unknown reason. TBC with Hengne, as I can't find any culprit in the CJLST code

**Notes on releases**
**Release 7_2_0**
* Same recipe as 70x
* To run 70X please refer to commit 09ec92b1318eca8e1f018260a46748b4eacd56a9
* in ntupleProducer.cc
    * ele mva changed to mva_Isolated
    * trackerExpectedHitsInner not available anymore, changed to valid/lost hits (also in EleFiller,MasterPy)