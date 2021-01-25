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
