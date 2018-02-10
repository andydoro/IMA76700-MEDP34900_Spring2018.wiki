# My led code:

```c++

// alternate names for the leds for better organizing, going from right to left :
int red1 = 13;
int blue1 = 12;
int red2 = 11;
int blue2 = 10;

//sets up the routine of the code
void setup() {
  // makes the specifics pins outputs
  pinMode(red1, OUTPUT);
  pinMode(blue1, OUTPUT);
  pinMode(red2, OUTPUT);
  pinMode(blue2, OUTPUT);
}


//makes the arduino run the commands continuously 
void loop() {
  
  // light1 set up (red1,red2,blue1,blue2 order)
  digitalWrite(red1, HIGH); //on
  delay(200);
  digitalWrite(red1, LOW); //off
  delay(200);
  
  digitalWrite(red2, HIGH);
  delay(200);
  digitalWrite(red2, LOW);
  delay(200);
  
  digitalWrite(blue1, HIGH);
  delay(200);
  digitalWrite(blue1, LOW);
  delay(200);
  
  digitalWrite(blue2, HIGH);
  delay(200);
  digitalWrite(blue2, LOW);
  delay(200);
  
  //light2 (red1,blue1,red2,blue2 order)
  digitalWrite(red1, HIGH);
  delay(100);
  digitalWrite(red1, LOW);
  delay(100);
  
  digitalWrite(blue1, HIGH);
  delay(100);
  digitalWrite(blue1, LOW);
  delay(100);
  
  digitalWrite(red2, HIGH);
  delay(100);
  digitalWrite(red2, LOW);
  delay(100);
  
  digitalWrite(blue2, HIGH);
  delay(100);
  digitalWrite(blue2, LOW);
  delay(100);
  
  //light3 (reverse of light2 order (blue2,red2,blue1,red1)
  digitalWrite(blue2, HIGH);
  delay(100);
  digitalWrite(blue2, LOW);
  delay(100);
  
  digitalWrite(red2, HIGH);
  delay(100);
  digitalWrite(red2, LOW);
  delay(100);
  
  digitalWrite(blue1, HIGH);
  delay(100);
  digitalWrite(blue1, LOW);
  delay(100);
  
  digitalWrite(red1, HIGH);
  delay(100);
  digitalWrite(red1, LOW);
  delay(100);
  
  
    
}

```


[Video of the lights running](https://www.youtube.com/watch?v=JEiAH9960bo&feature=youtu.be)
