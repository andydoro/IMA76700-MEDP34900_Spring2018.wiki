# Original Proposal:
For my final project I would like to create an interactive robot car that can either be controlled by the user or control itself by sensing ostbstacles. It will also have an LCD screen displaying it's name and will utilize several components in the Arduino kit such as (servos,Ultrasonic Sensors,and a wifi module. The robot/car is meant to attract individuals from all age groups but more importantly it is meant to provide a way to entertain people who have some spare time on their hands when the weather is warm and need something to do. I could see this device being used on a summer day when a family is having a BBQ and the kids want something to do. The robot/car would also function well at parks(maybe at a picnic) and in open areas. It would also be a perfect gift for birthdays and holidays for kids. I believe it will attract people because a lot of young kids like cars and like something tangible that they can control. A toy car is fun but a toy car that you can drive or that drives itself is a better expierence. Furthermore, even adults and teenagers can play around with the device and have some fun with their kid/siblings.

## Updates:
**What is it?:** An Arduino based car/robot called "The Vroom Vroom Cassanova Mobil "

**What does it do?:** Allows user to drive and control the direction in which it moves/Senses obstacles and moves by-itself by going around the obstacles 

**How do you use it & How does it work?:** The robot/car will be controlled by a remote or by using the ultrasonic sensor.


**Who is your target audience?:** Any age group, mainly young kids-teenagers. Adults can also use it if they want to.

**Where is this meant to be seen?:** Maybe a game store, Amazon, Toys'r Us. It is meant to be used outside on a sunny day or at a park.

**Why are you interested in it?:** I have a passion for cars as well as remember how I felt when my uncle bought me my first remote controlled car. It was the best thing at the time and I spent a lot of time outdoors playing with the car. Perhaps this will help kids to spend less time indoors and more time outdoors.

**Why will other people be interested in it?:** I believe there are people who also share my interest. Also, a lot of people have kids and when they have family events or parties they need something for their kids to do. This would be perfect for that. Lastly, I believe more parents want their kids to spend a bit more time outdoors and less indoors watching television. This would aid in that desire/goal.

## Project Plan

**Weekly timeline with specific measurable goals:**

**Week 1:** Rethink project and any additions/subtractions

**Week 2:** Obtain materials and start working on code

**Week 3:** Obtain help on code online/in person.

**Week 4:** Put it all together/workout flaws.



**List of supplies:**

1)M3*30 Screws

2)M3*6 Screws

3)M3*6*4 Screws

4)M3*6 Socket Screws

5)M2*10 Screws

6)M3 Nuts

7)M2 Nuts

8)Holder for HC SR04 Sensor

9)4 Pieces Of Fasteners/Supporters To Hold Up Wheels Of Motors

10)Car Chassis/Frame

11)A Universal Wheel

12)A Micro Servo Motor

13)A Battery Box

14)A HC-05 Module

15)A Remote Controller

16)L293D Motor Drive Expansion Board

17)Two Arduino Uno R3

18)Cables

19)HC-SR04 Ultrasonic Sensor Module

20)Two Geared Motors(1:48)

21)Two 65mm Tire Whels

22)LCD Screen

23)Wires

24)Usb cable

25)Soldering Gun

26)Game case(to cover wires/board/uno board)

27)Screwdriver Set

28)Double A batteries

29)9V Battery

30)Female To Male Dupont Wires

31)USB Cable For Your Arduino/s

(All parts can be found online on Amazon)

### Project Work Pictures

![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160215.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160210%20(1).jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/1.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/2.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/3.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/4.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/5.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/6.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/7.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/8.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160315.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160247.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160302.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160310.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160241.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180516_160359.jpg)
<br>
## **(Fritzing Diagram)**

![](https://github.com/geetram/Midterm-Pics/blob/master/diagram1.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram2.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram3.JPG)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram3.JPG)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram4.JPG)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram5.JPG)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram6.JPG)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram7.JPG)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram8.JPG)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/diagram9.JPG)

_**-Code**_
<br>
[Video of V1](https://www.youtube.com/watch?v=nwu3NNyqOF4)
<br>
[Video of V2](https://www.youtube.com/watch?v=MK0iLDnDKy4)
```C++


VERSION 1
#include <UCMotor.h>
#include <Servo.h>
typedef struct MeModule
{
  int device;
  int port;
  int slot;
  int pin;
  int index;
  float values[3];
} MeModule;
union {
  byte byteVal[4];
  float floatVal;
  long longVal;
} val;

union {
  byte byteVal[8];
  double doubleVal;
} valDouble;

union {
  byte byteVal[2];
  short shortVal;
} valShort;


String mVersion = "0d.01.105";
boolean isAvailable = false;
boolean isBluetooth = false;

int len = 52;
char buffer[52];
char bufferBt[52];
byte index = 0;
byte dataLen;
boolean isStart = true;
char serialRead;
// define the device ID
#define ROBOTCAR 54
#define ULTRASONIC_SENSOR 55
#define SERVO 56

#define GET 1
#define RUN 2
#define RESET 4
#define START 5
unsigned char prevc = 0;
double lastTime = 0.0;
double currentTime = 0.0;
uint8_t keyPressed = 0;
uint8_t command_index = 0;

bool isSmartMode  = true;
unsigned int S;
unsigned int Sleft;
unsigned int Sright;

#define TURN_DIST 40

#define TRIG_PIN A2
#define ECHO_PIN A3
#define SERVO_PIN 10

UC_DCMotor leftMotor1(3, MOTOR34_64KHZ);
UC_DCMotor rightMotor1(4, MOTOR34_64KHZ);
Servo neckControllerServoMotor;
void setup() {
  pinMode(ECHO_PIN, INPUT); //Set the connection pin output mode Echo pin
  pinMode(TRIG_PIN, OUTPUT);//Set the connection pin output mode trog pin
  neckControllerServoMotor.attach(SERVO_PIN);
  neckControllerServoMotor.write(90);
  delay(100);
  Serial.begin(115200);
  Serial.print("Version: ");
  Serial.println(mVersion);
}
void loop() {
  currentTime = millis() / 1000.0 - lastTime;
  readSerial();
  if (isAvailable) {
    unsigned char c = serialRead & 0xff;
    if (c == 0x55 && isStart == false) {
      if (prevc == 0xff) {
        index = 1;
        isStart = true;
      }
    } else {
      prevc = c;
      if (isStart) {
        if (index == 2) {
          dataLen = c;
        } else if (index > 2) {
          dataLen--;
        }
        writeBuffer(index, c);
      }
    }
    index++;
    if (index > 51) {
      index = 0;
      isStart = false;
    }
    if (isStart && dataLen == 0 && index > 3) {
      isStart = false;
      parseData();
      index = 0;
    }else if (!isStart) {
      if (serialRead >= 1 && serialRead <= 5) { //0x01->forward  0x02->backward  0x03->left  0x04-> right  0x05->stop
        leftMotor1.run(serialRead); rightMotor1.run(serialRead);
        leftMotor1.setSpeed(200);
        rightMotor1.setSpeed(200);
      }
      if (serialRead == 0x06) { //automatic obstacle avoidance
        neckControllerServoMotor.attach(SERVO_PIN);
        neckControllerServoMotor.write(90);
        isSmartMode = true;
      }
    }
  }
  if (isSmartMode) {
    neckControllerServoMotor.write(90);
    S = readPing();
    if (S <= TURN_DIST ) {
      turn();
    } else if (S > TURN_DIST) {
      leftMotor1.run(1); rightMotor1.run(1);//1-> forward
      leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
    }
  }

}
unsigned char readBuffer(int index) {
  return isBluetooth ? bufferBt[index] : buffer[index];
}
void writeBuffer(int index, unsigned char c) {
  if (isBluetooth) {
    bufferBt[index] = c;
  } else {
    buffer[index] = c;
  }
}
void writeHead() {
  writeSerial(0xff);
  writeSerial(0x55);
}
void writeEnd() {
  Serial.println();
#if defined(__AVR_ATmega32U4__)
  Serial1.println();
#endif
}
void writeSerial(unsigned char c) {
  Serial.write(c);
#if defined(__AVR_ATmega32U4__)
  Serial1.write(c);
#endif
}
void readSerial() {
  isAvailable = false;
  if (Serial.available() > 0) {
    isAvailable = true;
    isBluetooth = false;
    serialRead = Serial.read();
  }
}
void parseData() {
  isStart = false;
  int idx = readBuffer(3);
  command_index = (uint8_t)idx;
  int action = readBuffer(4);
  int device = readBuffer(5);
  switch (action) {
    case GET: {
        writeHead();
        writeSerial(idx);
        readSensor(device);
        writeEnd();
      }
      break;
    case RUN: {
        runModule(device);
        callOK();
      }
      break;
    case RESET: {
        //reset
        leftMotor1.run(5);leftMotor1.setSpeed(0);
        rightMotor1.run(5);rightMotor1.setSpeed(0);     
        neckControllerServoMotor.write(90);
        delay(100);
      }
      break;
    case START: {
        //start
        callOK();
      }
      break;
  }
}
void callOK() {
  writeSerial(0xff);
  writeSerial(0x55);
  writeEnd();
}
void sendByte(char c) {
  writeSerial(1);
  writeSerial(c);
}
void sendString(String s) {
  int l = s.length();
  writeSerial(4);
  writeSerial(l);
  for (int i = 0; i < l; i++) {
    writeSerial(s.charAt(i));
  }
}
void sendFloat(float value) {
  writeSerial(0x2);
  val.floatVal = value;
  writeSerial(val.byteVal[0]);
  writeSerial(val.byteVal[1]);
  writeSerial(val.byteVal[2]);
  writeSerial(val.byteVal[3]);
}
void sendShort(double value) {
  writeSerial(3);
  valShort.shortVal = value;
  writeSerial(valShort.byteVal[0]);
  writeSerial(valShort.byteVal[1]);
}
void sendDouble(double value) {
  writeSerial(2);
  valDouble.doubleVal = value;
  writeSerial(valDouble.byteVal[0]);
  writeSerial(valDouble.byteVal[1]);
  writeSerial(valDouble.byteVal[2]);
  writeSerial(valDouble.byteVal[3]);
}
short readShort(int idx) {
  valShort.byteVal[0] = readBuffer(idx);
  valShort.byteVal[1] = readBuffer(idx + 1);
  return valShort.shortVal;
}
float readFloat(int idx) {
  val.byteVal[0] = readBuffer(idx);
  val.byteVal[1] = readBuffer(idx + 1);
  val.byteVal[2] = readBuffer(idx + 2);
  val.byteVal[3] = readBuffer(idx + 3);
  return val.floatVal;
}
long readLong(int idx) {
  val.byteVal[0] = readBuffer(idx);
  val.byteVal[1] = readBuffer(idx + 1);
  val.byteVal[2] = readBuffer(idx + 2);
  val.byteVal[3] = readBuffer(idx + 3);
  return val.longVal;
}
int readPing()
{
  // establish variables for duration of the ping,
  // and the distance result in inches and centimeters:
  long duration, cm;
  // The PING))) is triggered by a HIGH pulse of 2 or more microseconds.
  // Give a short LOW pulse beforehand to ensure a clean HIGH pulse:
  pinMode(TRIG_PIN, OUTPUT);
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(5);
  digitalWrite(TRIG_PIN, LOW);
  pinMode(ECHO_PIN, INPUT);
  duration = pulseIn(ECHO_PIN, HIGH);
  // convert the time into a distance
  cm = duration / 29 / 2;;
  return cm ;
}

void turn() {
  leftMotor1.run(5); rightMotor1.run(5);//5-> stop
  leftMotor1.setSpeed(0); rightMotor1.setSpeed(0);
  neckControllerServoMotor.write(150);
  delay(500);
  S = readPing();
  Sleft = S;
  neckControllerServoMotor.write(90);
  delay(500);
  neckControllerServoMotor.write(30);
  delay(500);
  S = readPing();
  Sright = S;
  neckControllerServoMotor.write(90);
  delay(500);
  if (Sleft <= TURN_DIST && Sright <= TURN_DIST) {
    leftMotor1.run(2); rightMotor1.run(2);//2-> backward
    leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
    delay(500);
    int x = random(1);
    if (x = 0) {
      leftMotor1.run(4); rightMotor1.run(4);//4-> right
      leftMotor1.setSpeed(200); rightMotor1.setSpeed(0);
    }
    else {
      leftMotor1.run(4); rightMotor1.run(4);//3-> left
      leftMotor1.setSpeed(0); rightMotor1.setSpeed(0);
    }
  } else {
    if (Sleft >= Sright) {
      leftMotor1.run(4); rightMotor1.run(4);//3-> left
      leftMotor1.setSpeed(0); rightMotor1.setSpeed(0);
    } else {
      leftMotor1.run(4); rightMotor1.run(4);//4-> right
      leftMotor1.setSpeed(200); rightMotor1.setSpeed(0);
    }
  }
}
void runModule(int device) {
  //0xff 0x55 0x6 0x0 0x1 0xa 0x9 0x0 0x0 0xa
  int port = readBuffer(6);
  int pin = port;
  switch (device) {
    case SERVO: {
        int angle = readBuffer(6);
        if (angle >= 0 && angle <= 180)
        {
          neckControllerServoMotor.attach(SERVO_PIN);
          neckControllerServoMotor.write(angle);
        }
      }
      break;
    case ROBOTCAR: {
        int directionMode = readBuffer(6);
        int motorSpeed = readBuffer(8);
        leftMotor1.run(directionMode);
        rightMotor1.run(directionMode);
        leftMotor1.setSpeed(motorSpeed);
        rightMotor1.setSpeed(motorSpeed);
      }
      break;
  }
}

void readSensor(int device) {
  float value = 0.0;
  int port, slot, pin;
  port = readBuffer(6);
  pin = port;
  switch (device) {
    case ULTRASONIC_SENSOR: {
        value = readPing();
        sendFloat(value);
      }
      break;
  }
}











VERSION 2
#include <UCMotor.h>
#include <Servo.h>
#include "UCNEC.h"
typedef struct MeModule
{
  int device;
  int port;
  int slot;
  int pin;
  int index;
  float values[3];
} MeModule;
union {
  byte byteVal[4];
  float floatVal;
  long longVal;
} val;

union {
  byte byteVal[8];
  double doubleVal;
} valDouble;

union {
  byte byteVal[2];
  short shortVal;
} valShort;


String mVersion = "0d.01.105";
boolean isAvailable = false;
boolean isBluetooth = false;

int len = 52;
char buffer[52];
char bufferBt[52];
byte index = 0;
byte dataLen;
boolean isStart = false;
char serialRead;
// define the device ID
#define ROBOTCAR 54
#define ULTRASONIC_SENSOR 55
#define SERVO 56

#define GET 1
#define RUN 2
#define RESET 4
#define START 5
unsigned char prevc = 0;
double lastTime = 0.0;
double currentTime = 0.0;
uint8_t keyPressed = 0;
uint8_t command_index = 0;

bool isSmartMode  = false;
unsigned int S;
unsigned int Sleft;
unsigned int Sright;

uint32_t irValue = 0;

#define TURN_DIST 40

#define TRIG_PIN A2
#define ECHO_PIN A3
#define SERVO_PIN 10

UC_DCMotor leftMotor1(3, MOTOR34_64KHZ);
UC_DCMotor rightMotor1(4, MOTOR34_64KHZ);

Servo neckControllerServoMotor;
UCNEC myIR(2);
void setup() {
  pinMode(ECHO_PIN, INPUT); //Set the connection pin output mode Echo pin
  pinMode(TRIG_PIN, OUTPUT);//Set the connection pin output mode trog pin
  neckControllerServoMotor.attach(SERVO_PIN);
  neckControllerServoMotor.write(90);
  delay(2000);
  neckControllerServoMotor.detach();
  delay(100);
  myIR.begin();
  Serial.begin(115200);
  Serial.print("Version: ");
  Serial.println(mVersion);
}
void loop() {
  currentTime = millis() / 1000.0 - lastTime;
  readSerial();
  if (isAvailable) {
    unsigned char c = serialRead & 0xff;
    if (c == 0x55 && isStart == false) {
      if (prevc == 0xff) {
        index = 1;
        isStart = true;
      }
    } else {
      prevc = c;
      if (isStart) {
        if (index == 2) {
          dataLen = c;
        } else if (index > 2) {
          dataLen--;
        }
        writeBuffer(index, c);
      }
    }
    index++;
    if (index > 51) {
      index = 0;
      isStart = false;
    }
    if (isStart && dataLen == 0 && index > 3) {
      isStart = false;
      parseData();
      index = 0;
    }else if (!isStart) {
      if (serialRead >= 1 && serialRead <= 5) { //0x01->forward  0x02->backward  0x03->left  0x04-> right  0x05->stop
        leftMotor1.run(serialRead); rightMotor1.run(serialRead);
        leftMotor1.setSpeed(200);
        rightMotor1.setSpeed(200);
        neckControllerServoMotor.detach();
        delay(100);
        isSmartMode = false;
        myIR.begin();
      }
      if (serialRead == 0x06) { //automatic obstacle avoidance
        neckControllerServoMotor.attach(SERVO_PIN);
        neckControllerServoMotor.write(90);
        isSmartMode = true;
      }
    }
  }
  if (isSmartMode) {
    neckControllerServoMotor.write(90);
    S = readPing();
    if (S <= TURN_DIST ) {
      turn();
    } else if (S > TURN_DIST) {
      leftMotor1.run(1); rightMotor1.run(1);//1-> forward
      leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
    }
  }

}
unsigned char readBuffer(int index) {
  return isBluetooth ? bufferBt[index] : buffer[index];
}
void writeBuffer(int index, unsigned char c) {
  if (isBluetooth) {
    bufferBt[index] = c;
  } else {
    buffer[index] = c;
  }
}
void writeHead() {
  writeSerial(0xff);
  writeSerial(0x55);
}
void writeEnd() {
  Serial.println();
#if defined(__AVR_ATmega32U4__)
  Serial1.println();
#endif
}
void writeSerial(unsigned char c) {
  Serial.write(c);
#if defined(__AVR_ATmega32U4__)
  Serial1.write(c);
#endif
}
void readSerial() {
  isAvailable = false;
  if (Serial.available() > 0) {
    isAvailable = true;
    isBluetooth = false;
    serialRead = Serial.read();
  }
  while (myIR.available())
  {
    irValue =  myIR.read();
  }
  if (irValue == 0xFF46B9)  //forward
  {
    irValue = 0;
    leftMotor1.run(1); rightMotor1.run(1);//1-> forward
    leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
  } else if (irValue == 0xFF15EA) { //backward
    irValue = 0;
    leftMotor1.run(2); rightMotor1.run(2);//2-> backward
    leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
  } else if (irValue == 0xFF44BB) { // left
    irValue = 0;
    leftMotor1.run(3); rightMotor1.run(3);//3-> left
    leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
  } else if (irValue == 0xFF43BC) { //right
    irValue = 0;
    leftMotor1.run(4); rightMotor1.run(4);//4-> right
    leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
  } else if (irValue == 0xFF40BF) {  //stop
    irValue = 0;
    leftMotor1.run(5); rightMotor1.run(5);//5-> stop
    leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
  }
}
void parseData() {
  isStart = false;
  int idx = readBuffer(3);
  command_index = (uint8_t)idx;
  int action = readBuffer(4);
  int device = readBuffer(5);
  switch (action) {
    case GET: {
        writeHead();
        writeSerial(idx);
        readSensor(device);
        writeEnd();
      }
      break;
    case RUN: {
        runModule(device);
        callOK();
      }
      break;
    case RESET: {
        //reset
        leftMotor1.run(5);rightMotor1.run(5);
        leftMotor1.setSpeed(0); rightMotor1.setSpeed(0);
        neckControllerServoMotor.write(90);
        delay(100);
        neckControllerServoMotor.detach();
        delay(100);
        isSmartMode = false;
        myIR.begin();
        callOK();
      }
      break;
    case START: {
        //start
        callOK();
      }
      break;
  }
}
void callOK() {
  writeSerial(0xff);
  writeSerial(0x55);
  writeEnd();
}
void sendByte(char c) {
  writeSerial(1);
  writeSerial(c);
}
void sendString(String s) {
  int l = s.length();
  writeSerial(4);
  writeSerial(l);
  for (int i = 0; i < l; i++) {
    writeSerial(s.charAt(i));
  }
}
void sendFloat(float value) {
  writeSerial(0x2);
  val.floatVal = value;
  writeSerial(val.byteVal[0]);
  writeSerial(val.byteVal[1]);
  writeSerial(val.byteVal[2]);
  writeSerial(val.byteVal[3]);
}
void sendShort(double value) {
  writeSerial(3);
  valShort.shortVal = value;
  writeSerial(valShort.byteVal[0]);
  writeSerial(valShort.byteVal[1]);
}
void sendDouble(double value) {
  writeSerial(2);
  valDouble.doubleVal = value;
  writeSerial(valDouble.byteVal[0]);
  writeSerial(valDouble.byteVal[1]);
  writeSerial(valDouble.byteVal[2]);
  writeSerial(valDouble.byteVal[3]);
}
short readShort(int idx) {
  valShort.byteVal[0] = readBuffer(idx);
  valShort.byteVal[1] = readBuffer(idx + 1);
  return valShort.shortVal;
}
float readFloat(int idx) {
  val.byteVal[0] = readBuffer(idx);
  val.byteVal[1] = readBuffer(idx + 1);
  val.byteVal[2] = readBuffer(idx + 2);
  val.byteVal[3] = readBuffer(idx + 3);
  return val.floatVal;
}
long readLong(int idx) {
  val.byteVal[0] = readBuffer(idx);
  val.byteVal[1] = readBuffer(idx + 1);
  val.byteVal[2] = readBuffer(idx + 2);
  val.byteVal[3] = readBuffer(idx + 3);
  return val.longVal;
}
int readPing()
{
  // establish variables for duration of the ping,
  // and the distance result in inches and centimeters:
  long duration, cm;
  // The PING))) is triggered by a HIGH pulse of 2 or more microseconds.
  // Give a short LOW pulse beforehand to ensure a clean HIGH pulse:
  pinMode(TRIG_PIN, OUTPUT);
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(5);
  digitalWrite(TRIG_PIN, LOW);
  pinMode(ECHO_PIN, INPUT);
  duration = pulseIn(ECHO_PIN, HIGH);
  // convert the time into a distance
  cm = duration / 29 / 2;;
  return cm ;
}

void turn() {
  leftMotor1.run(5); rightMotor1.run(5);//5-> stop
  leftMotor1.setSpeed(0); rightMotor1.setSpeed(0);
  neckControllerServoMotor.write(150);
  delay(500);
  S = readPing();
  Sleft = S;
  neckControllerServoMotor.write(90);
  delay(500);
  neckControllerServoMotor.write(30);
  delay(500);
  S = readPing();
  Sright = S;
  neckControllerServoMotor.write(90);
  delay(500);
  if (Sleft <= TURN_DIST && Sright <= TURN_DIST) {
    leftMotor1.run(2); rightMotor1.run(2);//2-> backward
    leftMotor1.setSpeed(200); rightMotor1.setSpeed(200);
    delay(500);
    int x = random(1);
    if (x = 0) {
      leftMotor1.run(4); rightMotor1.run(4);//4-> right
      leftMotor1.setSpeed(200); rightMotor1.setSpeed(0);
    }
    else {
      leftMotor1.run(4); rightMotor1.run(4);//3-> left
      leftMotor1.setSpeed(0); rightMotor1.setSpeed(0);
    }
  } else {
    if (Sleft >= Sright) {
      leftMotor1.run(4); rightMotor1.run(4);//3-> left
      leftMotor1.setSpeed(0); rightMotor1.setSpeed(0);
    } else {
      leftMotor1.run(4); rightMotor1.run(4);//4-> right
      leftMotor1.setSpeed(200); rightMotor1.setSpeed(0);
    }
  }
}
void runModule(int device) {
  //0xff 0x55 0x6 0x0 0x1 0xa 0x9 0x0 0x0 0xa
  int port = readBuffer(6);
  int pin = port;
  switch (device) {
    case SERVO: {
        int angle = readBuffer(6);
        if (angle >= 0 && angle <= 180)
        {
          neckControllerServoMotor.attach(SERVO_PIN);
          neckControllerServoMotor.write(angle);
        }
      }
      break;
    case ROBOTCAR: {
        int directionMode = readBuffer(6);
        int motorSpeed = readBuffer(8);
        leftMotor1.run(directionMode);   rightMotor1.run(directionMode);
        leftMotor1.setSpeed(motorSpeed); rightMotor1.setSpeed(motorSpeed);
      }
      break;
  }
}

void readSensor(int device) {
  float value = 0.0;
  int port, slot, pin;
  port = readBuffer(6);
  pin = port;
  switch (device) {
    case ULTRASONIC_SENSOR: {
        value = readPing();
        sendFloat(value);
      }
      break;
  }
}






LCD SCREEN
* LCD pins- Arduino pins
 vss-gnd
 vdd-5v
 vo-6
 rs-12
 rw-gnd
 e-11
 d4-5
 d5-4
 d6-3
 d7-2
 A-5v
 K-gnd

#include <LiquidCrystal.h> 
int Contrast=75;
 LiquidCrystal lcd(12, 11, 5, 4, 3, 2);  

 void setup()
 {
    analogWrite(6,Contrast);
     lcd.begin(16, 2);
  } 
     void loop()
 { 
     lcd.setCursor(0, 0);
     lcd.print("THE VROOM VROOM");
   
    lcd.setCursor(0, 1);
     lcd.print("Cassanova Mobil");
 }
```

## Feedback

Overall, I started off roughly with my project. My initial concept was to create an Arduino based touchscreen game but I had a lot of problems with that. I attempted to troubleshoot the problems with my professor and friend but discovered that my screen operated slightly differently than others. While my code would work on my friend's screen, it would not work on mine. I then wanted to move on to something that would involve motion and potentially a camera. It was then that I remembered watching home alone 3, where the kid who was left alone at home had a controlled toy car. In the car he had a camera that also allowed him to see where he was driving even though he was a far distance away from the car. This urged me with the idea to create a robot like car that would use some sort of sensor to detect obstacles  or aid in controlling its movement. I found robot car parts online on Amazon and along with outside help and codes I was able to assemble the car. However, I am disappointed in many things. For starters, I wanted to customize the car to display the speed at which it was moving on the LCD that I attached to it. However, I wasn't able to get that far and instead I was just able to have the LCD display the cars name. Moreover, I wanted to add a micro camera to the top of the car and make it stronger all around. I also wanted to add LED's around the car to have an effect similar to that of the Knight-rider effect. Also, I saw this micro unit that records sounds and plays it back in the form of an Mp3. That would have went along beautifully with the car and made it truly interesting. The lack of time as well as not too much knowledge in code made the project more timing consuming and difficult than anticipated. In addition, the cost of the parts added up really fast and made the project more expensive than expected.