The final version of our midterm became an interactive mirror that would engage the user and deliver a message of "YOU'RE BEAUTIFUL" once the user was in a specified range to the mirror.

Below is our final code for the midterm.

***

```C++
//ADXL345 library
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_ADXL345_U.h>

//LCD library
#include <LiquidCrystal.h>
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

//Set distance sensor
int trigPin = 9;
int echoPin = 10;
long duration;
int distance;

//Set LED
int ledPin = 6;
int brightness;

//Set accelerometer
float XValue;
float YValue;
float ZValue;

//Set MaxMSP variables
int userValue = 0;
int oldValue = 0;
int mirrorRange = 0;

//Assign a unique ID to this sensor at the same time
Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified(12345);

void setup() {
  //Begin serial communication
  Serial.begin(9600);

  //Assign pins for distance sensor and LED
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(ledPin, INPUT);

  //Initialise the sensor
  if(!accel.begin()){
    //There was a problem detecting the ADXL345 ... check your connections
    Serial.println("Ooops, no ADXL345 detected ... Check your wiring!");
    while(1);
  }

  //Initialize LCD display
  lcd.begin(16,2);
 
  //Set the accelerometer range
  accel.setRange(ADXL345_RANGE_16_G);
  accel.setDataRate(ADXL345_DATARATE_100_HZ);
}

void loop() {
  //Get a new accelerometer event 
  sensors_event_t event; 
  accel.getEvent(&event);
  float XValue = event.acceleration.x;
  float YValue = event.acceleration.y;
  float ZValue = event.acceleration.z;
  float accelValue[] = {XValue,YValue,ZValue};

  //Distance sensor data retrieval
  //The data is constrain to limit the big jumps that happen with the sensor
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH);
  duration = constrain(duration, 0, 5000);

  //LED brightness from MaxMSP
  //The brightness is also constrained to limit any big jumps that might happen on the MaxMSP side
  if(Serial.available()){
    brightness = Serial.read();
    brightness = constrain(brightness, 0, 255);
    analogWrite(ledPin, brightness);
  }

  //Clear LCD for the loop
  lcd.clear();
  
  //If statements to determine if the user has picked up the mirror and what the distance to the sensor is
  //The ranges will also send integers to MaxMSP to trigger audio
  if(YValue < -8.00){
    if(duration > 1600){
      userValue = 2;
      lcd.clear();
    }

    //This is the "sweet spot" section where the LCD blinks a message and music is played
    //The delays are timed out to the music
    else if(duration > 1400 && duration < 1600){
      Serial.print(3); 
      Serial.print(" ");
      Serial.print(duration); 
      Serial.print(" ");
      Serial.println(YValue);
      delay(5000);
      for(int i = 0; i < 16; i++){
        lcd.setCursor(0,0);
        lcd.print("YOU'RE BEAUTIFUL");
        analogWrite(ledPin, 255);
        delay(435);
        lcd.clear();
        analogWrite(ledPin, 0);
        delay(435);
      }
      lcd.setCursor(0,0);
      lcd.print("YOU'RE BEAUTIFUL");
      analogWrite(ledPin, 255);
      delay(9000);
      lcd.clear();
      analogWrite(ledPin, 0);
      Serial.print(5); 
      Serial.print(" ");
      Serial.print(duration); 
      Serial.print(" ");
      Serial.println(YValue);
      delay(10000);
      userValue = 1;

    }
    else{
      userValue = 4;
      lcd.clear();
    } 
  }
  else{
    userValue = 1;
    lcd.clear();
  }

//A series of Serial.prints to send data to MaxMSP
if(userValue != oldValue){
    Serial.print(userValue); 
    Serial.print(" ");
    Serial.print(duration); 
    Serial.print(" ");
    Serial.println(YValue);
    oldValue = userValue;
  }
  else{
    Serial.print(0); 
    Serial.print(" ");
    Serial.print(duration); 
    Serial.print(" ");
    Serial.println(YValue);
  }
}


//Accelerometer mambo jambo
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
```