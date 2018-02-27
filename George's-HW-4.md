[Photo Sensor Video](https://youtu.be/T2CQL5MG9jg)

[Potentiometer Video](https://youtu.be/OPP4rXD8H5A)
```C++

int sensorPin1 = A0; // select the input for the Potentiometer
int lightPin = A1;    // select the input pin for the Photo Sensor
int ledPin1 = 9;      // select the pin for the LED
int ledPin2 = 10;
int sensorValue = 0;  // variable to store the value coming from the sensor
int lightlevel;  
void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin1, OUTPUT);
  pinMode(ledPin2, OUTPUT);
}
 
void loop() {

  int value = analogRead(sensorPin1) / 4; //Potentiometer reading value
  analogWrite(ledPin1, value);

  int lightLevel = analogRead(lightPin);    //Photo Sensor reading value
  lightlevel = map(lightLevel, 0, 700, 0, 255);  //Reading Constraints
  analogWrite(ledPin2, lightLevel);
```