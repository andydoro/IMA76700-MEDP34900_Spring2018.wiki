```c++
int timer = 150;                            // Time between each light coming on and off.
int ledPins[6] = { 2, 7, 4, 6, 5, 3};      // The array of pin numbers for which each LED is attached
int pinAmount = 6;                         // The size of the array

void setup() {
                                             
 for (int thePin = 0; thePin < pinAmount; thePin++)  // The pin starts at 0, if the pin is less than the pin amount of 6 add 1 to it.
 {
 pinMode(ledPins[thePin], OUTPUT);                   //That pin will then give an output                               
 }
}

void loop() {
                                                         //LED's will light up from lowest value(pin2) to highest value(pin3)
                                  
  for (int thePin = 0; thePin < pinAmount; thePin++) {
                                                         // Turns the pin on
    digitalWrite(ledPins[thePin], HIGH);
    delay(timer);
                                                        // Turns the pin off
    digitalWrite(ledPins[thePin], LOW);

  }

                                                       //LED's will light up from highest value(pin3)to the lowest value(pin2)
  for (int thePin = pinAmount - 1; thePin >= 0; thePin--) 
  {
                                                      // Turns the pin on
    digitalWrite(ledPins[thePin], HIGH);
    delay(timer);
                                                      // Turns the pin off
    digitalWrite(ledPins[thePin], LOW);
  }                                    

}















```
