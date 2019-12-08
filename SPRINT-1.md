# SPRINT 1
## SUBSYSTEM NAME : 
###  Walking.
## FABRICATION PLAN : 
### The fabrication of this sub-system involves the usage of 12 SERVO MOTORS Legs are done by 3D PRINTING and chassis is done by LASER CUTTING 5v input supply and all are integrated with arduino mega microcontroller. 
## PROGRAM : 
###  #include<Adafruit_PWMServoDriver.h>

### #include<Wire.h>

###  #Adafruit_PWMServoDriver pwm=Adafruit_PWMServoDriver();

###  #define MIN_PULSEWIDTH 650

###  #define MAX_PULSEWIDTH 2350

###  #define DEFAULT_PULSE_WIDTH 1500

###  #define FREQUENCY 60


###  void setup() {
###    // put your setup code here, to run once:
###  pwm.begin();

###  pwm.setPWMFreq(FREQUENCY);
###  }

###  void loop() {
###    // put your main code here, to run repeatedly:

###  pwm.setPWM(8,0,pulseWidth(70));
###  delay(200);

###  pwm.setPWM(10,0,pulseWidth(90));
###  delay(200);

###  pwm.setPWM(9,0,pulseWidth(90));
###  delay(200);

###  pwm.setPWM(11,0,pulseWidth(90));
###  delay(200);

###  //For moving backward

###  pwm.setPWM(8,0,pulseWidth(30));
###  delay(200);
###  pwm.setPWM(10,0,pulseWidth(30));
###  delay(200);
###  pwm.setPWM(9,0,pulseWidth(30));
###  delay(200);

###  pwm.setPWM(11,0,pulseWidth(30));
### delay(200);
###  }


###  int pulseWidth(int angle)
###  {
###   int pulse_wide,analog_value;

###   pulse_wide=map(angle,0,180,MIN_PULSEWIDTH,MAX_PULSEWIDTH);

###   analog_value=int(float(pulse_wide)/1000000*FREQUENCY*4096);

###   return analog_value;
###  }

## video 
https://youtu.be/3_8O6fXoLCw

## BUILT SUBSYSTEM IMAGE : 
![](https://github.com/e-division-2019-2020-odd/Repo-05/blob/master/IMG-20191206-WA0010.jpg)
![](https://github.com/e-division-2019-2020-odd/Repo-05/blob/master/IMG-20191206-WA0011.jpg)
![](https://github.com/e-division-2019-2020-odd/Repo-05/blob/master/VID-20191205-WA0001.mp4)

