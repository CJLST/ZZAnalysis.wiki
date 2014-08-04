Recipe to compile is in checkout_706.csh

//RH marks the code pieces removed for running on minAOD

Keep a look at the sync twiki here (plots as well):
https://twiki.cern.ch/twiki/bin/viewauth/CMS/ImplementationOfThe4lAnalysisFlowOnMiniAODs

**Removed:**
* Mu/Ele corrections (not sure they work with miniAOD format)
* Rho for Effetive area corrections using fixedGridRhoFastjetAll instead of kt6PFJetsCentralNeutral and kt6PFJets
    * move to dB correction?
    * No value for 2015 yet, using 2012 ones
    * this in ZCandidate filler as well, see l212
* BDT removed from eleFiller (mvaNonTrigV0 is not a PAT::EGamma member)
* prePathCounter not added anymore to Nevt_Gen in HZZ4lNtupleMaker (not working when lumisection changes)
* FSR/Photons

**Other remarks:**
* No requiremerents (apart from selection cuts) on leptons, just using the slimmedMuons/Electrons label from miniAOD
* JETs
    * in VBFCandidateJetSelector looseJetID disabled (I think it is already requested by miniAOD format, but need TBC)
    * No uncOn4Vector information in pat::Jet, set to 0 everywhere
    * Can we use reco::PFJet instead of pat::Jet?
* Changed SIP in muon, now done the same way as ele (should be fine)

**Ongoing issues:**
* Some events get the warning: _"All preselection flags are false, either the data is too old or electrons were not preselected."_ Is it serious?
* 50% Higgs candidates apparently have no daughter in MC history. Moreover, with/without daughter Higgses are alternated in the event. Fishy. How should we treat them?
* **ATTENTION**: as visible in the implementation twiki, lepton RECO efficiency is way too low. Nor FSR nor correction can explain this. The issue is in the GoodLeptons flag: only 34% Z candidates pass ZLEPTONSEL flag in the miniAOD, against 83% in the old powheg samples. This is more likely to me to be an issue with the ZISO requirements than with the isGood (isGood would have been noticed by lots of people by now)
