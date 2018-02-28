```c++

int led1Pin=6;//The first LED connected to pin 6 on the micro-controller
int led2Pin=5;//The second LED connected to pin 5 on the micro-controller
int led3Pin=3;//The third LED connected to pin 3 on the micro-controller
int pot1Pin=0;//The potentiometer is connected to pin A0 on the micro-controller
int pot2Pin=1;//It is also connected to pin A1
int pot3Pin=2;// And lastly also on pin A2


void setup() {
  // put your setup code here, to run once:
  pinMode(led1Pin, OUTPUT);//The led will recieve inputs from the potentiometer
  pinMode(led3Pin, OUTPUT);//The led will recieve inputs from the potentiometer
  pinMode(led2Pin, OUTPUT);//The led will recieve inputs from the potentiometer

  pinMode(pot1Pin, INPUT);//This pin will recieve an input from the potentiometer
  pinMode(pot2Pin, INPUT);//This pin will recieve an input from the potentiometer
  pinMode(pot3Pin, INPUT);//This pin will recieve an input from the potentiometer
}

void loop() {
  // put your main code here, to run repeatedly:
  int pot1Value = analogRead(pot1Pin);//The value of the potentiometer on A0 is recieved by reading the current value of A0(based on the direction the potentiometer is being turned at the given time) 
  int pot2Value = analogRead(pot2Pin);//The value of the potentiometer on A1 is recieved by reading the current value of A1(based on the direction the potentiometer is being turned at the given time) 
  int pot3Value = analogRead(pot3Pin);//The value of the potentiometer on A2 is recieved by reading the current value of A3(based on the direction the potentiometer is being turned at the given time) 
  analogWrite(led1Pin, pot1Value/4);//This value is then divided by 4(dim effect) and sent to the first LED pin
  analogWrite(led2Pin, pot2Value/4);//This value is then divided by 4(dim effect) and sent to the first LED pin
  analogWrite(led3Pin, pot3Value/4);//This value is then divided by 4(dim effect) and sent to the first LED pin
 
```