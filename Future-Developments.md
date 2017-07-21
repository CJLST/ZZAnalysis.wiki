# For 2017 data taking (under development)
Use CMSSW_9_2_3_patch2

## Code updates
Removed from checkout_9X.csh :
* electron scale and smearing corrections
* MET recipe
To be updated:
* KaMuKa
* PU reweighting, to be added for 2017 in https://github.com/CJLST/ZZAnalysis/blob/miniAOD_80X/AnalysisStep/src/PileUpWeight.cc#L19

## Processing
* Skipping corrections from processing: muon corrections, electron corrections, JEC, JER, MET corrections. This is set by these variables in the csv file:<br>
  `ADDLOOSEELE=False;LEPTON_SETUP=2017;ELECORRTYPE=None;ELEREGRESSION=None;APPLYMUCORR=False;APPLYJER=False;APPLYJEC=False;RECORRECTMET=False;APPLYTRIG=False`<br>
  (before activating any of those, the corresponding configuration for LEPTON_SETUP=2017 must be added to ZZ4lAnalysis.py

* Triggers: at the moment the triggers are not used to filter events (variable APPLYTRIG=False). The result of the trigger conditions is anyhow saved in the trees. Note that in this way, events will be duplicated in different PDs since we rely on mutually exclusive trigger requirements to avoid duplications.<br>
  New triggers added to:
  https://github.com/CJLST/ZZAnalysis/blob/miniAOD_80X/AnalysisStep/test/MasterPy/ZZ4lAnalysis.py#L288

  * HLT_Ele35_WPTight_Gsf
  * HLT_Ele38_WPTight_Gsf
  * HLT_Ele40_WPTight_Gsf
  * HLT_Ele23_Ele12_CaloIdL_TrackIdL_IsoVL

  Note: currently, there is an error for HLTHighLevel:hltFilterTriMu and HLTHighLevel:hltFilterTriEle:
  "none of the requested paths and pattern match any HLT path - no events will be selected". They are set as:
  cms.vstring('HLT_TripleMu_12_10_5_v*')
  cms.vstring('HLT_Ele16_Ele12_Ele8_CaloIdL_TrackIdL_v*')

* JSON:<br>
cf https://hypernews.cern.ch/HyperNews/CMS/get/commissioning.html for news on JSON files. 

  * Initially: take the DCS-only JSON from /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions17/13TeV/DCSOnly/json_DCSONLY.txt  and select the "good physics" runs listed in:
  https://indico.cern.ch/event/651440/contributions/2651026/attachments/1489063/2313823/17-07-06_PPD_News.pdf <br>
  This is done at:<br>
  https://github.com/CJLST/ZZAnalysis/blob/miniAOD_80X/AnalysisStep/test/prod/convertJSON.py#L20

  * Currently: take second Golden JSON from /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions17/13TeV/PromptReco/Cert_294927-299042_13TeV_PromptReco_Collisions17_JSON.txt  <br>
   This is done at: <br>
   https://github.com/CJLST/ZZAnalysis/blob/miniAOD_80X/AnalysisStep/test/prod/convertJSON.py#L17

* Interactive tests: run <br>
  `cmsRun analyzer_Sync90X.py`








