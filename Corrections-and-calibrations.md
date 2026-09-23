This page list currently implemented corrections in the nanoAOD framework.

Notes:
- Run II (16, 17, 18) refer to the nanoAODv15 samples.
- :heavy_check_mark: that it is based on centrally provided correctionlib files
- "H" means correction is based on hardcoded code or histograms files
- "-" means N/A


| Correction                        | Set up in | correctionlib module | 16   | 17  | 18  | 22  | 23  | 24  | 25  | 26 |   Notes      |
| ---                            | ---       | ---                  | ---  | --- | --- | --- | --- | --- | --- | --- | --- |
| PU weight                      | [puWeightProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/puWeightProducer.py) | [puWeightProducer.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/puWeightProducer.py) | H | H | H | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | ❌ |  |
| Electron SS        | [eleScaleResProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/eleScaleResProducer.py) | [eleScaleRes.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/eleScaleRes.py) | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | ❌ |  |
| Muon SS (Run2)     | [muonScaleResProducer_Rochester.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer_Rochester.py) | - | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | - | - | - | - | - | (1) |
| Muon SS (Run3)     | [muonScaleResProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer.py) | [muonScaleRes.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/muonScaleRes.py) | - | - | - | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | ❌ |  |
| Electron SFs  (v12) | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | - | - | - | H | H | - | - | - | (2) |
| Electron SFs  (v15) | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | (❌) | (❌) | H | ❌ | ❌ | (2,3) |
| Muon SF (cut-based) | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | H | H | H | H | H | H | ❌ | ❌ |  |
| Muon SF (MVA)       | [LeptonSFHelper.cc](https://github.com/CJLST/ZZAnalysis/blob/Run3/AnalysisStep/src/LeptonSFHelper.cc) | - | ❌ | ❌ | ❌ | H | ❌ | H  | ❌ | ❌ |  |
| Jet ID              | [jetIdProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetIdProducer.py) | [jetId.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetId.py) |  |  |  |  |  |  |  |
| Jet veto maps       | [jetVMAP.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetVMAP.py) | [jetVetoMap.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetVetoMap.py) |  |  |  |  |  |  |  |
| Jet JERC            | [jetJERC.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetJERC.py) | [jetCorr.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetCorr.py) |  |  |  |  |  |  |  |
| b-tagging           | [jetBtagProducer.py](https://github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/jetBtagProducer.py) | [jetBtag.py](https://github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/jetBtag.py) |  |  |  |  |  |  |  |

**Notes:**
1. A single Up/Down variation is implemented (instead of separate variations for scale and smearing)
2. nanoAODv12 samples for Run3 (currently, 2022 and 2023) use the Run2 electron ID training. v15 Run 3 samples (2024 onwards) have the Run3 training. 
3. The v15 SFs for 2022 and 2023 will be necessary only when v15 MC samples will become available for these eras.