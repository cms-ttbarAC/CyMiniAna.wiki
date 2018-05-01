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
`config/batchConfig.txt`          | Configuration file for batch jobs (this is just an example, user can write their own)
`config/tarCMSSW.sh`              | Shell script used to tar the CMSSW directory for submitting batch jobs

## Procedure

1. commit all code & push any necessary changes
2. Open the tar script (`config/tarCMSSW.sh`) and ensure the arguments are correct, e.g., `eos_path`. 
3. Copy the tar script to `$CMSSW_BASE/..` (one directory above the CMSSW release)
4. execute `source tarCMSSW.sh` to tar the CMSSW directory & upload it to EOS
    - During this step watch the verbose output of the tarball being created to catch if any large and unnecessary files are being included!  If there is extra material, either delete it or exclude that path from the tar process.
5. Return to the CyMiniAna directory (`$CMSSW_BASE/src/Analysis/CyMiniAna`) and submit batch jobs via `python python/submitBatchJobs.py config/batchConfig.txt`

## Configuration
The configuration requires a certain set of arguments be defined to successfully submit batch jobs.  
Here is an example configuration file (`config/batchConfig.txt`):

```
date today
output_dir eos
eos_path /store/group/lpctop/ttbarAC/flatNtuples/ttbarAC_skim-v0.2/SingleMuonHv3/$TODAY
subdir SingleMuonHv3
eos_tarball_path /store/group/lpctop/ttbarAC/flatNtuples/ttbarAC_skim-v0.2/
files config/officialSamples/listOfSingleMuonHv3Files.txt
username demarley
executable run
test False
submit True
verbose True
config config/cmaConfig.txt
```

The different options are defined below.

Argument | Description
-------- | -----
date     | The date to be used in the EOS directory for saving the output.  Can be any arbitrary string. The default (`today`) uses the current day the jobs are submitted, e.g., `30Apr2018`.
output_dir | Output directory.  Only EOS is supported right now. (eos)
eos_path | Path to store the samples. (`/store/user/lpctop/ttbarAC/flatNtuples/SingleMuonHv3/$TODAY`).  The string `$TODAY` in this setup will be replaced with the current date.
subdir   | Sub-directory to place the batch files needed to monitor the jobs, e.g, log, error, out, etc. (SingleMuonG)
eos_tarball_path | Where the tarball of CyMiniAna exists to use in batch job (/store/user/lpctop/ttbarAC/flatNtuples/CWoLa/)
files     | The MiniAOD files to access and process into flat ntuples.  (`config/officialSamples/listOfSingleMuonHv3Files.txt`)
username   | LPC username (demarley)
executable | The executable you want to process.  There are only two options at the moment. (`run`)
test     | `True`/`False`: If `True`, only one job will be submitted to batch, else all jobs will be submitted.
submit   | `True`/`False`: If `True`, jobs will be submitted to batch, otherwise all batch scripts are prepared, but none are submitted.
verbose  | Lots of print statements -- recommended to be `True` so you can catch crashes.
config   | The CyMiniAna configuration file you want to use with all proper options defined (see `config/cmaConfig.txt`)

The configuration is processed using [util.py](https://github.com/cms-ttbarAC/CyMiniAna/blob/master/python/util.py#L81-L92) which will just read the file and convert the `<arg> <value>` information in each line into a `key:value` dictionary.
(Some values are then converted from `string` to `boolean`.)  
Then arguments define different attributes of the `batch/batchSubmission.py` class `BatchSubmission`.
In the `config` option, e.g., `config/cmaConfig.txt`, the `output path` and `input file` arguments are not necessary, they will be overwritten by the options presented in the batch configuration file.


## Post-processing

After submitting batch jobs, you may want to merge the outputs (the files should be relatively small and there will be a lot of them).  To do this, there are a few scripts

- `config/hadd_files.csh`
- `config/copy_files.csh`
- `config/delete_files.csh`

First, `hadd` all of the files you want together using `config/hadd_files.csh`.  Check inside the file before doing anything to make sure that the proper samples are merged together.  
Once the samples have been merged, you can copy them to EOS using `config/copy_files.csh`.  
This will put the samples back on EOS.  
Once the files are copied, you can delete the original samples (to avoid duplication of data) using `config/delete_files.csh`. 