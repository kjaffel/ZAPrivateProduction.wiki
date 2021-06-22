## ClusterManagmentError:
If you tried to generate your gridpacks and you face such an error, try `condor_spool` or `condor` instead of `1nh`
```bash
Command "launch -n pilotrun" interrupted with error:
ClusterManagmentError : fail to submit to the cluster: 
	bsub error, returned signal No such file or directory
	
Please report this bug on https://bugs.launchpad.net/mg5amcnlo
More information is found in '/eos/home-k/kjaffel/ZAAnalysis_run2/ZAPrivateProduction/genproductions/bin/MadGraph5_aMCatNLO/HToZATo2L2B_500p00_300p00_40p00_bbH4F_TuneCP5_13TeV-amcatnloFXFX-pythia8/HToZATo2L2B_500p00_300p00_40p00_bbH4F_TuneCP5_13TeV-amcatnloFXFX-pythia8_gridpack/work/processtmp/pilotrun_tag_1_debug.log'.
Please attach this file to your report.
```
## req_acc and events generation[1]:
1. When you do the launch of the NLO event generation, set the parameter in 'nevents' to zero (in the run_card) and the parameter req_acc to 0.001 (also in the run_card). This will skip the event generation step, but does create the grids with a 0.001 relative precision (basically enough for infinite number of events) that can be used to generate events later on. 
2. If you want to generate less than a total of 1M events, you can increase the req_acc to 1/sqrt(number of events) so that the grid setup step is slightly faster. 
3. If you set nevents to none zero value and req_acc to 0.001 you will have jobs that run forever on the cluster !
> ### references : 
> [1] https://answers.launchpad.net/mg5amcnlo/+question/243268

