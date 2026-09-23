This page list currently implemented corrections in the nanoAOD framework.

Notes:
- Run II (16, 17, 18) refer to the nanoAODv15 samples.
- :heavy_check_mark: that it is based on centrally provided correctionlib files
- "H" means correction is based on hardcoded code or histograms files

| Correction                        | Set up in | correctionlib module | 16   | 17  | 18  | 22  | 23  | 24  | 25  | Notes      |
| ---                            | ---       | ---                  | ---  | --- | --- | --- | --- | --- | --- | ---        |
| PU weight                      | [puWeightProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/puWeightProducer.py) | [puWeightProducer.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/puWeightProducer.py) | H | H | H | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  | 
| Electron SS        | [eleScaleResProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/eleScaleResProducer.py) | [eleScaleRes.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/eleScaleRes.py) |  |  |  |  |  |  
| Muon SS (Run2)     | [muonScaleResProducer_Rochester.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer_Rochester.py) | - |  |  |  | - | - | - | - | Single syst for scale/smear |
| Muon SS (Run3)     | [muonScaleResProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer.py) | [muonScaleRes.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/muonScaleRes.py) | - | - | - |  |  |  |
| Electron SFs        | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | H | H | H | ❌ |  |  
| Muon SF (cut-based) | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | H | H | H | ❌ |  |
| Muon SF (MVA)       | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | ❌ | ❌ | ❌ | H | ❌ | H  | ❌ |  |
| Jet ID              | [jetIdProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetIdProducer.py) | [jetId.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetId.py) |  |  |  |  |  |  |
| Jet veto maps       | [jetVMAP.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetVMAP.py) | [jetVetoMap.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetVetoMap.py) |  |  |  |  |  |  |
| Jet JERC            | [jetJERC.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetJERC.py) | [jetCorr.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetCorr.py) |  |  |  |  |  |  |
| b-tagging           | [jetBtagProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetBtagProducer.py) | [jetBtag.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetBtag.py) |  |  |  |  |  |  |



 