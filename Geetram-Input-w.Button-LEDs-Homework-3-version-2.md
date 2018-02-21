```c++

int ledPin1=10; //LED 1 which is on slot 10 of the micro-controller
int ledPin2=11; //LED 2 whih is on slot 11 of the micro-controller
int ledPin3=12; //LED 3 which is on slot 12 of the micro-controller
int keyPin=2; //the pushbutton is connected to digital slot 2 on the micro-controller

boolean ledOn=false;

void setup() {
  // put your setup code here, to run once:
pinMode(ledPin1,OUTPUT);//LED 1 is an output
pinMode(ledPin2,OUTPUT);//LED 2 is an output
pinMode(ledPin3,OUTPUT);//LED 3 is an output
pinMode(keyPin,INPUT);//The button connected to slot 2 is the input
}

void loop() {
  // put your main code here, to run repeatedly:
  int keyState=digitalRead(keyPin);
  if(keyState==0)
  {
    ledOn=!ledOn;//led off
    digitalWrite(ledPin1,ledOn);
    delay(200);
    digitalWrite(ledPin2,ledOn);
    delay(200);
    digitalWrite(ledPin3,ledOn);
    delay(200);
  }

}


```