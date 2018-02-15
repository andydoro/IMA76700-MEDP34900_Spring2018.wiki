https://create.arduino.cc/editor/jmskogan/137239db-bd27-43b1-806f-b580d8f3f202/preview
```c++
int ledPins[] = {5,6,9,10,11}; //an array that designates the LED pins that are being spoken to

void setup() {
    //give every pin connected to an a variable-name and declare it an output
  for(int i = 0; i < 5; i++) //assign a value to each LED, starting with O 
                             //and going up by 1 till the final value of an i that is less than 5 is reached. 
  { 
    pinMode(ledPins[i], OUTPUT);   
   }
 
}
//the repeating function, LEDs lighting up in one direction and returning back to the starting point
void loop() {
  digitalWrite(ledPins[0],HIGH); // turns on LED 0
  delay(100);
  digitalWrite(ledPins[0],LOW); //turns off LED 0
  delay(100);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(100);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(100);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(100);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(100);
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(100);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(100);
  digitalWrite(ledPins[4],HIGH); // turns on LED 4
  delay(100);
  digitalWrite(ledPins[4],LOW); //turns off LED 4
  delay(100);
  
  //reverses direction of flashing
  
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(100);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(100);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(100);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(100);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(100);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(100);
  
  //same thing, twice as fast
  digitalWrite(ledPins[0],HIGH); // turns on LED 0
  delay(50);
  digitalWrite(ledPins[0],LOW); //turns off LED 0
  delay(50);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(50);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(50);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(50);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(50);
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(50);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(50);
  digitalWrite(ledPins[4],HIGH); // turns on LED 4
  delay(50);
  digitalWrite(ledPins[4],LOW); //turns off LED 4
  delay(50);
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(50);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(50);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(50);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(50);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(50);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(50);
  
  //same thing, quarter the original speed
  digitalWrite(ledPins[0],HIGH); // turns on LED 0
  delay(25);
  digitalWrite(ledPins[0],LOW); //turns off LED 0
  delay(25);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(25);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(25);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(25);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(25);
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(25);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(25);
  digitalWrite(ledPins[4],HIGH); // turns on LED 4
  delay(25);
  digitalWrite(ledPins[4],LOW); //turns off LED 4
  delay(25);  
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(25);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(25);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(25);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(25);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(25);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(25);
  
   //same thing, 1/8 the original speed
  digitalWrite(ledPins[0],HIGH); // turns on LED 0
  delay(12);
  digitalWrite(ledPins[0],LOW); //turns off LED 0
  delay(12);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(12);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(12);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(12);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(12);
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(12);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(12);
  digitalWrite(ledPins[4],HIGH); // turns on LED 4
  delay(12);
  digitalWrite(ledPins[4],LOW); //turns off LED 4
  delay(12);  
  digitalWrite(ledPins[3],HIGH); // turns on LED 3
  delay(12);
  digitalWrite(ledPins[3],LOW); //turns off LED 3
  delay(12);
  digitalWrite(ledPins[2],HIGH); // turns on LED 2
  delay(12);
  digitalWrite(ledPins[2],LOW); //turns off LED 2
  delay(12);
  digitalWrite(ledPins[1],HIGH); // turns on LED 1
  delay(12);
  digitalWrite(ledPins[1],LOW); //turns off LED 1
  delay(12);
  
 
}
```

[Documentation](https://www.youtube.com/watch?v=33g5gqpVUu0)

