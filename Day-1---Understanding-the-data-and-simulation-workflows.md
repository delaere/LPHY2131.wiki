# Looking at the 2010 CMS data
Data comes in different formats, from bulky raw data to compact processed and skimmed data. 
In CMS, it goes like this (for that period):

    RAW -> RECO -> AOD -> PAT -> Ntuples

* RAW data is a binary format. It is compact but proprietary and requires a lot of knowledge about the detector electronics to be decoded.
* RECO data contains higher level objects (tracks, calorimeter clusters, electrons, ...). It typically takes a lot of disk space (because low-level data is kept) but can be the starting point of data reprocessing.
* AOD (for Analysis Object Data) is a thinner data format where only the high-level calibrated objects are retained. It is centrally produced. These are the AOD files that CMS made public.
* PAT (for Physics Analysis Toolkit) is an even more simplified dataformat, typically produced by each analysis team. They typically contain only the subset of objects needed for a given study.
* Ntuples are simple data tables generally containing simple float quantities. Very compact, these are the files that we usually use in the interactive analysis.

In this lab, we will inspect AOD files with the event display tool of CMS, then produce a small ntuple. In the second lab, we will analyze larger ntuples produced by our IT team in advance of the lab.

## Event vizualization

In a fresh terminal, run the following:

    cd  CMSSW_4_2_8/src/
    cmsenv
    cmsShow root://eospublic.cern.ch//eos/opendata/cms/Run2010B/Electron/AOD/Apr21ReReco-v1/0000/000E4FCB-596E-E011-A0BB-00304867BF18.root

1. What kind of events do you see?
2. Do you see electrons or muons?
3. Try to filter the events. You can for example enforce the muon trigger (HLT_Mu9). Wait about 5 minutes for the filtering to take place, then close the popup. You should get 38 events selected out of 9910.

## Processing data to create a ntuple

The data directory contains a sample of type "PAT". It contains some
preprocessed events, similar to the AOD just visualized, but filtered and slimmed down (only the high-level info). We will process it and create a ntuple with the information relevant for this lab.

  cd LPHY2131/WeakBosonsAnalyzer

Take some time to look at the code in src/WeakBosonsAnalyzer.cc
This analysis code accesses the information in the PAT (using the CMS library) and create a simple file that can be read by the ROOT standalone software.

To run the code on few events:

    cd test
    vi weakBosonsAnalyzer_cfg.py

Change the input to point to the file you want to read. The files in data contain 10k events each. You can run on the whole file by setting the number of events to "-1". Then run the code:

    cmsRun weakBosonsAnalyzer_cfg.py

When this is done, you can run ROOT to look at the result:

    root -l LPHY2131tree.root
    root [0] new TBrowser


