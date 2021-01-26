# Preparing the Cards : 
 The gridpack production depends on the following aspects:

   1.  Cards: A set of files that tells to MG what process to generate and different options.
   2.  MG distribution.
   3.  Script for launching the production. 

If one of these fails, everything fails. 
 The set of cards are composed of:

   1.  XXX_proc_card.dat: Is where you declare the process that ou are interested in generate.
   2.  XXX_run_card.dat: Is where you define different variables that sets particular options on how MG runs and generate the process.
   3.  XXX_param_card.dat: Is where you set the different values of the parameters of the model as masses. 
   4.  XXX_madspin_card.dat:

XXX stands for the name of the production you are interested to give, that can be whatever string but should be the same in all the cards.


# Troubles Shooting:
## ClusterManagmentError:
1. If you tried to generate your gridpacks and you face such an error, try `condor_spool` or `condor` instead of `1nh`
```
Command "launch -n pilotrun" interrupted with error:
ClusterManagmentError : fail to submit to the cluster: 
	bsub error, returned signal No such file or directory
	
Please report this bug on https://bugs.launchpad.net/mg5amcnlo
More information is found in '/eos/home-k/kjaffel/ZAAnalysis_run2/ZAPrivateProduction/genproductions/bin/MadGraph5_aMCatNLO/HToZATo2L2B_500p00_300p00_40p00_bbH4F_TuneCP5_13TeV-amcatnloFXFX-pythia8/HToZATo2L2B_500p00_300p00_40p00_bbH4F_TuneCP5_13TeV-amcatnloFXFX-pythia8_gridpack/work/processtmp/pilotrun_tag_1_debug.log'.
Please attach this file to your report.
```
## req_acc and events generation
1. When you do the launch of the NLO event generation, set the parameter in 'nevents' to zero (in the run_card) and the parameter req_acc to 0.001 (also in the run_card). This will skip the event generation step, but does create the grids with a 0.001 relative precision (basically enough for infinite number of events) that can be used to generate events later on. 
2. If you want to generate less than a total of 1M events, you can increase the req_acc to 1/sqrt(number of events) so that the grid setup step is slightly faster. 
3. If you set nevents to none zero value and req_acc to 0.001 you will have jobs that run forever on the cluster !
> [1] https://answers.launchpad.net/mg5amcnlo/+question/243268

