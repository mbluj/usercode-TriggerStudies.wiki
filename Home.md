### Welcome to the usercode-TriggerStudies wiki!

**usercode-TriggerStudies** is a set of light tools to measure efficiency of tau triggers with [MiniAOD](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookMiniAOD) samples. More details on strategy of the measurement can be found in these slides: [Tag-and-probe trigger validation: methods and tools](https://indico.cern.ch/event/396223/contribution/6/material/slides/0.pdf)

### Table of content
1. [Installation recipe](https://github.com/mbluj/usercode-TriggerStudies/wiki#installation-recipe)
1. [Usage](https://github.com/mbluj/usercode-TriggerStudies/wiki#usage)
  2. [Production of trigger trees](https://github.com/mbluj/usercode-TriggerStudies/wiki#production-of-trigger-trees)
  2. [Production of trigger trees with Crab](https://github.com/mbluj/usercode-TriggerStudies/wiki#crab-tools)
  2. [Trigger efficiency from trigger trees](https://github.com/mbluj/usercode-TriggerStudies/wiki#trigger-efficiency-from-trigger-trees)

### Installation recipe
An up-to-date installation recipe should always present in **README.md** file. It should look more or less like this  
 1. Installation of CMSSW release  
> cmsrel CMSSW_7_3_6_patch1;  
cd CMSSW_7_3_6_patch1/src;  
cmsenv;  

 1. Actual installation of usercode-TriggerStudies tools  
> git clone https://github.com/mbluj/usercode-TriggerStudies.git TriggerStudies/Tau;  
(cd TriggerStudies/Tau; git checkout 7_3_X)  

 1. Installation of additional CMSSW packages if needed (empty for now)  

 1. Compilation  
> scram b  

### Usage
#### Production of trigger trees  
Four types of trigger trees are supported  
 1. For a hadronic tau leg  
   2. Produced by `MiniAODMuTauTriggerAnalyzer` module with Z(/H)->tau,tau->mu+tau_h events tagged by a muon at both online and offline.    
An example configuration (for three types of hadronic tau leg) is present in `test/miniAODMuTauTriggerAnalyzer_cfg.py` file.  
Description of the `MiniAODMuMuTriggerAnalyzer` module:   
`muTauAnaluzer = cms.EDAnalyzer("MiniAODMuTauTriggerAnalyzer",`  
`    bits = cms.InputTag("TriggerResults","","HLT"), # information on trigger bits; use correct process name (typically HLT)`   
`    prescales = cms.InputTag("patTrigger"), # information on trigger prescales`      
`    objects = cms.InputTag("selectedPatTrigger"), # trigger objects`     
`    muons = cms.InputTag("preSelectedMuons"), # offline muon - tags`    
`    taus = cms.InputTag("preSelectedTaus"), # offline taus - probes`    
`    l1CenJets = cms.InputTag("l1extraParticles:Central"), # l1CentralJets to be matched with a probe`    
`    l1TauJets = cms.InputTag("l1extraParticles:Tau"), # l1TauJets to be matched with a probe`    
`    l1IsoTaus = cms.InputTag("l1extraParticles:IsoTau"), # l1IsoTauJets to be matched with a probe`    
`    met = cms.InputTag("slimmedMETs"), # offline MEt`    
`    vertices = cms.InputTag("offlineSlimmedPrimaryVertices"), # offline vertices`    
`    muonTriggers = cms.vstring( # Set of tag triggers; version number is ignored, so can be replaced by wildcard (*) or dropped`    
`        "HLT_IsoMu24_eta2p1_v*", # unp'ed at 1.4e34`    
`        "HLT_IsoMu20_eta2p1_v*", # unp'ed at 7e33`    
`    ),`    
`    muonFilters = cms.vstring( # Set of the last filters of the tag triggers`    
`        "hltL3crIsoL1sMu20Eta2p1L1f0L2f10QL3f24QL3trkIsoFiltered0p09", # HLT_IsoMu24_eta2p1_v1`    
`        "hltL3crIsoL1sMu16Eta2p1L1f0L2f10QL3f20QL3trkIsoFiltered0p09", # HLT_IsoMu20_eta2p1_v1`    
`    ),`    
`    tauFilters = cms.vstring( # set of tau filters to be probed`    
`        #`    
`        "hltOverlapFilterIsoMu17LooseIsoPFTau20", # HLT_IsoMu17_eta2p1_LooseIsoPFTau20_v1`    
`        "hltL1sMu16erTauJet20er", # L1 of HLT_IsoMu17_eta2p1_LooseIsoPFTau20_v1`     
`        #`    
`        "hltOverlapFilterSingleIsoMu17LooseIsoPFTau20", # HLT_IsoMu17_eta2p1_LooseIsoPFTau20_SingleL1_v1`    
`        #`    
`        "hltOverlapFilterIsoMu17MediumIsoPFTau40Reg", # HLT_IsoMu17_eta2p1_MediumIsoPFTau40_Trk1_eta2p1_Reg_v1`    
`        "hltL1sMu16erIsoTau36er", # L1 of HLT_IsoMu17_eta2p1_MediumIsoPFTau40_Trk1_eta2p1_Reg_v1`    
`        "hltL2Tau35eta2p2", # L2 of HLT_IsoMu17_eta2p1_MediumIsoPFTau40_Trk1_eta2p1_Reg_v1`    
`        "hltL2IsoTau35eta2p2", # L2.5 of HLT_IsoMu17_eta2p1_MediumIsoPFTau40_Trk1_eta2p1_Reg_v1`    
`        "hltOverlapFilterIsoMu17L2IsoTau35", # L2.5 of HLT_IsoMu17_eta2p1_MediumIsoPFTau40_Trk1_eta2p1_Reg_v1`    
`        #`    
`        "hltOverlapFilterIsoMu24LooseIsoPFTau20", # HLT_IsoMu24_eta2p1_LooseIsoPFTau20_v1`    
`        ## common loosePFTau20 filters (w/o checking overlap wrt lepton)`    
`        "hltPFTau20Track",`    
`        "hltPFTau20TrackLooseIso",`    
`        "hltPFTau20TrackLooseIsoAgainstMuon",`    
`        ## common mediumPFTau40 filters (w/o checking overlap wrt lepton)`    
`        "hltPFTau40TrackPt1Reg",`    
`        "hltPFTau40TrackPt1MediumIsolationReg",`    
`        "hltPFTau40TrackPt1MediumIsolationL1HLTMatchedReg",`    
`    ),`    
`    # Selection of tag muon`    
`    minPtMu = cms.double(21.),`    
`    maxEtaMu = cms.double(2.1),`   
`    isoMu = cms.double(0.15),`    
`    muTightId = cms.bool(False),`    
`    # Selection of probe tau`    
`    minPtTau = cms.double(18.),`    
`    maxEtaTau = cms.double(2.3),`    
`    tauIds = cms.vstring(`    
`        "decayModeFinding",`     
`        `#`"byLooseCombinedIsolationDeltaBetaCorr3Hits",`   
`        "againstMuonTight3",`     
`    ),`    
`    checkMCMatch = cms.bool(True) # Flag to check matching to gen-truth`    
`)`    
In an output tree the following information is stored:    
       3. Event id: run, lumi section, event numbers,    
       3. Basic kinematics of tag and probe: Pt/Eta/Phi/Mass and their charge
       3. Basic kinematics of the event: mass(tag,probe), MET(Et,Phi), Mt, etc.
       3. Information on tag triggers: hltTriggerName = 0/1 for failed/passed,
       3. Information on tag and probe filters: hltFilterName = 0/Pt for unmatched/matched tag or probe,
       3. Information on l1objects: L1ObjectType = 0/Pt for unmatched/matched probe.

   2. Produced by `MiniAODETauTriggerAnalyzer` module with Z(/H)->tau,tau->e+tau_h events tagged by an electron at both online and offline. It is expected to be a cross-check for purer measurement with the mu+tau_h final state.  
An example configuration is present in `test/miniAODETauTriggerAnalyzer_cfg.py` file. 
Both description of the module and content of trigger tree is analogous to the one for mu+tau.  

 1. For an electron leg, produced with `MiniAODEETriggerAnalyzer` module with Z->ee events tagged by an electron at both online and offline.  
An example configuration is present in `test/miniAODEETriggerAnalyzer_cfg.py` file.  
Both description of the module and content of trigger tree is analogous to the one for mu+tau.  

 1. For a muon leg, produced with `MiniAODMuMuTriggerAnalyzer`  module with Z->mumu events tagged by a muon at both online and offline.
An example configuration is present in `test/miniAODMuMuTriggerAnalyzer_cfg.py` file.  
Both description of the module and content of trigger tree is analogous to the one for mu+tau.  

#### Crab tools
An example configuration to produce trigger trees at Grid with Crab2 present in `test/prod` directory.   

#### Trigger efficiency from trigger trees   
Efficiency is computed using a macro reading information from trigger trees in following steps:   
  1. Requirements of a good tag-and-probe event are checked   
    * Tag trigger(s) are fired, i.e. `hltTagTriggerName>0 && hltLastTagTriggerFilter>0`    
    * Tag and probe pass selections    
  1. Denominator is defined, i.e. number of probes (as a function of Pt or eta or phi in several bins of eta)
  1. Nominator is defined, i.e. denominator && set of probed trigger filters: `hltProbTriggerFilter1>X && ltProbTriggerFilter2>X`, etc. where X is required Pt threshold (`X=0` corresponds with nominal threshold of a given filter, but it can be tighten)   
    2. **Note:** Additional requirement for matching L1extra object can be added by `l1Object>X`, where X is required Pt threshold  (there is not nominal value of `X` here). This requirement is needed for efficiency of electron leg as used L1seed in monitoring trigger is looser than seed in an actual e+tau trigger.   
  1. `Efficiency = Nominator/Denominator` is plotted and fitted.  
  
An example of simplistic plotting macro for a tau leg with the mu+tau pairs is `test/effTau.C`. This macro is compiled by `scam b` and can be executed by `$CMSSW_BASE/test/effTau`.   
**TODO:** This part of the package still requires development: macros for other tag-probe pairs, better fit functions (CB error function), unbinned fitting.   

