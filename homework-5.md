//video location https://vimeo.com/259416867/


//this is the code that i used to compile this - I used an array, and a for loop. originally, a wire
//didn't work and professor doro helped me with it - so it took me a while to figure that out.

int ledPins[] = {2, 3, 11, 5, 6, 7, 8, 9};

void setup()
{

  for (int i = 0; i < 8; i++) {
    pinMode(ledPins[i], OUTPUT);
  }

}

void loop() {



  int delayTime = 100; //the time (in milliseconds) to pause between LEDs
  //make smaller for quicker switching and larger for slower

  //Turn Each LED on one after another
  for (int i = 0; i = 0; i--) { //same as above but rather than starting at 0 and counting up
    //we start at seven and count down
    digitalWrite(ledPins[i], LOW);  //Turns off LED #i each time this runs i
    delay(delayTime);                //gets one subtracted from it so this will repeat
  }                                  //8 times the first time i will = 7 the final
  //time it will equal 0


}