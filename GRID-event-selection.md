This page describes the cuts applied to the events processed in GRID.

### Filters for analyses with MET

Required (recommended) filters and their usage is discussed on [twiki](https://twiki.cern.ch/twiki/bin/viewauth/CMS/MissingETOptionalFiltersRun2?rev=108#Moriond_2017)
They are applied in file `python/EventFilters_cff.py`. The following filters are available and applied as trigger bits:

* Flag_HBHENoiseFilter - HBHE (HCal) noise filter
* Flag_HBHENoiseIsoFilter - HBHEiso noise filter
* Flag_globalTightHalo2016Filter - beam halo filter
* Flag_EcalDeadCellTriggerPrimitiveFilter - ECAL trigger primitive filter
* Flag_eeBadScFilter - ee bad supercluster filter

Instead of using `Flag_goodVertices` for primary vertex filter, a tighter cut of **first good vertex** is applied in file `python/MiniAOD_cfg.py`. Moreover, `Bad PF Muon Filter` and `Bad Charged Hadron Filter` are applied on-the-fly in `python/EventFilters_cff.py`.

### Muons

Cuts on muons and other candidates are listed in file `python/ObjectDefinitions_cff.py`. Tight muons are only used for event selection, loose muons are stored in the PEC file for further analysis.

**Loose muons** known as `analysisPatMuons` are created from `slimmedMuons` with cuts:
* p_T > 10.0
* |eta| < 2.5

**Tight muons** known as `patMuonsForEventSelection` created from `analysisPatMuons` with cuts:
* p_T > 20.0
* |eta| < 2.5

### Electrons
Tight and loose electrons are created and used in same manner as the muons.

**Loose electrons** known as `analysisPatElectrons` are created from `slimmedElectrons` with cuts:
* p_T > 20.0
* |eta| < 2.5 **OR** |SC eta| < 2.5

**Tight electrons** known as `patElectronsForEventSelection` created from `analysisPatElectrons` with cuts:
* p_T > 23.0
* |eta| < 2.5 **OR** |SC eta| < 2.5