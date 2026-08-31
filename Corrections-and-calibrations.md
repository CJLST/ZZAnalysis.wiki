This page list currently implemented corrections in the nanoAOD frameworl

Notes:
- Run II (16, 17, 18) refer to the nanoAODv15 samples.
- :heavy_check_mark: that it is based on centrally provided correctionlib files
- "H" means correction is based on hardcoded code or histograms files

| Correction                        | Set up in | correctionlib module | 16   | 17  | 18  | 22  | 23  | 24  | 25  | Notes      |
| ---                            | ---       | ---                  | ---  | --- | --- | --- | --- | --- | --- | ---        |
| PU weight                      | [puWeightProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/puWeightProducer.py) | [puWeightProducer.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/puWeightProducer.py) | H | H | H | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  | 
| Electron SS        | [eleScaleResProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/eleScaleResProducer.py) | [eleScaleRes.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/eleScaleRes.py) |  |  |  |  |  |  
| Muon SS (Run2)     | [muonScaleResProducer_Rochester.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer_Rochester.py) | - |  |  |  | - | - | - | - | Single syst for scale/smear |
| Muon SS (Run3)     | [muonScaleResProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer.py) | [muonScaleRes.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/muonScaleRes.py) | - | - | - |  |  |  |
| Electron SFs        | [LeptonSFHelper.cc](github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | H | H | H | ❌ |  |  
| Muon SF (cut-based) | [LeptonSFHelper.cc](github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | H | H | H | ❌ |  |
| Muon SF (MVA)       | [LeptonSFHelper.cc](github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | ❌ | ❌ | ❌ | H | ❌ | H  | ❌ |  |
| Jet ID              | [jetIdProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetIdProducer.py) | [jetId.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetId.py) |  |  |  |  |  |  |
| Jet veto maps       | [jetVMAP.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetVMAP.py) | [jetVetoMap.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetVetoMap.py) |  |  |  |  |  |  |
| Jet JERC            | [jetJERC.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetJERC.py) | [jetCorr.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetCorr.py) |  |  |  |  |  |  |
| b-tagging           | [jetBtagProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetBtagProducer.py) | [jetBtag.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetBtag.py) |  |  |  |  |  |  |



 