[Homework 2 Video](https://youtu.be/HiXfTM2gLfw)

```C++
int ledPins[] = {3,5,6,9,10,11};
int fadeAmount = 5;
int fadeAmount2 = 25;
 
void setup()
{
  
  //Set each pin connected to an LED to output mode (pulling high (on) or low (off)
  for(int i = 0; i < 6; i++)
    {         
      pinMode(ledPins[i],OUTPUT);       //we use this to set each LED pin to output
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

void loop()                     // run over and over again
{
  oneBlinky();   //Blinky
}
 
void oneBlinky(){
  int delayTime = 500;
  int brightness = 0;
  int brightnesson = 255;
  
  digitalWrite(ledPins[0], HIGH);
  delay(25);
  digitalWrite(ledPins[0], LOW);
  delay(650);
  digitalWrite(ledPins[0], HIGH);
  delay(25);
  digitalWrite(ledPins[0], LOW);
  delay(650);
  digitalWrite(ledPins[0], HIGH);
  delay(25);
  digitalWrite(ledPins[0], LOW);
  delay(650);
  digitalWrite(ledPins[0], HIGH);
  delay(250);

  for(int i = 0; i < 51; i++)
  {
    analogWrite(ledPins[0], brightnesson); 
    brightnesson = brightnesson - fadeAmount;
    delay(30);
  }

  digitalWrite(ledPins[0], LOW);
  delay(650);  

  for(int i = 0; i < 51; i++)
    {
      analogWrite(ledPins[0], brightness);
      analogWrite(ledPins[1], brightness);
      analogWrite(ledPins[2], brightness);
      analogWrite(ledPins[3], brightness);
      analogWrite(ledPins[4], brightness);
      analogWrite(ledPins[5], brightness);
         
      brightness = brightness + fadeAmount;
      
      delay(30);
    }
    
  digitalWrite(ledPins[0], HIGH);
  digitalWrite(ledPins[1], HIGH);
  digitalWrite(ledPins[2], HIGH);
  digitalWrite(ledPins[3], HIGH);
  digitalWrite(ledPins[4], HIGH); 
  digitalWrite(ledPins[5], HIGH);
  delay(delayTime);           
  digitalWrite(ledPins[5], LOW);
  delay(delayTime);  
  digitalWrite(ledPins[4], LOW); 
  delay(delayTime);              
  digitalWrite(ledPins[3], LOW); 
  delay(delayTime);  
  digitalWrite(ledPins[2], LOW); 
  delay(delayTime);              
  digitalWrite(ledPins[1], LOW);
  delay(delayTime);  
  digitalWrite(ledPins[0], LOW);
  delay(500);  
  digitalWrite(ledPins[0], HIGH); 
  digitalWrite(ledPins[1], HIGH);  
  digitalWrite(ledPins[2], HIGH); 
  digitalWrite(ledPins[3], HIGH); 
  digitalWrite(ledPins[4], HIGH); 
  digitalWrite(ledPins[5], HIGH); 
  
  for(int i = 0; i < 11; i++)
    {
      analogWrite(ledPins[0], brightness);
      analogWrite(ledPins[1], brightness);
      analogWrite(ledPins[2], brightness);
      analogWrite(ledPins[3], brightness);
      analogWrite(ledPins[4], brightness);
      analogWrite(ledPins[5], brightness);
         
      brightness = brightness - fadeAmount2;
      
      delay(25);
      digitalWrite(ledPins[0], LOW);
      digitalWrite(ledPins[1], LOW);
      digitalWrite(ledPins[2], LOW);
      digitalWrite(ledPins[3], LOW);
      digitalWrite(ledPins[4], LOW);
      digitalWrite(ledPins[5], LOW);
      delay(25);
    }
  
  delay(500);
  digitalWrite(ledPins[0], HIGH);
  delay(10);
  digitalWrite(ledPins[0], LOW);
  digitalWrite(ledPins[1], HIGH);
  delay(10);
  digitalWrite(ledPins[1], LOW);
  digitalWrite(ledPins[2], HIGH);
  delay(10);
  digitalWrite(ledPins[2], LOW);
  digitalWrite(ledPins[3], HIGH);
  delay(10);
  digitalWrite(ledPins[3], LOW);
  digitalWrite(ledPins[4], HIGH);
  delay(10);
  digitalWrite(ledPins[4], LOW);
  digitalWrite(ledPins[5], HIGH);
  delay(10);
  digitalWrite(ledPins[5], LOW);
  delay(1000);
}
```