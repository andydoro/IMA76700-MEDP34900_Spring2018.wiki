[Video](https://www.youtube.com/watch?v=8cbplRiotlM)
```c++
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPins[] = {11, 12, 13};      // the number of the LED pin

 
// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
 
void setup() {
  // initialize the LED pin as an output:
 //Set each pin connected to an LED to output mode (pulling high (on) or low (off)
  for(int i = 11; i < 13; i++){         //this is a loop and will repeat eight times
      pinMode(ledPins[i],OUTPUT); //we use this to set each LED pin to output
  }   
  pinMode(buttonPin, INPUT);
}
 
void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);
 
  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED off:
    digitalWrite(11, LOW);
  } else {
    // turn LED on:
    digitalWrite(11, HIGH);
  }
  
if (buttonState == HIGH) {
    // turn LED off:
    digitalWrite(12, LOW);
  } else {
    // turn LED on:
    digitalWrite(12, HIGH);
  }
  
  if (buttonState == HIGH) {
    // turn LED off:
    digitalWrite(13, LOW);
  } else {
    // turn LED on:
    digitalWrite(13, HIGH);
  }
  
}