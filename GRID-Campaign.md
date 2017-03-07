This page will cover further steps in order to run PECTuples in GRID and produce samples in PEC format.
To proceed you first need to perform all [prerequisites](https://github.com/mjagkow/PEC-tuples/wiki/Prerequisites).
Ensure you have set up CMSSW environment properly:

    cd CMSSW_8_0_26_patch1/src
    eval `scramv1 runtime -sh` # expanded version of cmsenv

Every time you log into the host machine, you have to create a proxy using your GRID certificate:

    voms-proxy-init -voms cms -rfc

You normally sould be asked for a password to your certificate and in case of successfull creation the output should look like

    Enter GRID pass phrase for this identity:
    Contacting lcg-voms2.cern.ch:15002 [/DC=ch/DC=cern/OU=computers/CN=lcg-voms2.cern.ch] "cms"...
    Remote VOMS server contacted succesfully.


    Created proxy in /tmp/x509up_u35693.

    Your proxy is valid until Tue Mar 07 04:56:20 CET 2017

The CRAB environment is set up with the command:

    source /cvmfs/cms.cern.ch/crab3/crab.sh

CRAB configuration and other auxiliary files are already stored in `Analysis/PECTuples/grid`. You may choose a different place and copy/create your own CRAB configuration file; in this case you may need to change the path to the CMSSW configuration file which is stored in field `config.JobType.psetName` of `crabConfig.py`.

The tasks have already been divided into several parts, which are described in `.json` files. You can also redistribute the tasks as you wish creating a new set of `samples_*.json` or even a single file for all datasets at once.

You may also consider changing the number of events per one CRAB job, which is stored under `Data.unitsPerJob` in the JSON files. The official recomendation is to run each CRAB task in `dryrun` to figure out the optimal number of units so the task runs roughly 8 hours. Sometimes the `dryrun` may be very time-consuming, so you may want to omit this step and leave the number at its default value, which is quite small, hence you will have more CRAB jobs and each job will be quite short (e.g. hours or less). This does not mean that the entire task will perform quickly; instead you will quickly exceed the job qouta and new jobs will start as soon as the former ones end, though the process will be quite smooth.

In order to run the tasks:

    # Use the JSON file corresponding to your part of the GRID campaign
    crabSubmit.py -t crabConfig.py samples.json

This will create multiple directories starting with `crab_`, which correspond to their CRAB tasks. You can monitor the tasks using [web-dashboard](http://dashb-cms-job.cern.ch/dashboard/templates/task-analysis), or executing

    # Put your task name here
    crab status -d crab_SingleMuB

Some of your jobs may and likely will fail for various reasons not related to the code of the package. In this case remote GRID scheduler should resubmit these tasks automatically. If this is not happening and you don't have (or there are few) other active jobs, you may resubmit them manualy:

    # Your task name here
    crab resubmit -d crab_SingleMuB

This command will resubmit **only** jobs with `Failed` status, other jobs and their results will stay untouched unless you `crab --force resubmit` them. In this case you're required to provided a list of job ids for resubmition i.e.:

    crab --force resubmit -d crab_SingleMuB --jobids=1,23,44,82

In the end you should have multiples CRAB tasks with mostly all jobs successfully executed. Some jobs may still be running and some may fail. You may find some jobs stuck for a long time. But if >95% of jobs had run successfully it's not a big deal. If you don't want to wait forever you may proceed to next step - [collecting, merging and storing](https://github.com/mjagkow/PEC-tuples/wiki/Collecting-the-results) the results; you can always come back to those jobs later, the process is described in the [last chapter](https://github.com/mjagkow/PEC-tuples/wiki/Final-notes) of this wiki.