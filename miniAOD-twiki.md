Recipe to compile is in checkout_706.csh

**Removed:**
* JETs
    * All jets variables in mela are -999 (or -1)
* Mu/Ele corrections (not sure they work with miniAOD format)
* Rho for Effetive area corrections forced to 1 as kt6PFJetsCentralNeutral and kt6PFJets are not available in the miniAOD event (move to dB correction?)
    * this in ZCandidate filler as well, see l212
    * is 1 a reasonable value??
* BDT removed from eleFiller (mvaNonTrigV0 is not a PAT::EGamma member)

**Other remarks:**
* No requiremerents (apart from selection cuts) on leptons, just using the slimmedMuons/Electrons label from miniAOD

**Ongoing issues:**
* The analyzer crashes after ~100 events because of missing "prePathCounter". On the other hand, dumpUserData works just fine for all 9200 events
    * it is because the lumisection changes (40->41)
* Some events get the warning: _"All preselection flags are false, either the data is too old or electrons were not preselected."_ Is it serious?
