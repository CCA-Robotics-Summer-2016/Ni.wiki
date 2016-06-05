# Light Seeking Robot:  

-1)  
-want to make motor turn in the direction with higher LDR reading  
-only turned in one direction  
-possible cause: one of LDR reading is at constant 0  
-two legs of the LDR are touching, causing power to by pass and therefore receive no reading  
   
-2)  
-want to have motor speed controlled by LDR reading, so if one side is much brighter than the other, the device will turn faster  
-worked, except with opposite result, the larger the difference in LDR reading, the slower the speed. Also the modified speed should still be a constant number, but in this case the motor slows to complete stop. 
-definitely a coding issue, maybe caused by what falls outside of the if statement that controls speed (enable)?  
-tidied up code, seemed to work, but don't know why it's fixed.  
-Another possible cause: one LDR is receiving high initial reading, causing high initial speed, subsequent light condition change might result in motor slowing down. 

    `  
    const int enable1 = 6; 
    const int in1 = 4;
    const int in2 = 2;
    const int enable2 = 9;
    const int in3 = 12;
    const int in4 = 7;

    int speed1; // declare speed 1
    int speed2; // declare speed 2

    void setup()
    {
      pinMode (enable1, OUTPUT);
      pinMode (in1, OUTPUT); 
      pinMode (in2, OUTPUT);
      pinMode (enable2, OUTPUT);
      pinMode (in3, OUTPUT);
      pinMode (in4, OUTPUT);
      Serial.begin (9600);
    }

    void loop()
    {
      int sensorValue0 = analogRead (A0);
      delay(10);
      int sensorValue1 = analogRead (A1);
      delay(10);

      Serial.println (sensorValue0);
      Serial.println (sensorValue1);

      speed1=sensorValue0/sensorValue1; // used to modify motor speed1 according to LDR reading ratio
      speed2=sensorValue1/sensorValue0; // used to modify motor speed2 according to LDR reading ratio
  
      if (sensorValue0 > sensorValue1) 
      {

       digitalWrite (in1, HIGH);
       digitalWrite (in2, LOW);

       if ( 1<speed1<2) //give a limit, so the speed doesn't go too high
       {
          analogWrite (enable1, 200*speed1);  //set starting speed to be 200, if speed1=1, peak at 400
       }

       digitalWrite (in3, LOW);
       digitalWrite (in4, HIGH);

       if (1<speed1<2)
       {
          analogWrite (enable2, 200*speed1);
       }
      }

       else
      {
       digitalWrite (in1, LOW);
       digitalWrite (in2, HIGH);

       if (1<speed2<2)
       {
          analogWrite (enable1, 200*speed2);
       }

       digitalWrite (in3, HIGH);
       digitalWrite (in4, LOW);

       if (1<speed2<2)
       {
          analogWrite (enable2, 200*speed2);
       }
      }
    }`  

-After:
    `  
    const int enable1 = 6; 
    const int in1 = 4;
    const int in2 = 2;
    const int enable2 = 9;
    const int in3 = 12;
    const int in4 = 7;

    int speed1; // declare speed 1
    int speed2; // declare speed 2

    void setup()
    {
      pinMode (enable1, OUTPUT);
      pinMode (in1, OUTPUT); 
      pinMode (in2, OUTPUT);
      pinMode (enable2, OUTPUT);
      pinMode (in3, OUTPUT);
      pinMode (in4, OUTPUT);
      Serial.begin (9600);
    }

    void loop()
    {
      int sensorValue0 = analogRead (A0);
      delay(10);
      int sensorValue1 = analogRead (A1);
      delay(10);

      Serial.println (sensorValue0);
      Serial.println (sensorValue1);

      speed1=sensorValue0/sensorValue1; // used to modify motor speed1 according to LDR reading ratio
      speed2=sensorValue1/sensorValue0; // used to modify motor speed2 according to LDR reading ratio
  
      if (sensorValue0 > sensorValue1) 
      {
       if ( 1<speed1<4) 
       {
          analogWrite (enable1, 100*speed1); //modified initial speed to be 100, so now range is 100-400
          digitalWrite (in1, HIGH);
          digitalWrite (in2, LOW);
          analogWrite (enable2, 100*speed1);
          digitalWrite (in3, LOW);
          digitalWrite (in4, HIGH);
       }
      }
       else
      {
       if (1<speed2<4)
       {
          analogWrite (enable1, 100*speed2);
          digitalWrite (in1, LOW);
          digitalWrite (in2, HIGH);
          analogWrite (enable2, 100*speed2);
          digitalWrite (in3, HIGH);
          digitalWrite (in4, LOW);
       }
      }
    }`  

-General question:  
*does code order matter? (enable HIGH first, then in1,2 direction, or reverse will also work?)  


-3) https://www.youtube.com/watch?v=kJFc4JUYMCs  

# HC-SR04  
-1) what's the range of measurement? doesn't seem to be very reliable at long range. 

# Reading:  
-1) sensor: VCNL4010 Proximity/Light sensor, IR distance sensor includes cable (10cm-500cm)  

-2) Function:  
-for returntype = void, "This returntype specifies that our block of code will not return any value". can you give an example where it does return value to understand the difference.?  
-Can function be containers to be called else where in the code?  

-3)  thoughts and Interesting thing I learned:  
-thermocouple can withstand extreme temperature variation, so simplicity in design sometimes can accomplish a lot more than complicated electronics.  
-if white surface reflects more light, LDR can be used to follow a white line, if the adjacent color is black. (can be used to read grayscale gradient?). but ideal world has too much light variations, seems to work best in a controlled environment.  

-4)  stepper motor & servo:  
- you can be more exact in controlling degree or cycle of turning compared to regular motor  
- can you show an example of Serial.parseInt()? is it only taking 1 value from serial monitor?

#General Question:  
-1)  why some int is declared at the beginning, but some within void loop  
-2)  instead of single LDR, is there an integrated light sensing unit? (like 30 LDR bundled together with individual controls? or a light sensing surface with gradient reading capabilities?) 



