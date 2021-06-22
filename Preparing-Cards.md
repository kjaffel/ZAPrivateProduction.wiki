The gridpack production depends on the following aspects:

   1.  Cards: A set of files that tells to MG what process to generate and different options.
   2.  MG distribution.
   3.  Script for launching the production. 

If one of these fails, everything fails. 
 The set of cards are composed of:

   1.  XXX_proc_card.dat: This is where you declare the process that you are interested in generating.
   2.  XXX_run_card.dat: This is where you define different variables that set particular options on how MG runs and generate the process.
   3.  XXX_param_card.dat: This is where you set the different values of the parameters of the model as masses. 
   4.  XXX_madspin_card.dat:

XXX stands for the name of the production you are interested to give, that can be whatever string but should be the same in all the cards.

## proc_card.dat:
 In this card you can define multi-particles labels, you should import a model and finally you define the process or processes that you are interested in generate with MG.  
> ## UFO model 2HDMt_II:
 1. bbH: bb-associated production:
 ```bash
  ## NLO_4F-scheme
import model 2HDMtII_NLO
generate p p > h2 > h3 Z b b~ [QCD] @0 # bb associated production @ NLO 4F-scheme
output HToZATo2L2B_bbH_4FS
  ## NLO_5F-scheme 
define p = p b b~  # include bb in the proton defintion
import model 2HDMtII_NLO-masslesbQuarks **or** simply import model 2HDM5F_NLO
generate p p > h2 > h3 Z [QCD] @0 # bb associated production @NLO 5F-scheme
output HToZATo2L2B_bbH_5FS 
```
2. ggH: gg fusion Loop induced process @ LO == [noborn=QCD]:
```
import model 2HDMtII_NLO   # "no q q~ > h2 contribution , it's pure top and bottom loop"
generate p p > h2 > h3 Z [QCD] @0
output HToZATo2L2B_ggH_loopinduced
```
> ## UFO model 2HDM_NLO:
```bash
import 2HDM_NLO
## gg fusion and qq annhilation aT Tree-level , HEFT
generate p p > h2 > h3 Z HG=1, h3 > b b~, z > l+ l- @0
## bb associated production @LO 4F-scheme
add process p p > h2 > h3 Z b b~ @1
output HToZATo2L2B_ggfusion_and_b-associated_PROD
```
## param_card.dat:
Please note that the automatic computation of the width is only valid in narrow-width approximation and at tree-level.
```bash
set param_card 25 width Auto
set param_card 35 width Auto
set param_card 36 width Auto
set param_card 37 width Auto
```
## run_card.dat: 
* ### [Matching and merging ?](http://hep.ucsb.edu/people/cag/Matching.pdf)
* ### [choice of asrwgtflavor ?](https://answers.launchpad.net/mg5amcnlo/+question/269595)
* ### maxjetflavor?  
If you set maxjetflavor on 4 then the cut on the b quark and the other jet are different.
For example for the pt cut, the b are cut following "ptb" variable while the other following "ptj" variable.

If you set maxjetflavor on 5 then the b quark and the other jet are cut in the same way.
In this case both are cut following "ptj" variable.

At leading order and without matching, you can use either one or the other.

When you use matching, the value is also used to know how many flavor should be include in the matching scheme.
In that case maxjetflavor on 5 makes sense only if the mass of the b-quark is set at zero.
## Useful Notes: 
- Check the [Link to OLD 2HDM cards](https://github.com/cms-sw/genproductions/tree/60013422c59c7c56c39441896f296cb371094777/bin/MadGraph5_aMCatNLO/cards/production/13TeV/higgs/HToZATo2L2B)
- Check the [Link to my 2HDM cards for full run2 Ulegacy]( https://github.com/kjaffel/ZAPrivateProduction/tree/master/PrivateProd_run2 )
- Be careful you need to keep an eye on discussion and report of known issues in centrally produced MC [here](https://twiki.cern.ch/twiki/bin/view/CMS/MCKnownIssues)!