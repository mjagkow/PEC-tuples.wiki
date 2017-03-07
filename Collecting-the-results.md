This page will cover the final step of the GRID Campaign - collecting, merging and storing output files.
Read [previous chapter](https://github.com/mjagkow/PEC-tuples/wiki/GRID-Campaign) to know how to produce these files.

### **Attention**
Some tasks will produce lots of output data, e.g. tens of GB. Please ensure you have enough disk quota (especialy when working on CERN AFS) before next step.

### Collect

When the task has successfully executed (or you don't want to wait for the rest <5%) you need to download the output ntuples and log files:

    # Put your task name here
    crab out -d crab_SingleMuB
    crab log -d crab_SingleMuB

Now you should have bunch of root files in `crab_SingleMuB/results/`. Save a report for this task:

    crab rep -d crab_SingleMuB | tee crab_SingleMuB/report.txt

This will produce few JSON files:

    # Brief information about the task's state
    crab_SingleMuB/report.txt

    # Lumi JSON with all runs available in the dataset
    crab_SingleMuB/results/inputDatasetLumis.json

    # Lumi JSON with all lumis set to be processed; 
    # Differs from inputDatasetLumis only if lumi mask had been provided during the submission
    crab_SingleMuB/results/lumisToProcess.json

    # Lumi JSON with the runs which had been processed at the moment
    # Should be the same as lumisToProcess in case if all jobs had executed successfully
    crab_SingleMuB/results/processedLumis.json

    # Optional
    # Lumi JSON with the runs which had not yet been processed
    # Will not be created if all jobs had executed successfully
    # NB. This file will not be deleted if it was created previously
    #     You may want to delete it manualy after your last job had successfully executed
    crab_SingleMuB/results/processedLumis.json

