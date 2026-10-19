This page lists "official" CJLST tree sets for different results and the corresponding settings.

**Tree paths** are relative to the CJLST EOS area `/eos/cms/store/group/phys_higgs/cmshzz4l/cjlst/`

## MiniAOD tree sets
| CADI line(s) | tree path | Branch| ZZAnalysis tag or commit ID | custom settings| notes |
| - | - | - | - | - | - |
| [HIG-19-001](https://cms.cern.ch/iCMS/analysisadmin/cadilines?line=HIG-19-001) | MC: `RunIILegacy/200205_CutBased/`<br/> Data: `RunIILegacy/200430_LegacyRun2/` | [Run2_CutBased_BTag16](https://github.com/CJLST/ZZAnalysis/tree/Run2_CutBased_BTag16/) | [HIG-19-001](https://github.com/CJLST/ZZAnalysis/releases/tag/HIG-19-001) | - | Final  |
| [HIG-21-009](https://cms.cern.ch/iCMS/analysisadmin/cadilines?line=HIG-21-009) | `RunIIUL/` | [Run2_CutBased_UL](https://github.com/CJLST/ZZAnalysis/tree/Run2_CutBased_UL/) |  [UL-DifferentialProd](https://github.com/CJLST/ZZAnalysis/tree/UL-DifferentialProd) | Best cand by Z1/Z2 | Final |
| [HIG-24-002](https://cms.cern.ch/iCMS/analysisadmin/cadilines?line=HIG-24-002) | `Run2UL_22_apr23/` | [Run2UL_22](https://github.com/CJLST/ZZAnalysis/tree/Run2UL_22/) | MC and 2016-2017 data: [ab6f5ba3](https://github.com/CJLST/ZZAnalysis/commit/ab6f5ba3)<br/>2018 data: [15d969ea](https://github.com/CJLST/ZZAnalysis/commit/15d969ea) | Without muon ghost cleaning. Best cand by KD | Final version. Note: 2018 data were reprocessing with updated GT, the corresponding folder now has a softlink to the reprocessed version. |
| [HIG-23-011](https://cms.cern.ch/iCMS/analysisadmin/cadilines?line=HIG-23-011) | Same as HIG-24-002 | 


## NanoAOD tree sets
| CADI line(s) | tree path | Branch| ZZAnalysis tag or commit ID | Custom settings| notes |
| - | - | - | - | - | - |
| [HIG-24-013](https://cms.cern.ch/iCMS/analysisadmin/cadilines?line=HIG-24-013) | `RunIII_byZ1Z2/240820`| [Run3](https://github.com/CJLST/ZZAnalysis/tree/Run3/) | [HIG-24-013](https://github.com/CJLST/ZZAnalysis/tree/HIG-24-013) (id: 1d3c7b6) | Best cand by Z1/Z2 | Final |
| [HIG-25-015](https://cms.cern.ch/iCMS/analysisadmin/cadilines?id=3064&ancode=HIG-25-015&tp=an&line=HIG-25-015) | `RunIII_byZ1Z2/031125`| [Run3](https://github.com/CJLST/ZZAnalysis/tree/Run3/) | [HIG-25-015](https://github.com/CJLST/ZZAnalysis/tree/Run3) (id: a3d06bb) | Best cand by Z1/Z2 | 2022 + 2023 - Not final |
| STXS@Run3 | `HIG-26-STXS`| [Run3](https://github.com/CJLST/ZZAnalysis/tree/Run3/) | [HIG-25-015](https://github.com/CJLST/ZZAnalysis/tree/Run3) | Best cand by KD | In progress. See the README in the differeent sets for details |
