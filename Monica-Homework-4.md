[Video](https://www.youtube.com/watch?v=JfhGl1VsTvs).
```c++

int ledPin1 = 8;
int ledPin2 = 9;
int ledPin3 = 10;
int brightness = 0;
int potPin=A0;


void setup() {
  pinMode(8, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);

}
void loop() {
  brightness = analogRead(potPin) /4;
  analogWrite(ledPin1,  brightness);
  

  brightness = analogRead(potPin) /7;
  analogWrite(ledPin2, brightness);
  
   brightness = analogRead(potPin) /20;
  analogWrite(ledPin3, brightness); 
  
}