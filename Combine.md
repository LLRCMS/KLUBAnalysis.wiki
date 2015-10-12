To run the statistical analysis:

Set the channels, config file and values of lambda at the bottom of cardMaker.py  
Set the channels and values of lambda at the beginning of makeWS.sh  
Set the values of lambdas at the beginning of combineResults.sh, plotAsymptotic.C  

`python cardMaker.py -f <plotterOut> -d <nDim> -l <Lambda>`

`./makeWS.sh`  
`./combineResults.sh` or `./combineResults.sh observed` (to run observed limit)  
`root -l plotAsymptotic.C`  