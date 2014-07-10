Removed:
* MELA (now compiling with Ulascan fix, to be put back in)
* JETs
    * All jets variables in mela are -999 (or -1)
* Mu/Ele corrections (not sure they work with miniAOD format)
* Rho for Effetive area corrections forced to 1 as kt6PFJetsCentralNeutral and kt6PFJets are not available in the miniAOD event (move to dB correction?)
    * this in ZCandidate filler as well, see l212

* BDT removed from eleFiller (mvaNonTrigV0 is not a PAT::EGamma member)