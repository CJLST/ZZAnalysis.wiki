This page list currently implemented corrections in the nanoAOD frameworl

Notes:
- Run II (16, 17, 18) refer to the nanoAODv15 samples.
- :heavy_check_mark: that it is based on centrally provided correctionlib files
- "H" means correction is based on hardcoded code or histograms files

| Correction                        | Set up in | correctionlib module | 16   | 17  | 18  | 22  | 23  | 24  | 25  | Notes      |
| ---                            | ---       | ---                  | ---  | --- | --- | --- | --- | --- | --- | ---        |
| PU weight                      | [puWeightProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/puWeightProducer.py) | [puWeightProducer.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/puWeightProducer.py) | H | H | H | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  | 
| Electron scale/smearing        | [eleScaleResProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/eleScaleResProducer.py) | [eleScaleRes.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/eleScaleRes.py) |  |  |  |  |  |  
| Muon scale/smearing (Run2)     | [muonScaleResProducer_Rochester.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer_Rochester.py) | - |  |  |  | - | - | - | - | Single syst for scale/smear |
| Muon scale/smearing (Run3)     | [muonScaleResProducer.py](github.com/CJLST/ZZAnalysis/blob/Run3/NanoAnalysis/python/modules/muonScaleResProducer.py) | [muonScaleRes.py](github.com/cms-cat/nanoAOD-tools-modules/blob/master/python/modules/muonScaleRes.py) | - | - | - |  |  |  |
| Electron efficiency SFs        |  | - |  | H | H | H | H |  |
| Muon efficiency SF (cut-based) |  | - | H |  |  |  |  |  |
| Muon efficiency SF (MVA)       |  | - |  |  |  |  |  |  |
| Jet ID                         |  |  |  |  |  |  |  |  |
| Jet veto maps                  |  |  |  |  |  |  |  |  |
| Jet scale/smearing             |  |  |  |  |  |  |  |  |
| b-tagging                      |  |  |  |  |  |  |  |  |



 