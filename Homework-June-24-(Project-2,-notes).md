#Prject See  
-it seems when distance sensor measure fall out of range (set to be <0 or >200 and return -1), it takes longer for servo to return to 0, which I think means there is a lot more calculation in between functions. This delay is not good for continuous distance monitor, will try use a 0 instead of -1 to test. 

Also during the calculation, sometimes I get negative numbers, I suspect this has something to do with the -1, since it's actually used in the calculation.  

may need to reconsider using a log for flattening numbers