To run the statistical analysis:

Set the config file to read at the bottom of cardMaker.py  
Set the channels and values of lambda at the beginning of makeWS.sh  
Set the values of lambdas at the beginning of combineResults.sh, plotAsymptotic.C  

`python cardMaker.py -f <plotterOut> -d <nDim> -l <Lambda>`

By default the variable and selection used in the cardMaker are read from the analysis config file, but options to override them are available (better to keep in the config, though, so that we keep track of the changes) 

`./makeWS.sh`  
`./combineResults.sh` or `./combineResults.sh observed` (to run observed limit)  
`root -l plotAsymptotic.C`  