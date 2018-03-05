[Video](https://youtu.be/xGlfE0RZGg0)
```c++

const int buttonPin1 = 13; // the pin number of the pushbutton input
const int buttonPin2 = 12;

int ledPins[] = {2, 3, 4, 5, 6, 7, 8, 9};  //array of LED's
 
 int buttonState1 = 0; // variable for reading the pushbutton status
 int buttonState2 = 0;  
 int buttonPressCount = 0;  //variable to count button presses
 int numberOfLED = 8;  // variable for total amount of LED's in our array
 
 void setup() {  
  // initialize the array of LED pins as an output:  
  for (int i = 0; i < numberOfLED; i++) {  
   pinMode(ledPins[i], OUTPUT);  
  }  
  pinMode(buttonPin1, INPUT);
  pinMode(buttonPin2, INPUT);  
 }  
 void loop() {  
  // read the state of the pushbutton value:  
  buttonState1 = digitalRead(buttonPin1);
  buttonState2 = digitalRead(buttonPin2);
  
  
  // check if the pushbutton is pressed.  
  // if it is, the buttonState is HIGH:  
  if (buttonState1 == LOW) {  
   for (int i = 0; i < numberOfLED; i++) {  
    if (buttonPressCount % numberOfLED == i) {  
     // turn LED on:  
     digitalWrite(ledPins[i], HIGH);  
    } else {  
     // turn LED off:  
     digitalWrite(ledPins[i], LOW);  
    }  
   }  
   buttonPressCount++;  
   delay(400);  
  }
 }  
```