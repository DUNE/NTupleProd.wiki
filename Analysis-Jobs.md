This page describes the process to create multiple subfiles that will later be merged together. This assumes the user has set up NTupleProd following [these instructions](https://github.com/DUNE/NTupleProd/wiki#setting-up), which will allow us to use scripts to assist in the submission and keep-up of analysis jobs.

Analysis ntuple production should be done as a campaign, wherein all files from a dataset (or collection of datasets) are processed. For this example, we'll consider a portion of the 1 GeV/c ProtoDUNE-SP Prod4a dataset (PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 -- see [here](https://wiki.dunescience.org/wiki/ProtoDUNE-SP_datasets) for more datasets).

# Checking cache status of files 
Before submitting files, the first action should be make sure all files within the dataset are staged (meaning they are available on disk). One can check how many files within a dataset are staged using a script from duneutil called `new_cache_state.py`. It can be called as follows `new_cache_state.py -d <dataset>`. This will take a few minutes (about 5 minutes for a 5000 file dataset).

# Prestaging files
If some files within the dataset are not prestaged, one can use the following steps to prestage these.

**To do: write out the full steps **
`samweb run-project --defname=PDSPProd4a_MC_1GeV_reco1_sce_datadriven_v1_00 --schema https 'echo %fileurl && curl -L --cert $X509_USER_PROXY --key $X509_USER_PROXY --cacert $X509_USER_PROXY --capath /etc/grid-security/certificates -H "Range: bytes=0-3" %fileurl && echo'`