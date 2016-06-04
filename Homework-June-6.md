# Light Seeking Robot:  

-1)  
-want to make motor turn in the direction with higher LDR reading  
-only turned in one direction  
-possible cause: one of LDR reading is at constant 0  
-two legs of the LDR are touching, causing power to by pass and therefore receive no reading  
   
-2)  
-want to have motor speed controlled by LDR reading, so if one side is much brighter than the other, the device will turn faster  
-worked, except with opposite result, the larger the difference in LDR reading, the slower the speed. 
-definitely a coding issue, maybe something 
-unresolved  

    `  
    const int enable1 = 6; 
    const int in1 = 4;
    const int in2 = 2;
    const int enable2 = 9;
    const int in3 = 12;
    const int in4 = 7;

    int speed1;
    int speed2;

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

      speed1=sensorValue0/sensorValue1;
      speed2=sensorValue1/sensorValue0;
  
      if (sensorValue0 > sensorValue1)
      {

       digitalWrite (in1, HIGH);
       digitalWrite (in2, LOW);

       if ( 1<speed1<2) 
       {
          analogWrite (enable1, 200*speed1);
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

