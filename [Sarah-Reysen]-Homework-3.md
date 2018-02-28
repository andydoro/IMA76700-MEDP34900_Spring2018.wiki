``` c++
// assigning the button pin and the LED pin to their respective places on the board.
const int buttonPin = 2;
const int ledPin =  13;
 
// determines whether the button is on (pressed) or off.
int buttonState = 0;

// assigning the LED pin as the output and the button pin as the input.
void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}
 
void loop() {
  // reading the state of the button, as mentioned above.
  buttonState = digitalRead(buttonPin);
 
  // a button that is pressed will have the state of 'HIGH'.
  if (buttonState == HIGH) {
    // turns the LED on.
    digitalWrite(ledPin, HIGH);
  } else {
    // turns the LED off.
    digitalWrite(ledPin, LOW);
  }
}
```