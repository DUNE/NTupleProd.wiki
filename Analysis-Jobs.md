This page describes the process to create multiple subfiles that will later be merged together. This assumes the user has set up NTupleProd following [these instructions](https://github.com/DUNE/NTupleProd/wiki#setting-up), which will allow us to use scripts to assist in the submission and keep-up of analysis jobs.

Analysis ntuple production should be done as a campaign, wherein all files from a dataset (or collection of datasets) are processed. For this example, we'll consider a portion of the 1 GeV/c ProtoDUNE-SP Prod4a dataset (PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 -- see [here](https://wiki.dunescience.org/wiki/ProtoDUNE-SP_datasets) for more datasets).

# Checking cache status of files 
Before submitting files, the first action should be make sure all files within the dataset are staged (meaning they are available on disk). One can check how many files within a dataset are staged using a script from duneutil called `new_cache_state.py`. It can be called as follows `new_cache_state.py -d <dataset>`. This will take a few minutes (about 5 minutes for a 5000 file dataset).

# Prestaging files
If some files within the dataset are not prestaged, one can use the following steps to prestage these.

1. First, do `unsetup curl`. The command we will use to prestage has an issue with the version of `curl` that is usually set up.
2. Make sure you have a valid proxy. Run `setup_fnal_security`. Something like the following will display. 

```
$ setup_fnal_security 
Checking if /tmp/x509up_u52312 can be reused ... no
Authorizing ...... authorized
Fetching certificate ..... fetched
Storing certificate in /tmp/x509up_u52312
Your certificate is valid until: Wed Dec 15 09:55:43 2021
No valid VOMS proxy found, getting one
Your identity: /DC=org/DC=cilogon/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=Jacob Calcutt/CN=UID:calcuttj
Contacting  voms1.fnal.gov:15042 [/DC=org/DC=incommon/C=US/ST=Illinois/L=Batavia/O=Fermi Research Alliance/OU=Fermilab/CN=voms1.fnal.gov] "dune" Done
Creating proxy ................................................ Done

Your proxy is valid until Mon Dec 13 09:55:44 2021
```

3. Make sure your `X509_USER_PROXY` is set to the file `/tmp/x509up_uXXXXX` as displayed on your screen (this is unique to each user). `export X509_USER_PROXY=/tmp/x509up_uXXXXX`
4. Run the following command to start prestaging the dataset. Note that this will take some time to complete as it has to go over all the files in the set.
```
samweb run-project --defname=<dataset> --schema https 'echo %fileurl && curl -L --cert $X509_USER_PROXY --key $X509_USER_PROXY --cacert $X509_USER_PROXY --capath /etc/grid-security/certificates -H "Range: bytes=0-3" %fileurl && echo' --parallel=5
```

You can add the following to your `~/.bashrc` file in order to turn this into a simple command. 
```
PrestageSet() {
  samweb run-project --defname=${1} --schema https 'echo %fileurl && curl -L --cert $X509_USER_PROXY --key $X509_USER_PROXY --cacert $X509_USER_PROXY --capath /etc/grid-security/certificates -H "Range: bytes=0-3" %fileurl && echo' --parallel=5
}
```
With this, you can use `PrestageSet <dataset>` to run the project and prestage a dataset.

A helpful page for monitoring the prestage is found [here](https://samweb.fnal.gov:8483/station_monitor/dune/stations/dune/projects). Navigate to the project that was created by the command above and you can monitor the progress of the prestage.

Once all files in the dataset are prestaged, it is time to move on to submitting the jobs for the dataset.


# Submitting jobs
This step includes submitting analysis jobs, checking the progress of these, and resubmitting any that failed due to issues with the site or resources. The jobs run a script called [lar_wrapper.py](https://github.com/DUNE/NTupleProd/blob/master/python/lar_wrapper.py) that wraps around `lar` to help facilitate with getting correct metadata and declaring the file to sam (to be hadded later on).

## Initial Submission
A script to submit lar_wrapper called `submit_lar_lar_wrapper.py` is available, and can be called directly once `NTupleProd` is setup. The available flags can be shown using the `-h` flag as such:
```
$ submit_lar_wrapper.py -h
usage: submit_lar_wrapper.py [-h] [--config CONFIG] --fcl FCL [--output_dir OUTPUT_DIR] [--extra_dir EXTRA_DIR] [--dataset DATASET]
                             [--dry_run] [--ls_cfg]

Submission script for lar_wrapper

optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG       Which config
  --fcl FCL             FCL file name
  --output_dir OUTPUT_DIR
                        Output top dir
  --extra_dir EXTRA_DIR
                        Output lower level dir
  --dataset DATASET     Which dataset
  --dry_run             Tell fife_launch to do a dry_run
  --ls_cfg              ls cfg directory
```

* The `--ls_cfg` flag will tell this script to list the contents of the directory holding the default submission config files, so that users can view these and understand their contents. No other actions will be performed. 
* `--config` can be used to point to a custom submission .cfg file. If left empty, the script will use the installed `lar_wrapper.cfg` file.
* `--fcl` is a required flag. Without this, the script will not submit jobs. This will be the fcl file used within the jobs. If the fcl file provided is given within a path, it will be submitted along with the job. If not, it is assumed to be installed within `protoduneana`. Note for versions below v09_39_01_02, if a custom fcl is passed to this, it should be within `/pnfs/dune/resilient`. For version >= v09_39_01_02, the submission script uses the [Rapid Code Distribution Service](https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/Rapid_Code_Distribution_Service_via_CVMFS_using_Jobsub) and the fcl can be within `/dune/app`, `/dune/data`, or `/dune/data2`.
* `--output_dir` is the top-level of the intended output directory.
* `--extra_dir` is any additional directory structure below `--output_dir` wanted by the user. Output files will be placed in `output_dir/extra_dir/JobCluster_JobProcess`
* `--dataset` is the dataset intended to be processed
* `--dry_run` is a flag to tell `fife_launch` to **not** perform the submission and to instead display what the calls it would perform.

For this example I've submitted using a custom fcl file on the `PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00` dataset.
```
submit_lar_wrapper.py --fcl /pnfs/dune/resilient/users/calcuttj/job/grid_pduneana_Prod4_job_g4rw_systs_new.fcl --output_dir /pnfs/dune/scratch/users/calcuttj/pduneana_production/mc/Set00 --extra_dir Example_12_8_21/ --dataset PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00
```
We will monitor the status of these jobs.

## Job Monitoring
Several tools exist for monitoring the jobs.
1. Using `jobsub_q --user <username>`, the jobs can be shown interactively. 
2. [Grafana](https://fifemon.fnal.gov/monitor/) can be used to monitor the status of your jobs. Select 'User Batch Details' under dashboards, then select your username in the 'user' dropdown menu
3. [Kibana](https://fifemon.fnal.gov/kibana/app/kibana#/) can also be used to monitor the status of your jobs, as well as display stdout and stderr logs for debugging. Select 'Dashboard' on the left, then 'Fifebatch History'. In the search bar on this page, you can type `Owner:<username>` to show previously ended jobs (and whether they completed, failed, or were cancelled). 

## Auditing and Resubmission
Eventually, your jobs will finish (whether they fail or are successful) or will be held (if they are held again after being autoreleased from a first hold). At this point, it is time to resubmit the failures (including those that are held).

The first step is to cancel the held releases using the following command `jobsub_rm --user <username>`

Now, it's time to figure out which files in the dataset were not successfully processed and create a 'makeup' set. There is a script in `NTupleProd` called `audit.py` that is available for this. The flags for this script can be viewed using `-h` as such
```
$ audit.py -h
usage: audit.py [-h] -d DATASET [-v VERSION] [-u USER] [--new-dataset NEW_DATASET] [--make MAKE]

Auditing script

optional arguments:
  -h, --help            show this help message and exit
  -d DATASET, --dataset DATASET
                        Dataset to check
  -v VERSION, --version VERSION
                        protoduneana version
  -u USER, --user USER  User
  --new-dataset NEW_DATASET
                        Which dataset was this added to?
  --make MAKE           Create a definition with the supplied name
```

The `-d` flag is the reconstructed-level dataset to check. `-v` can be used to add an additional check on the version of protoduneana used to process the files. `-u` specifies that the file was processed by a specific user. `--new-dataset` can be used to check if the output files were added to a dataset (i.e. a makeup dataset). Finally, `--make` is used to create a new dataset out of the unprocessed files. Note that you must provide a new dataset name with the word 'makeup' in it. Also, the name should start with your username (samweb will complain if not).

Running `audit.py` shows how many unprocessed files in the dataset remain.
```
$ audit.py -d PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 -u calcuttj
defname:PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 and not isparentof:(data_tier root-tuple-virtual and user calcuttj)
Got 110 files
```

Using the `--make` option will create a new dataset with the supplied name:
```
$ audit.py -d PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 -u calcuttj --make calcuttj_PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_makeup_12_8_21
defname:PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 and not isparentof:(data_tier root-tuple-virtual and user calcuttj)
Got 110 files
Supplied definition calcuttj_PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_makeup_12_8_21 to --make
calcuttj_PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_makeup_12_8_21 does not exist. Will create this definition
Creating definition 'calcuttj_PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_makeup_12_8_21' From query 'defname:PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 and not isparentof:(data_tier root-tuple-virtual and user calcuttj)'
Created defintion
```

Running with the `--make` option with an already existing dataset, it will ask if you want to replace the files in the dataset as such
```
$ audit.py -d PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 -u calcuttj --make calcuttj_PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_makeup_12_8_21
defname:PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 and not isparentof:(data_tier root-tuple-virtual and user calcuttj)
Got 110 files
Supplied definition calcuttj_PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_makeup_12_8_21 to --make
calcuttj_PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_makeup_12_8_21 exists. Do you want to delete this defnition and recreate it with 110 files (y/n)?
```
Reply `y` or `n` to replace the set.

Using the newly created makeup set, we can send off jobs to process the remaining files using the same command as before, but with the makeup set given for the input dataset.

Repeat the auditing and resubmission process until the full dataset is complete