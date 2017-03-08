This page will cover the final step of the GRID Campaign - collecting, merging and storing output files.
Read [previous chapter](https://github.com/mjagkow/PEC-tuples/wiki/GRID-Campaign) to know how to produce these files.

**Attention:** some tasks will produce lots of output data, e.g. tens of GB. Please ensure you have enough disk quota (especialy when working on CERN AFS) before performing the next step.

### Collect

**Note:** a more convinient way to run all commands at once is presented in the end of this paragraph.

When the task has successfully executed (or you don't want to wait for the rest <5%) you need to download the output ntuples and log files:

    # Put your task name here
    crab out -d crab_SingleMuB
    crab log -d crab_SingleMuB

Now you should have bunch of root files in `crab_SingleMuB/results/`:

    $ ls -1 crab_SingleMuB/results/
    
    sample_IdH_1.root
    sample_IdH_10.root
    sample_IdH_11.root
    sample_IdH_2.root
    sample_IdH_3.root
    sample_IdH_4.root
    sample_IdH_5.root
    sample_IdH_6.root
    sample_IdH_7.root
    sample_IdH_8.root
    sample_IdH_9.root

Save a report for this task:

    crab rep -d crab_SingleMuB | tee crab_SingleMuB/report.txt

This will also produce few JSON files:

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

**Quick way:** assuming you have multiple CRAB task directories all aforementioned commands can be executed in one line for all tasks.

**Warning:** with this approach you will likey run out of your AFS quota if executed in CERN AFS workspace. 

    for d in `find ./ -maxdepth 1 -name "crab_*"`; do crab out -d $d; crab log -d $d; crab report -d $d | tee $d/report.txt; done

This will loop through CRAB directories in current location, retrieve the results and logs and write the report. Check if all files have been retrieved successfully, run `crab out` or `crab log` manually if necessary. Common issue is checksum mismatch:

    Warning: Failed retrieving sample_Dxr_148.root
          22 (invalid argument) - transfer checksum mismatch source and destination checksums do not match a34b2399 != f9c4fbaa
    Warning: as of 3.3.1510 CRAB3 is using an option to validate the checksum with lcg-cp/gfal-cp commands. You might get false positives since for some site this is not working. In that case please use the option --checksum=no

Repeating the retrieval usualy solves this problem. Other less common issue is missing files:

    Warning: Failed retrieving cmsRun_121.log.tar.gz
          2 [se][ls][srm_invalid_path] no such file or directory

In this case the files seem to be missing on Tier-2 for reasons unknown. If it concerns log files this might be none of a problem. If you miss `.root` files you may need to `crab --force resubmit --jobids=...` the corresponding jobs.

### Merge

**Note:** script in the end of this section lets you to execute all below commands at once.

**Attention:** the following step will produce virtually twice as much data on your disk. Ensure you have enough disk quota. Moving the entire CRAB task directory to a local storage before the following actions may be a good idea (see **Store** step for preferred destination).

Hundreds of result files can be merged into few larger ones using script [mergeCrabRes.py](https://github.com/mjagkow/PEC-tuples/blob/master/scripts/mergeCrabRes.py):

    cd crab_SingleMuB/results/
    mergeCrabRes.py

This will take time. Quite a lot, depending on disk load. Go get yourself a cup of tea.

Here is how the output should look like:

    Results of 11 jobs have been merged into the following files:
     ./sample_IdH.part1.root
     ./sample_IdH.part2.root
    Total number of events in these files: 4690770

If `mergeCrabRes.py` has run smoothly you can delete original output files:

    # Note three random characters; these are task-specific
    rm sample_IdH_*.root

If you have accidently deleted/corrupted small output files or want to restore them for any other reason, go back to step **Collect** and you will be able to download them again from Tier-2 storage. You will need a proxy created using your GRID certificate.

**Quick way:** `mergeCrabRes.py` can be executed along with repacking the logs in one turn using the following script:

    #!/bin/bash
    set -e

    for taskName in `find ./ -maxdepth 1 -name "crab_*"`
    do
        cd ${taskName}/results/
        mergeCrabRes.py -o merged/
        mv -i merged/*.root ../
        for logFile in `find ./ -maxdepth 1 -name "*.log.tar.gz"`
        do
            tar -xzf $logFile
        done
        tar -czf ../logs.tar.gz *.log *.xml
        mv -i *.json ../
        cd ../..
    done

Merged ntuples, repacked logs and JSON files will be moved from `results` subdirectory into CRAB task directory itself. If you haven't encountered any error or warning during execution then you can safely delete `results` directory:

    rm -r crab_SinleMuB/results

    # or in loop

    for taskName in `find ./ -maxdepth 1 -name "crab_*"`
    do
        rm -r $taskName/results
    done

### Store

Processed and merged PEC-tuples are stored on scratch drive on pccms168:

    ssh pccms168
    cd /scratch/common/grid/13TeV/

    # Current iteration is 2016Charlie
    # ("Who are you people?" - https://en.wikipedia.org/wiki/NATO_phonetic_alphabet)
    cd 2016Charlie

Bare CRAB task folder with logs, JSONs and reports should be stored in `crab_logs` directory, while all PEC ntuples should be moved to iteration root (i.e. `2016Charlie/`). Don't forget to rename the ntuples before you move them to a common storage. See the example:

    $ ls -1 2016Charlie

    crab_logs/
    TTbar_sIW.part1.root
    TTbar_sIW.part2.root
    TTbar_sIW.part3.root
    W2Jets1_kwn.part1.root
    W2Jets1_kwn.part2.root
    W2Jets2_kwn.part1.root
    ...

    $ ls -1 2016Charlie/crab_logs
    
    crab_TTbar/
    crab_W2Jets1/
    crab_W2Jets2/
    crab_W3Jets1/
    crab_W3Jets2/
    ...

    $ ls -1 2016Charlie/crab_logs/crab_TTbar

    inputs/
    logs.tar.gz
    inputDatasetLumis.json
    lumisToProcess.json
    processedLumis.json
    crab.log
    report.txt

***

Now the data is ready to use. Consider [Mensura](https://github.com/andrey-popov/mensura) by [Andrey Popov](https://github.com/andrey-popov) for further high-level analysis. 

The final notes about the GRID Campaign are presented on the last page of this wiki.