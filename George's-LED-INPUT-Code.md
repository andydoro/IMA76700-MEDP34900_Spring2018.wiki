 [Video](https://youtu.be/rs2aQIsnqzQ)
```c++

int buttonPin1 = 2;     // the number of the pushbutton pin
int buttonPin2 = 3;
int ledPin =  9;      // the number of the LED pin
int value = 0;
 
void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin1, INPUT);
  pinMode(buttonPin2, INPUT);
}
 void loop() {
//if Brightness is high then it'll lower 
  if(digitalRead(buttonPin1) == LOW){   
    value--;
  }
//if Brightness is low then it'll rise
  else if(digitalRead(buttonPin2) == LOW){
    value++;
  }
  value = constrain(value, 0, 255);
  analogWrite(ledPin, value);
  delay(10);
}
```