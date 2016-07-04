# Project See  
This is a 2-week long independent project aimed to provide a quick way to help a blind person detect objects in front or to help miners / workers to better navigate through complete dark environments by using a series of buzzers. The first prototype model is made of an ultrasonic distance sensor paired with a servo mounted on a hard hat with a budget under $100. The sensor measures distances to nearby objects in an 180 degree sweep. The measurements are averaged and divided into 10 sectors (18 degrees / sector), the numbers are then calibrated and used as power inputs for 10 corresponding buzzers attached to the inside of a sports armband. The device is controlled by an Arduino Mega powered by a 9V battery, the outputs are simultaneously graphed in processing for visualization. 

The most difficult problem in this project was pairing arduino with processing. it was done by examining codes block by block, to keep running tests to find the correct path. for example, print results in arduino, then print import readings in processing to compare. when discovered discrepancy, I realized the space after comma in arduino serial monitor was imported as a Null value in processing.   

it was a also a good opportunity to test hardware / software skills and work out the product itself before going into the peripheral designs. (ie aesthetics)  

![](http://i.imgur.com/xAh7WD3.jpg)
![](http://i.imgur.com/mNTX168.jpg)



