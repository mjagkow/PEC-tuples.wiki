Grid campaign instructions

Install the framework into a separate directory and set the environment with a [script](https://github.com/mjagkow/PEC-tuples/blob/master/cmssw.sh) provided in the package:

    # Whatever path you choose, no need to use this particular one
    # CMSSW will be installed here
    cd analysis-root-dir
                         
    wget https://raw.githubusercontent.com/mjagkow/PEC-tuples/master/cmssw.sh
    chmod +x cmssw.sh
    ./cmssw.sh

This will install the framework. Now you need to install the package itself:

    cd CMSSW_8_0_26_patch1/src
    eval `scramv1 runtime -sh` # expanded version of cmsenv
    mkdir Analysis
    cd Analysis

    git clone https://github.com/mjagkow/PEC-tuples.git PECTuples
    # If you are a developer and want to commit to the repository in future
    # consider using SSH link instead
    # git clone git@github.com:mjagkow/PEC-tuples.git PECTuples

    # Don't forget to download JER payload from external source
    cd PECTuples/data
    ./download.sh

    # Now you are ready to build
    cd $CMSSW_BASE/src
    scram b -j10

    # This will normally take 15-30 minutes depending on current CPU and HDD load
    # To speed up, consider using a dedicated machine at CERN instead of lxplus
    # For example 
    # ssh pccms168
    # cd analysis-root-path/CMSSW_8_0_26_patch1/src
    # eval `scramv1 runtime -sh`
    # scram b -j10

Now as you're locked and loaded you can proceed to the active phase of [GRID Campaign](https://github.com/mjagkow/PEC-tuples/wiki/GRID-Campaign).