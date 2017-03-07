### Updating the files

The analysis can be carried even if not all the data had been processed in GRID. Thus it is not necessary to wait until all jobs successfully end; some of them may be resubmitted multiple times before they actually run to an end. If you have already [collected, merged and stored](https://github.com/mjagkow/PEC-tuples/wiki/Collecting-the-results) partial results you may need to update them after all jobs had successfully ended. To do so you will need to obtain the missing output ntuples:

    # Set the IDs of the missing jobs
    crab out -d crab_SingleMuB --jobids=5,12,58
    crab log -d crab_SingleMuB

If these were the last jobs, then `notFinishedLumis.json` file is obsolete, delete it:

    rm crab_SingleMuB/results/notFinishedLumis.json

Update the report:

    crab rep -d crab_SingleMuB | tee crab_SingleMuB/report.txt

Merge the files into a bigger one:

    # Small files are sample_IdH_5.root, sample_IdH_12.root and sample_IdH_58.root in this case
    # These should normally be the only root files in the directory
    # All other files should be already merged and moved to a local storage
    # as was described in previous page

    cd crab_SingleMuB/results/
    mergeCrabRes.py

This will produce file `sample_IdH.root` or `sample_IdH.partX.root` in case of multiple files. Rename these files before or while moving them to a local storage:

    # If the last part in the storage was SingleMuB.part5.root
    mv sample_IdH.root /scratch/common/grid/13TeV/2016Charlie/SingleMuB.part6.root

Move CRAB task directory as well:

    # If you are replacing it with the newer one from elsewhere:
    rm -r /scratch/common/grid/13TeV/2016Charlie/crab_logs/crab_SingleMuB
    mv crab_SingleMuB /scratch/common/grid/13TeV/2016Charlie/crab_logs/crab_SingleMuB


### Cleaning the workspace

After all the data had been retrieved and stored, a CRAB stageout space on Tier-2 can be cleaned using `gfal-rm`.
The path should look like:

    srm://cluster.pnpi.nw.ru:8446/srm/managerv2?SFN=/dpm/pnpi.nw.ru/home/cms/store/user/imyagkov/WJetsToLNu_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/crab_WJets1/170225_015903/0000/

It can be found in `crab.log`:

    grep "gfal-copy" crab_SingleMuB/crab.log | less

See `gfal-rm` man pages for its syntax.