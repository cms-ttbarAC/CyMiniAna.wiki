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

## Configuration
The configuration requires a certain set of arguments to be defined to successfully submit batch jobs.

Argument | Description (example)
-------- | -----
date     | The date to be used in the EOS directory for saving the output.  Can be any string, too. (today)
files    | The MiniAOD files to access and process into flat ntuples.  (config/listOfSingleMuonGFiles.txt)
output_dir | Output directory.  Only EOS is supported right now. (eos)
eos_path | Path to store the samples. (/store/user/lpctop/ttbarAC/flatNtuples/CWoLa/SingleMuonG/$TODAY)
subdir   | Sub-directory to place the batch files needed to monitor the jobs, e.g, log, error, out, etc. (SingleMuonG)
eos_tarball_path | Where the tarball of CyMiniAna exists to use in batch job (/store/user/lpctop/ttbarAC/flatNtuples/CWoLa/)
username   | (demarley)
executable | The executable you want to process.  There are only two options at the moment. (run)
test     | If `True`, only one job will be submitted to batch. (False)
submit   | If `True`, jobs will be submitted to batch, otherwise all batch scripts are prepared, but none are submitted. (True)
verbose  | Lots of print statements -- recommended to be `True` so you can catch crashes. (True)
config   | The CyMiniAna configuration file you want to use with all proper options defined (config/cmaConfig.txt)

The configuration is processed using [util.py](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/python/util.py#L81-L92)  
which will just read the file and convert the `<arg> <value>` into a `key:value` dictionary.
(Some values are then converted from `string` to `boolean`.)  
Then arguments define different attributes of the `batch/batchSubmission.py` class `BatchSubmission`.
In the `config` option, the output path and input file arguments are not necessary.  
They will be overriden by the options presented in the batch configuration file.

