Recipe to compile is in checkout_706.csh

//RH marks the code pieces removed for running on minAOD

**Removed:**
* JETs
    * All jets variables in mela are -999 (or -1)
* Mu/Ele corrections (not sure they work with miniAOD format)
* Rho for Effetive area corrections forced to 1 as kt6PFJetsCentralNeutral and kt6PFJets are not available in the miniAOD event (move to dB correction?)
    * this in ZCandidate filler as well, see l212
    * is 1 a reasonable value??
* BDT removed from eleFiller (mvaNonTrigV0 is not a PAT::EGamma member)
* prePathCounter not added anymore to Nevt_Gen in HZZ4lNtupleMaker (not working when lumisection changes)

**Other remarks:**
* No requiremerents (apart from selection cuts) on leptons, just using the slimmedMuons/Electrons label from miniAOD

**Ongoing issues:**
* Some events get the warning: _"All preselection flags are false, either the data is too old or electrons were not preselected."_ Is it serious?
* the hCounters histogram is not filled properly