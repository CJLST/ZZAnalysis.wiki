# Submitting jobs

A list of samples to be processed is maintained in csv files in [test/prod](https://github.com/CJLST/ZZAnalysis/tree/Run3/NanoAnalysis/test/prod).

These files specify the name assigned to the sample, cross section, BR, dataset name, the number of files per job, and additional customization for each sample (flags, etc); see below for more details.

One can comment lines to select which samples to run on.

### Steps for a full production:

Note that **enough quota should be available** in the submit area to hold all output. This is typlically not the case in AFS home areas. For this reason **It is recommended to create the working area on the user's /eos/ area** and to use the [eossubmit schedd](https://batchdocs.web.cern.ch/local/eossubmit.html), which can be set up with:

`module load lxbatch/eossubmit`

(once in every shell). 

It is also possible to submit from an AFS area; in this case it is possible to specify a destination folder in /eos/home/ where jobs will transfer their output (see "-t transfer option below"). This used to be the recommended approach before eossubmit became available; it is now best avoided as it often causes AFS overload problems.

1. Setup your GRID credentials:
   ```
   voms-proxy-init --voms cms
   ```
2. Create the job scripts (for example, the 2022 Data):
    ```
    batch_Condor.py samples_2022_Data.csv
    ```
    The job scripts are creaded in a folder named PROD_\<name_of_csv_file\>_\<CJLST_framework_commit_number\>, eg. PROD_samples_2022_Data_957f6ca in this case.
    

3. Submit the jobs:
    ```
    cd PROD_samples_2018_Data_b738728
    resubmit_Condor.csh
    ```
Note: before submitting the jobs, it is possible to check the status of the server that will submit on your behalf (called bigbirdXX). First, type:
`condor_status -schedd`
Then, look for the bigbirdXX with the least amount of jobs running; pass the schedd number XX to the submit command:
    ```
    resubmit_Condor.csh XX
    ```
(you can also switch your machine to that schedd by typing:  `export _condor_SCHEDD_HOST="bigbirdXX.cern.ch"`;`export _condor_CREDD_HOST="bigbirdXX.cern.ch"`)
  
4. Check how many jobs are still running or pending  on Condor:
    ```
    condor_q
    ```
(if a specific scheedd was specified in the point above, you have to either specify it with `-name bigbirdXX` or set the `_CONDOR_SCHEDD_HOST` environment variable)

5. Once the jobs are done, from the same folder:
    ```
    checkProd.csh
    ```
    This checks all jobs and moves all those which finished correctly to a subfolder named `AAAOK`.

    It **can be safely run even while jobs are still running**; jobs folders are moved only when they are fully completed.
    
    A failure rate of <1% is normal due to transient problems with working nodes. Larger failure rates indicate an actual problem and should be investigated before resubmitting.

    To resubmit failed jobs it is necessary to wait all jobs to be finished - it is no longer possible to resubmit failed jobs while the rest of the same processing is running (this would require some revision of scripts). If jobs are stuck, they can be killed with `condor_rm <cluster>` (kill all jobs of specified cluster) or `condor_rm -a` (kill all of your jobs).
    Once no more jobs are running, resubmit failed ones with:
    
    ```
    checkProd.csh
    cleanup.csh
    resubmit_Condor.csh
    # wait all jobs to finish
    ```
    Repeat until all jobs succeed for data; a small fraction of failures is acceptable for MC.


6. Once all jobs are finished, the trees for the different jobs need to be hadded:
    ```
    haddChunks.py <path>
    ```
    where `<path>` is the folder where Chunks with tree outputs are located - normally `AAAOK` in the production folder, unless the option -t has been used to transfer the output directly to EOS (see below), in that case the destination eos folder should be specified.

    Hadded trees are saved in the same folder as chunks. It is possible to specify a different destination with the `-a <destpath> option; for example to write directly to a different folder in your CERNBox directory /eos/user/\<initial\>/\<username\>, or in a group's area.

    If you store hadded samples in a private eos folder, access to others can be granted from the CERNBox website (http://cernbox.cern.ch): find the folder and share with the e-group "CJLST-hzz4l@cern.ch".

7. For data, hadding results in a separate tree for each dataset (PD, era, epoch). `haddData.py` can be used to merge the different PDs. This is deprecated: it is suggested to set up further processing to use the individual data datasets directly.

## Submission from AFS and `-t` transfer option

It is highly recommended to create working areas on `/eos`. However, if jobs have to be submitted from an AFS area, it is possible to specify the the output to be directly transferred to /eos at the end of job, to avoid hitting the AFS quota. Example:
    ```
    batch_Condor.py samples_2018_Data.csv -t /eos/user/j/john/230426
    ```
In using this option, please note that:
   * The destination folder must be under /eos/user/. 
   * Subfolders are created in the destination folder, matching the production directory tree (e.g. `/eos/user/j/john/230426/2022_Data_957f6ca/ggH125_Chunk0`, etc.)
   * a link to the transfer area is created in the production folder.
   * The Condor `max_materialize` option is set to avoid excessive AFS overload; this may limit the efficiency of processing.


# Notes for advanced usage
## Customizing all jobs in a csv file
There are two ways of applying customizations to all entries of a csv file without having to edit each line:

1. **The `-a` option**: can be used to add variables or pyFragments to all samples, overriding the values specified for individual samples:

   `batch_Condor.py -a "bestCandByMELA=False;A_VARIABLE=42;defaultProbs.py" samples_2022EE_MC.csv`

2. Specifying a default value in the header line of the csv file, e.g:  

   `[...],::variables=bestCandByMELA=False;A_VARIABLE=42,::pyFragments=defaultProbs.py,`

   These default values _are overridden_ by variables by the values specified for individual samples

Priorities thus work in this way:
- for variables: a default value is overriden by the value specified in the sample's line, which is overriden by the value specified with `-a`
- for pyFragments: fragments are added to the configuration in this order: default value, specified in the sample's line, specified with `-a`. Any variable specified in the pyfragments will be overriden accordingly. 

Note that variables specified both excplicitly and in pyFragments may override each other in unexpected ways; it is always advisable to check the result by inspecting the output of `batch_condor.py` (prints the actual value of variables and list of pyfragments used) and running a sample jobs (look at values printed out in the initialization phase)


### Customizing jobs for STXS analysis
To set up jobs for STXS (adding probabilities, setting the best candidate selection by KD and not by Z masses), use:
```
batch_Condor.py -a "STXS_probs.py" samples_2022EE_MC.csv 
```

## CSV file field specification
**identifier**: name given to the sample.<br>
**process**: Used to group samples by physics process (feature currently unused in ZZAnalysis)<br>
**crossSection, BR**: The xsection weight in the trees will be set using xsection\*BR. The two values are kept separate just for logging reasons as only their product is used, so one can directly set the product in the crossSection field, use BR for the filter efficiency, etc.<br>
**execute**: reserved for future development.<br>
**dataset,prefix**:<br/>
If prefix = `dbs`, dataset is assumed to be the dataset name and the list of files is taken from das.<br/>
If prefix = `dbs-user`, dataset is assumed to be the dataset name and the list of files is taken from das using the prod/phys03 user instance.<br/>
If prefix = `list`, dataset is understood as the local path of a text file with the list of input files.<br/>
If prefix = `local`, dataset is understood as the full path of a single file (accessible on afs or eos) <br/>
If prefix = `source.fileNames`, the list of files present in the .py file is used and splitted across jobs (miniAOD jobs only)<br/>
Otherwise, the string "prefix+dataset" is assumed to be an EOS/xrootd path to a folder where files are located.<br/>
**pattern**: reserved for future development.<br>
**splitLevel**: number of files per job.<br>
**::variables**: list of additional python variables to be set for this specific sample. Special variables:<br/>
`PD`: Primary dataset in data (Muon, EGamma, etc); determines trigger requirements to be applied. If not set or empty, the sample is assumed to be MC.
Use `Any` to apply the OR of all triggers in data.<br/>
`JOBTYPE`: if set to `nanoAOD`, the job is configured to run on nanoAODs. If not set, the code tries to determine the input type from the input file names.<br/>
**::pyFragments**: list of additional python snippets to be loaded for this specific sample (eg json); assumed to be found in the pyFragments subdir.<br>
**comment**: A text comment

Default values can be specified in the first line (format line) by setting e.g. `::variables=bestCandByMELA=False;A_VARIABLE=42`; see section "[Customizing all jobs in a csv file](https://github.com/CJLST/ZZAnalysis/wiki/SubmittingJobs#customizing-all-jobs-in-a-csv-file)" 

## resubmit.csh and grid certificates.
The scripts submits all jobs through CONDOR. In addition:
* it logs the job number in the log files under log/ (useful in case the status a specific jobs need to be checked or killed)
* it checks if a valid grid proxy is available, and in that case it makes it available to the working node. This is needed to run on samples that are not available on eos. See [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookXrootdService#OpenwithRoot) for details on how to get a grid proxy.

## checkProd.csh and handling of failures 
The checkProd.csh script checks the cmsRun exit status (that is recorded in the exitStatus.txt file) and the validity of the root file after it is copied back.

It **can be safely run even while jobs are still running**; jobs folders are moved only when they are fully completed.

## Debugging failures
If a large fraction of chunk fail, please inspect the log files to determine the cause of the failures. 
* The files in the `log/` subfolder contain the Condor log/errors, these may be useful to understand what happened on the Condor node, but generally don't contain the details of the error
* The actual output of the job is in the file log.txt.gz. Note that this is to be found in the destination folder on EOS if the -t option has been specified. The actual error must be searched for here (file access errors, segmentation violation, runtime errors, etc).

Failures fall broadly into a few categories:
  * Files that are not accessible: an error appears right after attempting to open the file, possibly after several retries and/or after the open is attempted at different sites. Specifying the global redirector may help in this case (see below) as it may pick a replica in a different site.
  * Corrupted files: the file is opened, and some events are processed, but some read error happens in the middle. These can be due to corrupted replicas in some of the sites, or communication issues with the remote sites. Also in this case, Specifying the global redirector may help
  * CONDOR kills the job because it exceeeds resource usage; this is generally apparent from the files in the log/ folder
  * Genuine job crashes due to configuration or issues in the code; these needs to be debugged by experts.
* In order to determine the source of the problem, start inspecting the log.txt.gz file for each failing chunk:
  * Start from the end of the file and go back to find the actual error. Note that the last error message is not necessarily the cause; for example, corrupted files will generally result in a file read error followed by a crash, that is the effect, not the cause of the problem.
  * If the log output stops with no error message, the problem may be due to a CONDOR problem, timeout, etc. Check the files in the log/ folder, which should report what happened on the CONDOR side.
  * In some cases, in particular when running with the EOS transfer (-t) option, the log.txt.gz file may be missing. In this case, try one of the following:
    * check the files in the log/ folder for any hint;
    * run the job interactively, redirecting the output (`cmsRun run_cfg.py |& tee log.txt`);
    * resubmit the job; 
    * if the output is still missing try remaking the chunks in a different folder without the -t option and resubmit the failing one alone, 

### Specific solutions processing failures for the miniAOD framework
If the failure is due to a file access error, do the following:
* **Specify a redirector explicitly**, and resubmit the job. _**This is the first thing to be tried in general**_.<br/>
  A script to patch chunks is available; within the folder containing the Chunks to be modified, run
```
forceRedirector.csh
```
* If you suspect the file is not accessible or corrupted try copying the file locally: <br/>
  `xrdcp -d 1 -f root://cms-xrd-global.cern.ch//store/[...] $TMP` 
  * If the transfer fails, report it to JIRA (see below).
  * Even if the transfer succeeds, the file may still be corrupted; this is likely the case if in the log.txt.gz the file is opened succesfully and an error appears after a number of events have been read. To verify this, obtain the checksum of the transferred file with:
   `xrdadler32 $TMP/[file]`<br/>
    and compare it with the value reported by [das](https://cmsweb.cern.ch/das/) (search for the file path, click on "show" and search for the "adler32" value)
* Sometimes, due to network problems, files on remote files keep failing even if copying them with xrdcp as specified above succeeds. In this case, it is possible to tweak the affected chunks to **prefetch** the input files before starting the processing.
For this purpose, run:
```
forcePrefetch.csh
```
  **IMPORTANT:** this is sufficient for job sets created with the -t transfer to EOS) option. 
If the production is set up to write jobs back to the submission area, CONDOR will try to copy back the prefetched files as well. To avoid this, please add the following to `batchScript.sh` script within each of the concerned chunks, before the last line (`exit $cmsRunStatus`):

`find . -type f -name "*.root" ! -name 'ZZ4lAnalysis.root' -exec rm -f {}`

* Please note that opening the file from root via xrootd may fail for no good reason if the file is specified as command line argument; in case you want to try this please use `TFile::Open("root://cms-xrd-global.cern.ch//store/[...]")`. Even in this case, the fact that the file is opened correctly does not exclude it is bad (e.g. truncated) on the remote server.
* Note that a file may have different replicas in different sites, so running at different times may lead to different outcome because xrootd picks a different replica. Some details on accessing a specific replica with rucio can be found in [this thread](https://cms-talk.web.cern.ch/t/unaccessible-2016ul-data-files/28607/6?u=amapane).
* It is possible to ignore file access failures adding the following at the end of run_cfg.py:<br/>
`process.source.skipBadFiles = True`<br/>
This can be useful if a job keeps failing for a given file, and one wants to process the rest of the job's files nevertheless. If using this, keep in mind that the job will succeed even if not all input files have been processed!

### Reporting bad or unaccessible files
Please open a ticket for files you have verified to be unaccessible or corrupted (bad checksum) on [JIRA](https://its.cern.ch/jira/projects/CMSTRANSF).
An example of such a report can be found [here](https://its.cern.ch/jira/browse/CMSTRANSF-694).

In case a sample is present only at tape, one can try transferring the sample to T1 or T2 sites via [rule](https://cmsdmops.docs.cern.ch/Users/Subscribe%20data/) auto-approval. First you need to setup the RUCIO client following these [steps](https://twiki.cern.ch/twiki/bin/viewauth/CMS/Rucio). Basically setting up the RUCIO client comes down to these four commands which you should run from lxplus command line:

```
source /cvmfs/cms.cern.ch/cmsset_default.sh  #Optional: Not required by members of the zh group 
source /cvmfs/cms.cern.ch/rucio/setup-py3.sh
voms-proxy-init -voms cms -rfc -valid 192:00
export RUCIO_ACCOUNT=`whoami` # Or your CERN username if it differs
```

As a second step you need to run these commands for each sample (here shown for one specific sample) which is on tape:

```
rucio add-rule \
    cms:/QCD_Pt_470to600_TuneCP5_13TeV_pythia8/RunIISummer20UL18NanoAODv9-20UL18JMENano_106X_upgrade2018_realistic_v16_L1v1-v1/NANOAODSIM \
    1 \
    'rse_type=DISK&cms_type=real\tier=3\tier=0' \
    --lifetime 86400 \
    --activity "User AutoApprove" \
    --ask-approval \
    --grouping 'ALL' \
    --comment "Details for use, ticket reference if any"
```
In this exaple a transfer request for one specific sample (/QCD_Pt_470to600_TuneCP5_13TeV_pythia8/RunIISummer20UL18NanoAODv9-20UL18JMENano_106X_upgrade2018_realistic_v16_L1v1-v1/NANOAODSIM) was made. What these lines mean, and other options, you can find [here](https://cmsdmops.docs.cern.ch/Users/Subscribe%20data/). In short: Note that at the end of each line there's a backslash `\`. Flag `--grouping 'ALL'` prevents fragmentation of data across multiple RSEs. Lifetime should be set carefully, as this is a lifetime of a rule, expressed in seconds. Line `'rse_type=DISK&cms_type=real\tier=3\tier=0' \` is recommendation and excludes tier 3 and 0, meaning the sample will be transferred to either tier 1 or tier 2 disk. It may happen that some samples need to be transferred to a specific site, e.g. T2 (excluding T1 also). The transfer should be done within couple of days at most. Upon running these commands, you will be notified via email about the submission of the request. In this email you will find a link which takes you to a page of the created rule, where you can see the status of the sample, but also modify the rule.

## Debugging Condor problems
If jobs take forever to start, or go to HOLD state, please refer to this [debugging guide](https://indico.cern.ch/event/611296/contributions/2604409/attachments/1473514/2281097/EUCW17-Debugging.pdf).


