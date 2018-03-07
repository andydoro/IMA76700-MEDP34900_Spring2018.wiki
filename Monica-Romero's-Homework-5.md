[Video](https://www.youtube.com/watch?v=_UBPqQ7nUk0)

```c++

const int ledPins[3] = {9, 10, 11};
const int buttonPin =2;

int buttonState = 0;
int brightness = 0;

void setup() {
  for(int i = 0; i < 3; i++){         //this is a loop and will repeat eight times
      pinMode(ledPins[i],OUTPUT); //we use this to set each LED pin to output
  }   
  pinMode(buttonPin, INPUT);

}

void loop() {
  if (buttonState==LOW)
  for (int i = 0; i < 3; i++) {
       digitalWrite(ledPins[i], HIGH);
      delay(200);
      digitalWrite(ledPins[i], LOW);
  if(digitalRead(buttonPin)== LOW)
  {
    i++;
    if(i>255) i=0;
  }
    }
    else{
      digitalWrite(ledPins[0], LOW);
    }
  }
  
