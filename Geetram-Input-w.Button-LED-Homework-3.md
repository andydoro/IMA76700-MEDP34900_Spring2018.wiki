```c++

const int buttonPin = 2;     // the button being pushed is connected to digitial pin 2
const int ledPin =  13;      // the LED is placed in digital pin 13

// variables will change:
int buttonState = 0;         // the button when not pressed will be at LOW and the led will be off
                             // when the button is pressed it will be at HIGH and the led will come on


void setup() {
  // the led is the output because it recieves a signal on what to do from the button
  pinMode(ledPin, OUTPUT);
  
  // the button is the input because it tells the led what to do when it is pressed or not pressed
  pinMode(buttonPin, INPUT);

}

void loop() {
  // this will read if the button is HIGH or LOW
  buttonState = digitalRead(buttonPin);

  // if the button is HIGH (pressed) then the led will turn on
  if (buttonState == HIGH) {
    
  // The led will turn on
  digitalWrite(ledPin, HIGH);
  } else {
    
  // The led will then be off
  digitalWrite(ledPin, LOW);
  }

}


```