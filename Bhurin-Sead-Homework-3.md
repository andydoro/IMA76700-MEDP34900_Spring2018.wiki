[Homework 3 Video](https://www.youtube.com/watch?v=EiCILJqDA9E)

``` C++
const int buzzer = 3;
int ledPins[]= {5,6,7,8,9,10,11,12,13};
int delayTime = 50;

void setup() {
  Serial.begin(9600);
  pinMode(buzzer, OUTPUT);
  for(int i = 0; i < 9; i++){
    pinMode(ledPins[i],OUTPUT);
  }
}

void loop() {
  int sensorValue = analogRead(A0);
  int sensorMap = sensorValue;
  sensorMap = map(sensorMap,0,1020,50,5000);
  if(sensorValue == 0){
      noTone(buzzer);
    }
  else{
    tone(buzzer,sensorMap);
  }
  if(sensorValue > 0){
    digitalWrite(ledPins[1],HIGH);
  }
  else{
    digitalWrite(ledPins[1],LOW);
  }
  if(sensorValue > 127){
    digitalWrite(ledPins[2],HIGH);
  } 
  else{
    digitalWrite(ledPins[2],LOW);
  }
  if(sensorValue > 250){
    digitalWrite(ledPins[3],HIGH);
  }
  else{
    digitalWrite(ledPins[3],LOW);
  }
  if(sensorValue > 380){
    digitalWrite(ledPins[4],HIGH);
  } 
  else{
    digitalWrite(ledPins[4],LOW);
  }
  if(sensorValue > 500){
    digitalWrite(ledPins[5],HIGH);
  }
  else{
    digitalWrite(ledPins[5],LOW);
  }
  if(sensorValue > 625){
    digitalWrite(ledPins[6],HIGH);
  } 
  else{
    digitalWrite(ledPins[6],LOW);
  }
  if(sensorValue > 770){
    digitalWrite(ledPins[7],HIGH);
  }
  else{
    digitalWrite(ledPins[7],LOW);
  }
  if(sensorValue > 890){
    digitalWrite(ledPins[8],HIGH);
  } 
  else{
    digitalWrite(ledPins[8],LOW);
  }
  if(sensorValue > 1016){
    digitalWrite(ledPins[1],HIGH);
    digitalWrite(ledPins[2],HIGH);
    digitalWrite(ledPins[3],HIGH);
    digitalWrite(ledPins[4],HIGH);
    digitalWrite(ledPins[5],HIGH);
    digitalWrite(ledPins[6],HIGH);
    digitalWrite(ledPins[7],HIGH);
    digitalWrite(ledPins[8],HIGH);
    tone(buzzer, sensorMap, delayTime);
    delay(delayTime);
    digitalWrite(ledPins[1],LOW);
    digitalWrite(ledPins[2],LOW);
    digitalWrite(ledPins[3],LOW);
    digitalWrite(ledPins[4],LOW);
    digitalWrite(ledPins[5],LOW);
    digitalWrite(ledPins[6],LOW);
    digitalWrite(ledPins[7],LOW);
    digitalWrite(ledPins[8],LOW);
    delay(delayTime);
    noTone(buzzer);
  }

  //Serial.println(sensorValue);
  //delay(200);

}
```