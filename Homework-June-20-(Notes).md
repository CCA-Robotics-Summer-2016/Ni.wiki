# Notes  
1) I want the servo to return to position 0 after sweep. I tried adding a myServo.write(0); at the end of both the function of sweepandmeasure and also within the loop(), however, all it does is sweep and measure and stop at 180 (or rather 176 degree in my case).  
then I opened a new window just to test the sweep, I did the same thing of adding a myServo.write(0); after and outside of the curly bracket of the for loop, and it worked. after servo reached 176 degrees it returned back to 0. I don't know why it won't work in the other one.  
  
    `void setup() {
      myServo.attach(9);
      for (int degree = 0; degree <= 176; degree++) {
        myServo.write(degree);
        delay(10);
      }
      delay(50);
      myServo.write(0);
    }`


After messing with the code, I found out for function sweepandmeasure, if the for loop is set up with condition of degree <= max desired degree, myServo.write(0) will not return servo to 0. However, if condition is degree < max desired degree, myServo.write(0) will return servo to 0.  However, it works for the test code regardless of equal signs.   
I don't know why.