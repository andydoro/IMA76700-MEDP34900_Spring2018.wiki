**Code:**

// constants won't change their value

const int buttonPin = 2;     // the number of the pushbutton pin

const int ledPin = 9;        // the number of the LED pin

const int fadingDelay = 50;  // the speed of LED fading (higher value = slower)

// variables will change:

int buttonState = 0;         // variable for reading the pushbutton status

boolean fadingState = false; // determines whether the LED needs to be turned on or off

void setup() {

  // initialize the LED pin as an output:

  pinMode(ledPin, OUTPUT);

  // initialize the pushbutton pin as an input:

  pinMode(buttonPin, INPUT);

}

void loop() {

  // read the state of the pushbutton value:

  buttonState = digitalRead(buttonPin);

  // check whether the button was pressed

  if (buttonState == HIGH) {

    // check the current LED status (on/off)

    if (fadingState == false) {

      // turn on the LED

      for (int i = 0; i <= 255; i += 5) {

        analogWrite(ledPin, i);

        delay(fadingDelay);

      }

    } else {

      // turn off the LED

      for (int i = 255; i >= 0; i -= 5) {

        analogWrite(ledPin, i);

        delay(fadingDelay);

      }      

    }

    fadingState = !fadingState;  // save the current LED state (on/off)

  }

}


**Video:**
https://vimeo.com/269797743