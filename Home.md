# Introduction
This repository is to be used to perform large-scale production of analysis ntuples for (currently) ProtoDUNE-SP. It uses fife_launch and custom wrappers around lar and hadd to create centralized ntuple files that will be available for analyzers to use. 


# Workflow
The intended workflow is split up into two parts:

1. Submitting jobs to create subfiles using [PDSPAnalyzer](https://cdcvs.fnal.gov/redmine/projects/protoduneana/repository/revisions/develop/entry/protoduneana/singlephase/Analysis/PDSPAnalyzer_module.cc).
2. Merging these files together 

Visit the following pages to learn more
1. [Analysis Jobs](https://github.com/DUNE/NTupleProd/wiki/Analysis-Jobs)
2. [Merging](https://github.com/DUNE/NTupleProd/wiki/Merging)

# Setting Up
This package is available via ups and can be set up as follows
`setup NTupleProd -v vXX_YY_ZZ`
where `vXX_YY_ZZ` is the version of your choice. You can list available versions using the following command
`ups list -aK+ NTupleProd`. Setting up this package allows you to use scripts (i.e. for job submission) out-of-the-box. 