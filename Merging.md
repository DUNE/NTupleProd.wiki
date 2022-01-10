This page describes the process by which one can merge together multiple intermediate analysis files into a 'master' file. This assumes you have read the instructions given [here](https://github.com/DUNE/NTupleProd/wiki/Analysis-Jobs) and are ready to merge the files produced by this step. 

The merging step includes submitting a job with specified list of files to merged together. The job uses [hadd_wrapper.py](https://github.com/DUNE/NTupleProd/blob/develop/python/hadd_wrapper.py) to invoke ROOT's `hadd` command and to also merge individual files' metadata together.

## Creating The List
The first step is to create a list of the files you want to merge. The easiest (and slightly clunky) way to do this is to locate the files by hand. (Possibly think of a better way to do this) With this available, it is time to send the job.

## Submitting 
You can use `submit_hadd_wrapper.py` to submit the `hadd_wrapper` job. Use `-h` to see the options available to the script.

```
$ submit_hadd_wrapper.py -h
usage: submit_hadd_wrapper.py [-h] [--config CONFIG] [--output_dir OUTPUT_DIR] [--extra_dir EXTRA_DIR] [--dry_run] [--ls_cfg] --listname
                              LISTNAME [--split SPLIT] [--output_name OUTPUT_NAME] [--lifetime LIFETIME]

Submission script for hadd_wrapper

optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG       Which config
  --output_dir OUTPUT_DIR
                        Output top dir
  --extra_dir EXTRA_DIR
                        Output lower level dir
  --dry_run             Tell fife_launch to do a dry_run
  --ls_cfg              ls cfg directory
  --listname LISTNAME
  --split SPLIT
  --output_name OUTPUT_NAME
  --lifetime LIFETIME
```
* The `--config` flag is used to specify a custom submission cfg file to call hadd wrapper. Without specifying this, it will submit the installed hadd_wrapper.cfg file. 
* `--output_dir` and `--extra_dir` are used to specify the output directory similarly to `lar_wrapper`.
* `--dry_run` tells `fife_launch` to not submit the job.
* `--ls_cfg` is used to display the contents of the installed cfg directory.  
* `--listname` is used to specify the name of the list of files to be supplied to the job. Note for versions below v09_39_01_02, the list should be within `/pnfs/dune/resilient`. For version >= v09_39_01_02, the submission script uses the [Rapid Code Distribution Service](https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/Rapid_Code_Distribution_Service_via_CVMFS_using_Jobsub) and the list can be within `/dune/app`, `/dune/data`, or `/dune/data2`.
* `--split` is used to tell the `hadd_wrapper.py` script to split up the hadd into multiple steps. This is due to the fact that there is a limit on the number of characters that can be supplied as arguments to `hadd`. 
* `--output_name` is the requested name of the output file. 
* Finally, `--lifetime` is the amount of time to request in the job submission (default is 12hr). Long input lists can take quite a long time to process.

To complete the example started on the Analysis Jobs page, I have called the following command
```
$ submit_hadd_wrapper.py --output_dir /pnfs/dune/scratch/users/calcuttj/pduneana_production/mc/Set00/Example_12_8_21_hadd/ --list /pnfs/dune/resilient/users/calcuttj/example.list --split 1 --output_name PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00_example_12_8_21.root ```

## Retiring Intermediate Files
The analysis files merged in this step are at this point still listed within SAM. In order to prevent issues with auditing files in the future, they will need to be retired. Users should do this after a successful merge so that they do not erase metadata info used within the merging step. The `retire_temp_files.py` script can be used for this purpose.

```$ retire_temp_files.py -h
usage: retire_temp_files.py [-h] [-u U] [-t T] [--dry_run] [-d D] [-l]

Script to retire temporary files

optional arguments:
  -h, --help  show this help message and exit
  -u U        Username
  -t T        data tier
  --dry_run
  -d D        Add check for if the file is a child of a file matching this dataset)
  -l
```

Filters for these files can be added using the flags listed above. `-u` filters for files created by the given username (this should be your own). `-t` is to set the data tier (they should all be root-tuple-virtual and this is the default option given -- this should probably be removed). `-d` tells SAM to check for files that are a child of the given dataset (in this case, the MC SCE datadriven reconstructed level files). `--dry_run` tells the script to not complete the retirement step. `-l` tells the script to list the files before retiring (this can be combined with `--dry_run` to just list the files matching the query).