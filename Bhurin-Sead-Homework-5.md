[Homework Video 5](https://youtu.be/_hv1M_jCGx4)

```C++
int ledPin[] = {3,5,6,8,9,10,11};
int soundBrightness;

void setup() {
  for (int i = 0; i<7; i++){
    pinMode(ledPin[i],OUTPUT);
  }
  for (int i = 0; i<7; i++){
    digitalWrite(ledPin[i],HIGH);
    delay(150);
  }
  for (int i = 0; i<4; i++){
    for (int i = 0; i<7; i++){
      digitalWrite(ledPin[i],LOW);
    }
    delay(500);
    for (int i = 0; i<7; i++){
      digitalWrite(ledPin[i],HIGH);
    }
    delay(500);
  }
  for (int i = 0; i<7; i++){
    digitalWrite(ledPin[i],LOW);
  }
  Serial.begin(9600);
}

void loop() {

  if (Serial.available()){
    soundBrightness = Serial.read();
 
    digitalWrite(ledPin[3],HIGH);

    for(int i = 0; i<3; i++){
      analogWrite(ledPin[i],soundBrightness);
    }
    for(int i = 4; i<7; i++){
      analogWrite(ledPin[i],soundBrightness);
    }
    
  }

}
```