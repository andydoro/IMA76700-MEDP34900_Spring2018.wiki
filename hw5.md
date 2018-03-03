# homework 5 code

```c++

int ledPins[] = {11, 10, 9, 8}; //array holding the pin numbers
int pinCount = 4; // length of the array (number of pins)
int timer = 200;
int buttonPin = 2;
int buttonState = 0;




void setup() {
 for (int thisPin = 0; thisPin < pinCount; thisPin++){
    pinMode(ledPins[thisPin], OUTPUT);//initialize pin 
    pinMode(buttonPin, INPUT);//initialize button
}
}

void loop() { 
  
  buttonState = digitalRead(buttonPin);
  
   if (buttonState == HIGH) {
  for (int thisPin = 0; thisPin < pinCount; thisPin++){ //lowest to highest number pin 
     digitalWrite(ledPins[thisPin], HIGH); //turn on
    delay(timer);
    digitalWrite(ledPins[thisPin], LOW); //turn off
  }
   }
   
  else {
  for (int thisPin = pinCount -1; thisPin >0; thisPin--){//highest to lowest number pin
    digitalWrite(ledPins[thisPin], HIGH); //turn on
    delay(timer);
    digitalWrite(ledPins[thisPin], LOW); //turn off
  }
  }

  
    
}
```
[link](https://www.youtube.com/watch?v=JgC0pajk-4c)