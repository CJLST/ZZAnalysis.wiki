# Future Developments 
===================
No new development in master branch.
Developments that need to be tested/using  with existing 8TeV MCs have to go in the OnePathWorkflow branch.
All have to be ported to the miniAOD branch.


### Changes in the analysis strategy, to be proposed to the group
* **Selection flow**
   * Move selection of the candidate after all cuts; check the effect on reducible and irreducible background, also using additional "smart" cut [DONE]

* **Candidate choice**
 * Allow different strategies; in particular, legacy; best-KD [DONE]
 * Show the fraction of 4-correct-lepton over events where all 4 are available, for different startegies 
 * Implement VH discriminants. Then, try the method proposed by JHU for >5l events: choose by product of ggH*VBF*WH*ZH discriminants, where they apply. Not obvious then how to hanldle 5l and 6l cases as they could both be WH or ZH with one lost or one fake leptons, or >6l cases.
 * Any better criteria for leptonic VH, ttH? eg try to find a good W candidate with MET, or ways to tag the associated Z among on-shell pairs?

* **Jets**
 * Integrate q/g discriminant (different implementations in 5X and 7X)
   * How to use it to suppress g jets, anything smarter than a simple cut?
 * Clean jets with all good leptons [Simon]
    * Rationale: in WH, ZH, leptons are likely to also show up as jets. Also, doing this we can have a jet collection per event, and not per candidate, which greatly simplifies all the rest 
    * Need to check how this could affect truly VBF jets. It's enough to show that the fraction of dijet events in VBF samples does not drop significantly.
 * Choice of the two jets to be taken, when >2 are available
    * best-Djet was proposed; can be good for VBF but not necessarily for VH, V->qq
    * we could even use different criteria for VBF and VH, V->qq criteria since categories can be defined in cascade

* **Categorization**
 * Merge the branch Categorization into OnePathWorkflow [DONE]
 * Finalize proposal for new additional categories
      * Simplest option could be to split dijet into VBF-enriched and VH, V->qq enriched categories, + a "lepton-tag" category
      * Purity could be increased using e.g. q/g discriminant, W tag (l+MET transverse mass), b-tag, ...

* **Other**
 * Check the effect of kin fit on the Z1 (code is already in place)

### Technical developments in the CJLST code
* **Streamline Primary tree builder**
 * Add data/MC weights
 * Add sum-of-weights for product of all weights
 * Implement automatic handling of variables in trees.
   * Interface like book<T>(name); fill(variable, name); implemented with a map<string, T*> for each used T, where booking, assigning, and reset are handled automatically with a loop. It would have to handle per-event and per-candidate variables (stored as a vector). 
   * The current implementation does some "unrolling" of e.g. leptons into Lep1Pt, Lep2Pt etc. This would have to be handled in a different way in a generic code, e.g. leaving it up to the caller.
* **Rewrite MCHistoryTools**
 * handle different status codes of pythia 9
 * handle also Z->qq, nunu






