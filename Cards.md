
#proc_card.dat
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
import model 2HDMtII_NLO-masslesbQuarks
generate process p p > h2 > h3 Z [QCD] @0 # bb associated production @NLO 5F-scheme

  ## gg fusion Loopinduced == LO == [noborn=QCD]
import model 2HDMtII_NLO
generate p p > h2 > h3 Z [QCD] @0

```

- The default number of unweighted events requested in aMC@NLO is nevents = 1E4.
- Normally for the event generation the number of requested unweighted events was increased to nevents = 1E5.
- When a fixed renormalization and factorisation scale was used, normally the renormalization and factorisation scale factor was set to muR_ref_fixed = muF1_ref_fixed = muF2_ref_fixed = 235 GeV.