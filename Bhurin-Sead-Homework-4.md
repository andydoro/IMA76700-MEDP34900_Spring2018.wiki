[Homework 4 Video](https://youtu.be/1ZsQ09M6wCA)

```C++
const int buzzer = 9;
int ledPin = 10;
int delayTime = 50;
int sensorValue;
int sensorBuzz;
int sensorLight;

#include <LiquidCrystal.h>
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup()
  {
    Serial.begin(9600);
    pinMode(ledPin,OUTPUT);
    lcd.begin(16,2);
  }

void loop()
  {
    sensorValue = analogRead(A0);
    sensorBuzz = sensorValue;
    sensorLight = sensorValue;
    sensorBuzz = map(sensorBuzz,0,1020,300,3000);
    sensorLight = map(sensorLight,0,1020,0,255);

    lcd.clear();
    
    if(sensorValue < 10)
      {
        noTone(buzzer);
        analogWrite(ledPin,0);
        lcd.setCursor(2,0);
        lcd.print("Frequency");
        lcd.setCursor(2,1);
        lcd.print("0");
      }
    else
      {
        tone(buzzer,sensorBuzz);
        analogWrite(ledPin,sensorLight);
        lcd.setCursor(2,0);
        lcd.print("Frequency");
        lcd.setCursor(2,1);
        lcd.print(sensorBuzz);
      }
      
    //Serial.println(sensorValue);
    //delay(200);
  }
```