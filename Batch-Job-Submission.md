CyMiniAna supports batch job submission through a collection of python scripts/classes and text files.  
Specifically, the framework is tailored towards batch jobs submitted at the LPC.

Per [this](https://uscms.org/uscms_at_work/computing/setup/batch_systems.shtml#condor_good_ex2) recommendation, 
the CMSSW repository is uploaded to EOS as a tarball.  
Then, the batch job retrieves the tarball, unpacks it, and runs the framework.

## Scripts

File | About
---- | -----
`python/submitBatchJobs.py`       | Steering script for submitting batch jobs
`python/batch/batchSubmission.py` | Class that contains information for generating condor & shell scripts, submitting batch jobs
`python/batch/batchScripts.py`    | Templates for condor and shell scripts
`config/batchConfig.txt`          | Config file for batch jobs (this is just an example, user can write their own)
`config/tarCMSSW.sh`              | Script used to tar the CMSSW directory for submitting batch jobs

## Procedure

1. commit all code & push any necessary changes
2. copy tar script (`config/tarCMSSW.sh`) to `$CMSSW_BASE/..` (one directory above the CMSSW release)
3. move to `$CMSSW_BASE/..` and open the shell script and modify the `eos_path` parameter to list the EOS path where you will store the tarball
4. execute `source tarCMSSW.sh` to tar the CMSSW directory & upload it to EOS
5. return to the CyMiniAna directory (`$CMSSW_BASE/src/Analysis/CyMiniAna`) and submit batch jobs via `python python/submitBatchJobs.py config/batchConfig.txt`


