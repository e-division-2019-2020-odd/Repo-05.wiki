# SUBSYSTEM NAME :
### Sensing
# FABRICATION PLAN :
### The fabrication of this sub-system involves the usage of 1 IR sensor  5v input supply and all are integrated with arduino uno microcontroller.
# PROGRAM :

### #include<Adafruit_PWMServoDriver.h>

### #include<Wire.h>

### Adafruit_PWMServoDriver pwm=Adafruit_PWMServoDriver();

### #define MIN_PULSEWIDTH 650

### #define MAX_PULSEWIDTH 2350

### #define DEFAULT_PULSE_WIDTH 1500

### #define FREQUENCY 60

### int value;


### void setup() {
###   // put your setup code here, to run once:
### Serial.begin(9600);

### pinMode(2, INPUT);

### pwm.begin();

### pwm.setPWMFreq(FREQUENCY);

### }

### void loop() {
###   // put your main code here, to run repeatedly:
###  int detect = digitalRead(2);

### if(detect == HIGH
### ){
### pwm.setPWM(8,0,pulseWidth(90));
### delay(500);

### pwm.setPWM(10,0,pulseWidth(45));
### delay(500);

### pwm.setPWM(9,0,pulseWidth(90));
### delay(500);

### pwm.setPWM(11,0,pulseWidth(45));
### delay(500);

### //For moving backward

### pwm.setPWM(8,0,pulseWidth(45));
### delay(200);

### pwm.setPWM(10,0,pulseWidth(90));
### delay(500);

### pwm.setPWM(9,0,pulseWidth(45));
### delay(500);

### pwm.setPWM(11,0,pulseWidth(90));
### delay(500);
### }
### }
### else if(detect == LOW)
### {
###  
### pwm.setPWM(8,0,pulseWidth(0));
### delay(200);

### pwm.setPWM(10,0,pulseWidth(0));
### delay(500);

### pwm.setPWM(9,0,pulseWidth(0));
### delay(500);

### pwm.setPWM(11,0,pulseWidth(0));
### delay(500); 
### }

### int pulseWidth(int angle)
### {
###  int pulse_wide,analog_value;

###  pulse_wide=map(angle,0,180,MIN_PULSEWIDTH,MAX_PULSEWIDTH);

###  analog_value=int(float(pulse_wide)/1000000*FREQUENCY*4096);

###  return analog_value;
### }