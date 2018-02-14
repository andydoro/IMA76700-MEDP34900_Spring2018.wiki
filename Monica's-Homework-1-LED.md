This is my video [Click Here](https://www.youtube.com/watch?v=YnrylN8Tc5E).

```c++
//LED Pin Variables
int ledPins[] = {2,3,4,5,6,7,8,9}; //An array to hold the pin each LED is connected to
                                   //i.e. LED #0 is connected to pin 2, LED #1, 3 and so on
                                   //to address an array use ledPins[0] this would equal 2
                                   //and ledPins[7] would equal 9
 
/*
 * setup() - this function runs once when you turn your Arduino on
 * We the three control pins to outputs
 */
void setup()
{
  
  //Set each pin connected to an LED to output mode (pulling high (on) or low (off)
  for(int i = 0; i < 8; i++){         //this is a loop and will repeat eight times
      pinMode(ledPins[i],OUTPUT); //we use this to set each LED pin to output
  }                                   //the code this replaces is below
 
  /* (commented code will not run)
   * these are the lines replaced by the for loop above they do exactly the
   * same thing the one above just uses less typing
  pinMode(ledPins[0],OUTPUT);
  pinMode(ledPins[1],OUTPUT);
  pinMode(ledPins[2],OUTPUT);
  pinMode(ledPins[3],OUTPUT);
  pinMode(ledPins[4],OUTPUT);
  pinMode(ledPins[5],OUTPUT);
  pinMode(ledPins[6],OUTPUT);
  pinMode(ledPins[7],OUTPUT);
  (end of commented code)*/
}
 
 
/*
 * loop() - this function will start after setup finishes and then repeat
 * we call a function called oneAfterAnother(). if you would like a different behaviour
 * uncomment (delete the two slashes) one of the other lines
 */
void loop(){                     // run over and over again
  
 {digitalWrite(ledPins[3], HIGH);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[4], HIGH);  //Turns on LED #4 (connected to pin 6 )
  delay(600);
 }
 
{digitalWrite(ledPins[7], LOW);  //Turns on LED #0 (connected to pin 2 )
  digitalWrite(ledPins[6], LOW);  //Turns on LED #1 (connected to pin 3 )
  digitalWrite(ledPins[5], LOW);  //Turns on LED #2 (connected to pin 4 )
  digitalWrite(ledPins[4], LOW);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[3], LOW);  //Turns on LED #4 (connected to pin 6 )
  digitalWrite(ledPins[2], LOW);  //Turns on LED #5 (connected to pin 7 )
  digitalWrite(ledPins[1], LOW);  //Turns on LED #6 (connected to pin 8 )
  digitalWrite(ledPins[0], LOW);  //Turns on LED #7 (connected to pin 9 )
  delay(600);
  digitalWrite(ledPins[3], HIGH);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[4], HIGH);  //Turns on LED #4 (connected to pin 6 )
  delay(600);
  digitalWrite(ledPins[2], HIGH);  //Turns on LED #2 (connected to pin 4 )
  digitalWrite(ledPins[5], HIGH);  //Turns on LED #5 (connected to pin 7 )
  delay(600);
}

{digitalWrite(ledPins[7], LOW);  //Turns on LED #0 (connected to pin 2 )
  digitalWrite(ledPins[6], LOW);  //Turns on LED #1 (connected to pin 3 )
  digitalWrite(ledPins[5], LOW);  //Turns on LED #2 (connected to pin 4 )
  digitalWrite(ledPins[4], LOW);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[3], LOW);  //Turns on LED #4 (connected to pin 6 )
  digitalWrite(ledPins[2], LOW);  //Turns on LED #5 (connected to pin 7 )
  digitalWrite(ledPins[1], LOW);  //Turns on LED #6 (connected to pin 8 )
  digitalWrite(ledPins[0], LOW);  //Turns on LED #7 (connected to pin 9 )
  delay(600);
  digitalWrite(ledPins[3], HIGH);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[4], HIGH);  //Turns on LED #4 (connected to pin 6 )
  delay(600);
  digitalWrite(ledPins[2], HIGH);  //Turns on LED #2 (connected to pin 4 )
  digitalWrite(ledPins[5], HIGH);  //Turns on LED #5 (connected to pin 7 )
  delay(600);
  digitalWrite(ledPins[1], HIGH);  //Turns on LED #1 (connected to pin 3 )
  digitalWrite(ledPins[6], HIGH);  //Turns on LED #6 (connected to pin 8 )
  delay(600);
}

  {digitalWrite(ledPins[7], LOW);  //Turns on LED #0 (connected to pin 2 )
  digitalWrite(ledPins[6], LOW);  //Turns on LED #1 (connected to pin 3 )
  digitalWrite(ledPins[5], LOW);  //Turns on LED #2 (connected to pin 4 )
  digitalWrite(ledPins[4], LOW);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[3], LOW);  //Turns on LED #4 (connected to pin 6 )
  digitalWrite(ledPins[2], LOW);  //Turns on LED #5 (connected to pin 7 )
  digitalWrite(ledPins[1], LOW);  //Turns on LED #6 (connected to pin 8 )
  digitalWrite(ledPins[0], LOW);  //Turns on LED #7 (connected to pin 9 )
  delay(600); 
  digitalWrite(ledPins[3], HIGH);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[4], HIGH);  //Turns on LED #4 (connected to pin 6 )
  delay(600);
  digitalWrite(ledPins[2], HIGH);  //Turns on LED #2 (connected to pin 4 )
  digitalWrite(ledPins[5], HIGH);  //Turns on LED #5 (connected to pin 7 )
  delay(600);
  digitalWrite(ledPins[1], HIGH);  //Turns on LED #1 (connected to pin 3 )
  digitalWrite(ledPins[6], HIGH);  //Turns on LED #6 (connected to pin 8 )
  delay(600);
  digitalWrite(ledPins[0], HIGH);  //Turns on LED #0 (connected to pin 2 )
  digitalWrite(ledPins[7], HIGH);  //Turns on LED #7 (connected to pin 9 )
  delay(100);
}
  {digitalWrite(ledPins[7], LOW);  //Turns on LED #0 (connected to pin 2 )
  digitalWrite(ledPins[6], LOW);  //Turns on LED #1 (connected to pin 3 )
  digitalWrite(ledPins[5], LOW);  //Turns on LED #2 (connected to pin 4 )
  digitalWrite(ledPins[4], LOW);  //Turns on LED #3 (connected to pin 5 )
  digitalWrite(ledPins[3], LOW);  //Turns on LED #4 (connected to pin 6 )
  digitalWrite(ledPins[2], LOW);  //Turns on LED #5 (connected to pin 7 )
  digitalWrite(ledPins[1], LOW);  //Turns on LED #6 (connected to pin 8 )
  digitalWrite(ledPins[0], LOW);  //Turns on LED #7 (connected to pin 9 )
  delay(600);
}

  
}