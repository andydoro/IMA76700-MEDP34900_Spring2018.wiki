```
c++
int potPin= A0;  //Declare potPin to be analog pin A0
int LEDPin= 9;  // Declare LEDPin to be arduino pin 9
int LEDPin2= 13; //Declare LEDPin2 to be arduino pin 13
int readValue;  // Use this variable to read Potentiometer
int writeValue; // Use this variable for writing to LED
 
void setup() {
  pinMode(potPin, INPUT);  //set potPin to be an input
  pinMode(LEDPin, OUTPUT); //set LEDPin to be an OUTPUT
  pinMode(LEDPin2, OUTPUT); //set LEDPin2 to be an OUTPUT
}
 
void loop() {
  
 readValue = analogRead(potPin);  //Read the voltage on the Potentiometer
 writeValue = (255./1023.) * readValue; //Calculate Write Value for LED
 analogWrite(LEDPin, writeValue);      //Write to the LED
 int potValue = analogRead(A0);
 digitalWrite(13,HIGH);
 delay(potValue);
 digitalWrite(13,LOW);
 delay(potValue);
 

 
}
```
(video link) [https://www.youtube.com/watch?v=Jl4R3GIEERs]