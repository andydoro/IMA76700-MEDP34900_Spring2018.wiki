```c++

//https://youtu.be/JySH2QfVWAY

int buttonPin = 2;
int buttonPin2 = 3;
int ledPin = 9;
int buttonState;
int buttonState2;
int br = 0;


void setup() {
  pinMode(ledPin, OUTPUT);
  
  
  }


void loop() {
  buttonState = digitalRead(buttonPin);
  buttonState2 = digitalRead(buttonPin2);
  if (buttonState == LOW) {
    digitalWrite(ledPin, HIGH);
    delay(buttonState);
    
  }
  if (buttonState2 == LOW) {
    br++;
    delay(10);
  }
  if (buttonState2 == HIGH) {
    br--;
    delay(10);
  }
  br = constrain(br,0,255);
  analogWrite(ledPin,br);


  
  

}