This page list currently implemented corrections in the HZZ nanoAOD framework.

Notes:
- Run II (16, 17, 18) refer to the nanoAODv15 samples. 
- The reference for official POG corrections is https://cms-analysis-corrections.docs.cern.ch/.
- Muon and electron SFs are analysis-specific since the HZZ-specific lepton ID are used in the analyisis, cf. the [analysis wiki page](https://twiki.cern.ch/twiki/bin/view/CMS/HiggsZZ4lRunIII) 
- Table legend:
   - "H" means correction is based on hardcoded code or histograms files
   - ✔️: correction is based on centrally provided correctionlib files
   - ❌: corrections not yet available
   - 🚧 : correction is available, to be implemented 
   - "-": N/A


| Correction&nbsp;&nbsp;&nbsp;&nbsp; | Set up in | correctionlib module | 16   | 17  | 18  | 22  | 23  | 24  | 25  | 26 |   Notes      |
| ---                            | ---       | ---                  | ---  | --- | --- | --- | --- | --- | --- | --- | --- |
| PU weight                      | [puWeightProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/puWeightProducer.py) | [puWeightProducer.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/puWeightProducer.py) | H | H | H | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |  |
| Ele SS        | [eleScaleResProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/eleScaleResProducer.py) | [eleScaleRes.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/eleScaleRes.py) | ✔️ | ✔️ |  ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |  |
| Mu SS (Run2)     | [muonScaleResProducer_Rochester.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer_Rochester.py) | - | H | H | H | - | - | - | - | - | (1) |
| Mu SS (Run3)     | [muonScaleResProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer.py) | [muonScaleRes.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/muonScaleRes.py) | - | - | - | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |  |
| Ele SFs (v12) | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | - | - | - | H | H | - | - | - | (2) |
| Ele SFs (v15) | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | (❌) | (❌) | H | ❌ | ❌ | (2,3) |
| Mu SF (std) | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | H | H | H | H | ❌ |  |
| Mu SF (MVA)       | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | ❌ | ❌ | ❌ | H | H | H  | H | ❌ |  |
| Jet ID           | [jetIdProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetIdProducer.py) | [jetId.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetId.py) | H | H | H | H | H | ✔️ | ✔️ | ✔️ | (4) |
| Jet veto maps    | [jetVMAP.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetVMAP.py) | [jetVetoMap.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetVetoMap.py) | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| Jet JERC         | [jetJERC.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetJERC.py) | [jetCorr.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetCorr.py) | 🚧 | 🚧 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| b-tagging        | [jetBtagProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetBtagProducer.py) | [jetBtag.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetBtag.py) |  |  |  | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |  |
| b-tag eff        | as above | as above |  |  |  | ✔️ | ✔️ | ✔️ | ❌ | ❌ | (5) |

**Notes:**
1. A single Up/Down variation is implemented (instead of separate variations for scale and smearing)
2. nanoAODv12 samples for Run3 (currently, 2022 and 2023) use the Run2 electron ID training. v15 Run 3 samples (2024 onwards) have the Run3 training. 
3. The v15 SFs for 2022 and 2023 will be necessary only when v15 MC samples will become available for these eras.
4. nanoAODv12 samples for Run3 (currently, 2022 and 2023) require a hardcoded recipe to patch jetId. Correctionlib corrections are already implemented for v15 samples.  
5. btagging efficiencies are analysis-specific; jsons are obtained following official recipe