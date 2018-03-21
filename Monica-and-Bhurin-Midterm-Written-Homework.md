We’re building an interactive mirror that will speak to users to pick it up and use it. Once the user engages with the mirror and is within a specified range, the mirror will tell the user how beautiful they are audibly and visually. 

The mirror is equipped with an accelerometer to detect when it is lifted by the user and a distance sensor to detect range. Attached to the edge of the mirror are servo motors with LEDs attached. As the user brings the mirror closer to their face, the motors will bring the LEDs closer to the user’s face. If the user gets too close, the LEDs will return to their starting position.

The audio will be connected serially and controlled by MaxMSP. Accelerometer data (Y axis) and distance sensor data will be used to cue audio. The LEDs’ brightness will affected by the mirror’s “voice” as if the mirror is alive and speaking to the user. 

We were inspired by DIY “smart” mirrors that display information (weather, time, news, etc.) for the user. While we were brainstorming content for our interactive mirror, we thought we could address the idea of our lawmakers “looking at themselves in the mirror” regarding the recent shootings at Parkland and how some lawmakers could still be in bed with the NRA after such a tragic event. We also discussed a more playful approach to a mirror that would tell the user how beautiful they are, which is something that we often don’t tell ourselves enough. We're choosing the playful approach.

We imagined that the mirror would be resting on a table and speaking to unsuspecting bystanders. The mirror would encourage users to pick it up (_"Hey! Pick me up!"_), offering guidance and words of encouragement until the user is within a specified range (_"Bring me closer... Closer..." or "Whoa, too close!"_). In that range, the mirror would tell them how beautiful they are through the speakers and text would appear in the LCD behind the two way mirror (_"My goodness you're beautiful! Look at yourself, you're beautiful!"_).

We’re hoping that users will find joy in looking at themselves in the mirror while this magical mirror tells them they’re beautiful. We all need to feel beautiful more often, are we right? Right?! You're beautiful.

***

List of materials:

Mirror:
* Handheld Mirror
* Two Way Mirror

Input:
* Accelerometer ADXL345 
* Distance Sensor
* Computer/MaxMSP

Output:
* LEDs
* Servo Motors 
* LCD Display 
* Computer/MaxMSP

***

This is the first draft of the code. We're missing code for the LCD (utilizing the LiquidCrystal library) and outputs to send to MaxMSP to trigger audio. In the setup part of the code, we'll be adding code to make sure the servo motors are at a specific point/location based on how they're seated on the mirror.

```C++
//Servo library
#include <Servo.h>

//ADXL345 library
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_ADXL345_U.h>

//Assign servo
Servo myservo;

//Set distance sensor
int val;
int trigPin = 10;
int echoPin = 11;
long duration;
int distance;

//Set LED
int ledPin = 3;
int brightness;

//Set accelerometer
float XValue;
float YValue;
float ZValue;

//Set MaxMSP variables
int userValue = 0;
int mirrorRange = 0;

//Assign a unique ID to this sensor at the same time
Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified(12345);

void displayDataRate(void){
  Serial.print ("Data Rate: "); 
  switch(accel.getDataRate()){
    case ADXL345_DATARATE_3200_HZ:
    Serial.print ("3200 "); 
    break;
    case ADXL345_DATARATE_1600_HZ:
    Serial.print ("1600 "); 
    break;
    case ADXL345_DATARATE_800_HZ:
    Serial.print ("800 "); 
    break;
    case ADXL345_DATARATE_400_HZ:
    Serial.print ("400 "); 
    break;
    case ADXL345_DATARATE_200_HZ:
    Serial.print ("200 "); 
    break;
    case ADXL345_DATARATE_100_HZ:
    Serial.print ("100 "); 
    break;
    case ADXL345_DATARATE_50_HZ:
    Serial.print ("50 "); 
    break;
    case ADXL345_DATARATE_25_HZ:
    Serial.print ("25 "); 
    break;
    case ADXL345_DATARATE_12_5_HZ:
    Serial.print ("12.5 "); 
    break;
    case ADXL345_DATARATE_6_25HZ:
    Serial.print ("6.25 "); 
    break;
    case ADXL345_DATARATE_3_13_HZ:
    Serial.print ("3.13 "); 
    break;
    case ADXL345_DATARATE_1_56_HZ:
    Serial.print ("1.56 "); 
    break;
    case ADXL345_DATARATE_0_78_HZ:
    Serial.print ("0.78 "); 
    break;
    case ADXL345_DATARATE_0_39_HZ:
    Serial.print ("0.39 "); 
    break;
    case ADXL345_DATARATE_0_20_HZ:
    Serial.print ("0.20 "); 
    break;
    case ADXL345_DATARATE_0_10_HZ:
    Serial.print ("0.10 "); 
    break;
    default:
    Serial.print ("???? "); 
    break;
  } 
 Serial.println(" Hz"); 
}
 
void displayRange(void){
  Serial.print ("Range: +/- "); 
  switch(accel.getRange()){
    case ADXL345_RANGE_16_G:
    Serial.print ("16 "); 
    break;
    case ADXL345_RANGE_8_G:
    Serial.print ("8 "); 
    break;
    case ADXL345_RANGE_4_G:
    Serial.print ("4 "); 
    break;
    case ADXL345_RANGE_2_G:
    Serial.print ("2 "); 
    break;
    default:
    Serial.print ("?? "); 
    break;
  } 
  Serial.println(" g"); 
}

void setup() {
  //Attach servo to pin 9
  myservo.attach(9);
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(ledPin, INPUT);

  Serial.println("Accelerometer Test"); Serial.println("");
 
  //Initialise the sensor
  if(!accel.begin()){
    //There was a problem detecting the ADXL345 ... check your connections
    Serial.println("Ooops, no ADXL345 detected ... Check your wiring!");
    while(1);
  }
 
  //Set the range to whatever is appropriate for your project
  accel.setRange(ADXL345_RANGE_16_G);
  accel.setDataRate(ADXL345_DATARATE_100_HZ);
 
  //Display additional settings (outside the scope of sensor_t)
  displayDataRate();
  displayRange();
  Serial.println("");
}

void loop() {
  //Get a new acceleromter event 
  sensors_event_t event; 
  accel.getEvent(&event);
  float XValue = event.acceleration.x;
  float YValue = event.acceleration.y;
  float ZValue = event.acceleration.z;
  float accelValue[] = {XValue,YValue,ZValue};

  //Distance sensor data retrieval
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH);
  distance = duration*0.034/2;

  //LED brightness from MaxMSP
  if(Serial.available()){
    brightness = Serial.read();
    analogWrite(ledPin, brightness);
  }

  //If statement for user picking up mirror and within arms length range
  if(YValue > 2.00 or YValue < -2.00){
    if(duration > 500 && duration < 5000){
      val = map(duration, 500, 5000, 1, 180);
      myservo.write(val);
      userValue = 1;
      delay(15);
    }
    else{
      myservo.write(1);
      userValue = 0;
      delay(15);
    }
  }

//  //LED brightness based on distance
//  brightness = map(duration, 500, 3000, 0, 255);
//  analogWrite(ledPin, brightness);

//  //Serial print distance and accelerometer data for MaxMSP
//  Serial.print(duration);
//  Serial.print(" ");
//  Serial.print(XValue);
//  Serial.print(" ");
//  Serial.print(YValue);
//  Serial.print(" ");
//  Serial.print(ZValue);
//  Serial.println(" ");

  //Serial print MaxMSP variables
  Serial.print(userValue);
  Serial.print(" ");
  Serial.print(mirrorRange);
  Serial.println(" ");
  
  delay(100);
}

void userVariables(){
  
}
```

***

Here's a [picture](https://photos.app.goo.gl/5XSvJMurynyVdjBZ2) and [test video](https://youtu.be/e9UNRio1U8M) for our project. The video is a proof of concept of using the accelerometer to turn on and off distance sensor. 

We're still trying to figure out how to smooth out the distance sensor and servo. The distance sensor seems finicky depending on what's in front of it and the servo is pretty jittery. Our next step is to create the audio content to accompany the mirror and build the MaxMSP patch. 