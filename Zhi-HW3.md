```c++

const int buttonPin = 2;  ;// the number of the pushbutton pin
const int ledPin =  13;      // the number of the LED pin
int ledPin1 =  4; 
// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
 boolean ledOn=false;
void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  pinMode(ledPin1,OUTPUT);
 
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}
 
void loop() {
  // read the state of the pushbutton value:

   buttonState = digitalRead(buttonPin);
  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, LOW);
    delay(100);
     digitalWrite(ledPin1, LOW);

    
  } else {
    // turn LED off:
    digitalWrite(ledPin, HIGH);
    delay(100);
    digitalWrite(ledPin1, HIGH);
     ////////// gap 

     buttonState = digitalRead(buttonPin);
  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == LOW) {
    // turn LED on:
    digitalWrite(ledPin, LOW);
    delay(100);
     digitalWrite(ledPin1, LOW);

    
  } else {
    // turn LED off:
    digitalWrite(ledPin, HIGH);
    delay(100);
    digitalWrite(ledPin1, HIGH);
  } } }
   
   