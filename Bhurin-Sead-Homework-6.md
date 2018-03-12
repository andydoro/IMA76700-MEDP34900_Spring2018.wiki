[Homework 6 Video](https://youtu.be/aMYokKfm7m0)

```C++
int data = 2; 
int clock = 3;
int latch = 4;
int mspRead;
int delayTime = 100;
int binaryCounter;
int delayFlip = 30;
                        
void setup()
{
  pinMode(data, OUTPUT);
  pinMode(clock, OUTPUT);  
  pinMode(latch, OUTPUT);  
  binaryCounter = 1;
  for(int i = 0; i<8; i++){
    digitalWrite(latch, LOW);
    shiftOut(data, clock, MSBFIRST, binaryCounter);
    digitalWrite(latch, HIGH);
    delay(250);
    binaryCounter = binaryCounter*2;
  }
  digitalWrite(latch, LOW);
  shiftOut(data, clock, MSBFIRST, B00000000);
  digitalWrite(latch, HIGH);
  Serial.begin(9600);
}

void loop(){
  if (Serial.available()){
    int mspRead = Serial.read();
    binaryCounter = 1;
    
    if(mspRead == 1){
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 1);
      digitalWrite(latch, HIGH);
    }
    
    if(mspRead == 2){
      for (int j=0; j<2; j++){
        digitalWrite(latch, LOW);
        shiftOut(data, clock, MSBFIRST, binaryCounter);
        digitalWrite(latch, HIGH);
        delay(delayFlip);
        binaryCounter = binaryCounter*2;
      }
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 2);
      digitalWrite(latch, HIGH);
    }

    if(mspRead == 3){
      for (int j=0; j<3; j++){
        digitalWrite(latch, LOW);
        shiftOut(data, clock, MSBFIRST, binaryCounter);
        digitalWrite(latch, HIGH);
        delay(delayFlip);
        binaryCounter = binaryCounter*2;
      }
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 4);
      digitalWrite(latch, HIGH);
    }
    
    if(mspRead == 4){
      for (int j=0; j<4; j++){
        digitalWrite(latch, LOW);
        shiftOut(data, clock, MSBFIRST, binaryCounter);
        digitalWrite(latch, HIGH);
        delay(delayFlip);
        binaryCounter = binaryCounter*2;
      }
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 8);
      digitalWrite(latch, HIGH);
    }
    
    if(mspRead == 5){
      for (int j=0; j<5; j++){
        digitalWrite(latch, LOW);
        shiftOut(data, clock, MSBFIRST, binaryCounter);
        digitalWrite(latch, HIGH);
        delay(delayFlip);
        binaryCounter = binaryCounter*2;
      }
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 16);
      digitalWrite(latch, HIGH);
    }
    
    if(mspRead == 6){
      for (int j=0; j<6; j++){
        digitalWrite(latch, LOW);
        shiftOut(data, clock, MSBFIRST, binaryCounter);
        digitalWrite(latch, HIGH);
        delay(delayFlip);
        binaryCounter = binaryCounter*2;
      }
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 32);
      digitalWrite(latch, HIGH);
    }

    if(mspRead == 7){
      for (int j=0; j<7; j++){
        digitalWrite(latch, LOW);
        shiftOut(data, clock, MSBFIRST, binaryCounter);
        digitalWrite(latch, HIGH);
        delay(delayFlip);
        binaryCounter = binaryCounter*2;
      }
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 64);
      digitalWrite(latch, HIGH);
    }
    
    if(mspRead == 8){
      for (int j=0; j<8; j++){
        digitalWrite(latch, LOW);
        shiftOut(data, clock, MSBFIRST, binaryCounter);
        digitalWrite(latch, HIGH);
        delay(delayFlip);
        binaryCounter = binaryCounter*2;
      }
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 0);
      digitalWrite(latch, HIGH);
      digitalWrite(latch, LOW);
      shiftOut(data, clock, MSBFIRST, 128);
      digitalWrite(latch, HIGH);
    }    
  }
}