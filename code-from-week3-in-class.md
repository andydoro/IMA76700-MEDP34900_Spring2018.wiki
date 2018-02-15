```c++
int potPin = 0;  
int ledPin = 9;  
int brightness = 0;  
int potReading;  

void setup() {  
  // put your setup code here, to run once:  
  pinMode(ledPin, OUTPUT);  
  //pinMode(potPin, INPUT);  
  
  //digitalWrite(ledPin, LOW);  
  Serial.begin(9600);  
}  

void loop() {  
  // put your main code here, to run repeatedly:

  potReading = analogRead(potPin);  

  brightness = potReading / 4;  

  analogWrite(ledPin, brightness);  

  Serial.print("raw: ");  
  Serial.println(potReading);  
  Serial.println(brightness);  
  delay(200);  


  // blink LED
  /*
    digitalWrite(13, HIGH); // turn LED on  
    delay(100); // wait  
    digitalWrite(13, LOW); // turn LED off  
    delay(100);   

  */
  /*
    if (digitalRead(buttonPin) == LOW) { // button is pressed
    brightness = brightness + 5; //increment brightness
    //brightness++;
    if (brightness > 255) {
      brightness = 0;
    }
    analogWrite(ledPin, brightness);
    delay(100);
    //digitalWrite(ledPin, HIGH);
    } else { // button not pressed
    digitalWrite(ledPin, LOW);
    }
  */




}