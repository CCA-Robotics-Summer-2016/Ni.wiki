#What this is:  
-A floor lamp that remains off when ambient light is sufficient and when there is no one around. When room gets dark AND when someone is present the lamp is opened and lit up whose degree of opening and intensity / color of light is proportional to how close someone is to use it. When this person leaves the vicinity, the lamp automatically shuts off.  

-![](http://i.imgur.com/iP7mqpE.jpg)

-![](http://i.imgur.com/PW9KPbu.jpg)

-![](http://i.imgur.com/K5jWBdN.jpg)

-![](http://i.imgur.com/JELNOT5.jpg)

-![](http://i.imgur.com/3g6hypA.jpg)

#Concern:  
-1) HC SR04 has a view scope of 15 degrees, to cover 360, will need 24 of them, Arduino does not have that many pins. Is there such a thing as a "sensor band" that can monitor 360 degrees? and report distance back at a selected degree interval? Or would I2C work?  

#Thoughts:  
-Use lots of Delays to slow down for debug


#Code  
- work in progress  
    
`    /*
    Project Light
    Goal:-A floor lamp that remains off when ambient light is sufficient and when there is no one around.
    When room gets dark AND when someone is present the lamp is opened and lit up whose degree of opening
    and intensity / color of light is proportional to how close someone is to use it. When this person
    leaves the vicinity, the lamp automatically shuts off.
    */

    const int enable1 = 5;//sets motor spin speed
    const int in1 = 4;//control direction of spin
    const int in2 = 2;//control direction of spin

    const int trig = 13;//SR04 trigger pin for all 4 sensors
    const int echo1 = 6;//SR04 receiver pin for sensor #1
    const int echo2 = 9;//SR04 receiver pin for sensor #2
    const int echo3 = 10;//SR04 receiver pin for sensor #3
    const int echo4 = 11;//SR04 receiver pin for sensor #4

    const int led = 3; //control dimming of LED strips

    //below are function to be used in the loop

    long getDistance() {
    long duration, distance;

    digitalWrite(trig, LOW);
    delayMicroseconds(2);
    digitalWrite(trig, HIGH);
    delayMicroseconds(10);
    digitalWrite(trig, LOW);
    duration = pulseIn(echo, HIGH);
    distance = (duration / 2) / 29.1;
    Serial.print(distance);
    Serial.println("cm");
    return distance;
    }

    void turnLeft (int timeDelay) {
    analogWrite (enable1, 200);
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
    delay (timeDelay);
    analogWrite (enable1, 0);
    delay (1000);
    }

    void turnRight (int timeDelay) {
    analogWrite (enable1, 200);
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
    delay (timeDelay);
    analogWrite (enable1, 0);
    delay (1000);
    }


    //end of function declaration

    void setup() {
      pinMode (enable1, OUTPUT);
      pinMode (in1, OUTPUT);
      pinMode (in2, OUTPUT);
      pinMode (trig, OUTPUT);
      pinMode (echo1, INPUT);
      pinMode (echo2, INPUT);
      pinMode (echo3, INPUT);
      pinMode (echo4, INPUT);
      pinMode (led, OUTPUT);
      Serial.begin (9600);
    }

    void loop() {


    }
`