Here's my code for a simple 5-pin light-up pattern. I attempted to make it shorter and cleaner through creating functions rather than making manual settings for each pin, but it unfortunately resulted in many scrapped attempts. If I manage to figure it out, I'll place the improved code under this one. [Video can be found [here](https://vimeo.com/255290973).]

``` c++
//categorizing the LED pins by color and where they're located on the microcontroller.
int redPin1 = 5;
int redPin2 = 9;
int yellowPin1 = 6;
int yellowPin2 = 8;
int greenPin1 = 7;  

//setting up the five LED pins listed above as outputs.
void setup() {
  pinMode(redPin1, OUTPUT);
  pinMode(redPin2, OUTPUT);
  pinMode(yellowPin1, OUTPUT);
  pinMode(yellowPin2, OUTPUT);
  pinMode(greenPin1, OUTPUT);
}

//in this loop, the pins will light up according to color going towards the middle (the lone green pin), and then back out again.
//each on/off function is placed within its own curly brackets so that one set of LEDs would light up while the other would power off
//simultaneously, without a noticeable gap.
void loop() {
  {digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   delay(256);
  }
  {digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   delay(256);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   delay(256);
  }
  {digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   delay(256);
   digitalWrite(greenPin1, HIGH);
   delay(512);
  }
  {digitalWrite(greenPin1, LOW);
   delay(256);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   delay(256);
  }
  {digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   delay(256);
   digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   delay(256);
  }
  {digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   delay(256);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   delay(256);
  }
  {digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   delay(256);
   digitalWrite(greenPin1, HIGH);
   delay(512);
  }
  {digitalWrite(greenPin1, LOW);
   delay(256);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   delay(256);
  }
  {digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   delay(256);
   digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   delay(256);
  }
  {digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   delay(256);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   delay(256);
  }
  {digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   delay(256);
   digitalWrite(greenPin1, HIGH);
   delay(512);
  }
  {digitalWrite(greenPin1, LOW);
   delay(256);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   delay(256);
  }
  {digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   delay(256);
   digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
  }
  
  //this part of the loop changes things up by having all five LED pins rapidly blink together, five times.
  {digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   digitalWrite(greenPin1, HIGH);
   delay(64);
   digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   digitalWrite(greenPin1, LOW);
   delay(64);
  }
  {digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   digitalWrite(greenPin1, HIGH);
   delay(64);
   digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   digitalWrite(greenPin1, LOW);
   delay(64);
  }
  {digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   digitalWrite(greenPin1, HIGH);
   delay(64);
   digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   digitalWrite(greenPin1, LOW);
   delay(64);
  }
  {digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   digitalWrite(greenPin1, HIGH);
   delay(64);
   digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   digitalWrite(greenPin1, LOW);
   delay(64);
  }
  {digitalWrite(redPin1, HIGH);
   digitalWrite(redPin2, HIGH);
   digitalWrite(yellowPin1, HIGH);
   digitalWrite(yellowPin2, HIGH);
   digitalWrite(greenPin1, HIGH);
   delay(64);
   digitalWrite(redPin1, LOW);
   digitalWrite(redPin2, LOW);
   digitalWrite(yellowPin1, LOW);
   digitalWrite(yellowPin2, LOW);
   digitalWrite(greenPin1, LOW);
   delay(64);
  }
}
```