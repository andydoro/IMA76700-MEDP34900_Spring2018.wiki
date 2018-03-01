```c++

int led = 9;
int analogPin=A0;
int piezo = 11;

void setup() {
  
  pinMode(led,OUTPUT);
  pinMode(piezo,OUTPUT);
}

void loop() {
  
  int potValue = analogRead(analogPin); //Potentiometer reading value
  int ledBright = map(potValue,0,1020,0,255);
  int frequencyPiezo = map(potValue,0,1020,200,2000);
  
  if(potValue == 0){
  noTone(piezo);
  }
  else
  if(potValue < 204){ 
  analogWrite(led, ledBright);
 // tone(piezo,frequencyPiezo, 1000);
 tone(piezo,200,1000);
  }
 else
  if(potValue < 408){
  analogWrite(led, ledBright);
  tone(piezo,400,1000);
  }
  else
  if(potValue < 612){
  analogWrite(led, ledBright);
  tone(piezo,800,1000);
  }
  else
  if(potValue < 818){
  analogWrite(led, ledBright);
  tone(piezo,1600,1000);
  }
  else 
  if (potValue < 1020){
  analogWrite(led, ledBright);
  tone(piezo,2000,1000);
  
  }
}

```

[Documentation](https://www.youtube.com/watch?v=maE1QTagoRo)