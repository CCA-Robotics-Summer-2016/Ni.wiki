#Prject See  
## 1)  
it seems when distance sensor measure fall out of range (set to be <0 or >200 and return -1), it takes longer for servo to return to 0, which I think means there is a lot more calculation in between functions. This delay is not good for continuous distance monitor, will try use a 0 instead of -1 to test. 

Also during the calculation, sometimes I get negative numbers, I suspect this has something to do with the -1, since it's actually used in the calculation.  (or maybe not, all calculation involves -1 is addition, unless there is a very small number which may return negative if add enough of -1s)

may need to reconsider using a log for flattening numbers  

## 2)  
had trouble bring data from arduino to processing:  
attempt#1: only print whatever value that need to go into processing in arduino  
attempt#2: make one sweep / measure readings (with how ever many chuncks of division) as one line, each separate by ,  
attempt#3: import data in processing by using a split(string, ',') to auto create an array from each line of number  
attempt#4: printed the imported value, discovered a NaN at the end of each line.  
attempt#5: suspected that the additional value of NaN came from arduino code. But arduino serial monitor reads correct # of measurements. Found out in arduino a , separated last value as well, which mean a blank space is also imported, resulting in a NaN.    
attempt#6: manually added another print value of 0 at the end of last ",". Everything works in processing now!  

## 3)  
things to watch out:  
when testing the graph, the input direction is reversed.  
Then found out:   
the starting position of the servo at 0 degree is at the right hand side.   
the starting position of the graph when looking forward is at left hand side.  
the imported array need to be reversed. 