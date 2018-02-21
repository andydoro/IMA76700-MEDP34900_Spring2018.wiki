```c++

//A button for activating a piezo vibrating at 2500 Hz

// constants won't change. They're used here to set pin numbers:
const int buttonPin = 2;     // the number of the pushbutton pin
const int piezo =  9;      // the number of the piezo buzzer

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status


void setup() {
  // initialize the piezo as an output:
  pinMode(piezo, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
   
  
    // turn piezo on to 2500 Hz:
    tone(piezo,2500);
    
  } else {
    // turn piezo off:
    noTone(piezo);
  }
}

```

[Documentation](https://www.youtube.com/watch?v=dF8YRFh7bQQ)