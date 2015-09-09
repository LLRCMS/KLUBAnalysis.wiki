# The evolving status of the analysis etc etc

For each final state, the same cfg file is always used, so that always the same parameters are sourced consistently by all the codes.

## the rough QCD bkg estimate

 * assume 1.06 from SS to OS
 * no iso relaxing in shapes

    `evalQCD.exe config/analysis_TauTau.cfg runs`

    `evalQCD.exe config/analysis_ETau.cfg runs`

    `evalQCD.exe config/analysis_MuTau.cfg runs`

## the first tests of QCD shape improvement

 * assume 1.06 from SS to OS

   `lookAtQCD.exe config/lookAtQCD.cfg OK for TauTau`