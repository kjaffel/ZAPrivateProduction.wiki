
# proc_card.dat
 In this card you can define multiparticles labels, you should import a model and finally you define the process or processes that you are interested in generate with MG.  
```
set group_subprocesses Auto
set ignore_six_quark_processes False
set loop_optimized_output True
set complex_mass_scheme False
import model sm
define p = g u c d s u~ c~ d~ s~
define j = g u c d s u~ c~ d~ s~
define l+ = e+ mu+
define l- = e- mu-
define vl = ve vm vt
define vl~ = ve~ vm~ vt~
import model 2HDMtII_NLO
set group_subprocesses Auto
set ignore_six_quark_processes False
set gauge unitary
set complex_mass_scheme False
define l+ = e+ mu+
define l- = e- mu-
define p = g u c d s u~ c~ d~ s~
define j = g u c d s u~ c~ d~ s~
define vl = ve vm vt
define vl~ = ve~ vm~ vt~

import 2HDM_NLO
  ## gg fusion and qq annhilation aT Tree-level , HEFT
generate p p > h2 > h3 Z HG=1, h3 > b b~, z > l+ l- @0
  ## bb associated production @LO 4F-scheme
add process p p > h2 > h3 Z b b~ @1
output HToZATo2L2B_LO


  ## NLO_4F-scheme
import model 2HDMtII_NLO
generate p p > h2 > h3 Z b b~ [QCD] @0 # bb associated production @ NLO 4F-scheme


  ## NLO_5F-scheme 
define p = p b b~  # include bb in the proton defintion
import model 2HDMtII_NLO-masslesbQuarks **or** simply import 2HDM5F_NLO
generate p p > h2 > h3 Z [QCD] @0 # bb associated production @NLO 5F-scheme

  ## gg fusion Loopinduced == LO == [noborn=QCD]
import model 2HDMtII_NLO   "no q q~ > h2 contribution , it's pure top and bottom loop"
generate p p > h2 > h3 Z [QCD] @0

```
- Check the [Link to OLD 2HDM cards](https://github.com/cms-sw/genproductions/tree/60013422c59c7c56c39441896f296cb371094777/bin/MadGraph5_aMCatNLO/cards/production/13TeV/higgs/HToZATo2L2B)
- Check the [Link to my 2HDM cards for full run 2 ]( https://github.com/kjaffel/ZAPrivateProduction/tree/master/PrivateProd_run2 )

- Be careful you need to keep an eye of discussion and report of known issues in centrally produced MC [here](https://twiki.cern.ch/twiki/bin/view/CMS/MCKnownIssues) !!



- The default number of unweighted events requested in aMC@NLO is nevents = 1E4.
- Normally for the event generation the number of requested unweighted events was increased to nevents = 1E5.
- When a fixed renormalization and factorisation scale was used, normally the renormalization and factorisation scale factor was set to muR_ref_fixed = muF1_ref_fixed = muF2_ref_fixed = 235 GeV.


# param_card.dat 
```
Please note that the automatic computation of the width is only valid in narrow-width approximation and at tree-level.
set param_card 25 width Auto
set param_card 35 width Auto
set param_card 36 width Auto
set param_card 37 width Auto

```
# run_card.dat: 
- [Matching and merging ] [Matching, A.George(UCSB)](http://hep.ucsb.edu/people/cag/Matching.pdf)
- [choice of asrwgtflavor](https://answers.launchpad.net/mg5amcnlo/+question/269595)