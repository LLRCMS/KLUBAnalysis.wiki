# the todo list

## at LLR tuple level

 * add the MET filter
 * define the protocol for the candidates choice **Luca** (also to be implemented in the skimming)
 * implement the HLT info saving and matching **Luca**
 * run with SVFit as soon as the trigger is ready
 * run the sync with the tautau group (waiting for Olivier to be back and cross-check with him)

## in the skimming

 * define the new di-lepton pair sequence, code it in a function and put a choice flag in the skim cfg file
 * add the V2 of the HHKinFit (see this [thread](https://github.com/bvormwald/HHKinFit/issues/1#issuecomment-125538324) )

## in the analysis flow

 * implement and test a b-tagging BDT discriminant **Pietro**
 * check correlation of variables to verify which ones are not correlated to our MVAs, and we can safely cut upon **Roberto**
 * inspect 2D plots to choose the best 2D distribution to run a discriminant **Roberto, Pietro**
 * prepare the datacards tool and run the first limit **Giacomo**
