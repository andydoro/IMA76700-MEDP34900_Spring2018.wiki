Code: 
const int button1 = 2;
const int button2 = 3;
const int ledPin1 = 13;
const int ledPin2 = 12;
int buttonState1 = 0;
int buttonState2 = 0;

void setup() {
// put your setup code here, to run once:
pinMode (ledPin1, OUTPUT);
pinMode (ledPin2, OUTPUT);
pinMode (button1, INPUT);
//video: https://vimeo.com/257081888

pinMode (button2, INPUT);
}

void loop() {
buttonState1 = digitalRead (button1);
buttonState2 = digitalRead (button2);
if (buttonState1 == LOW) {
digitalWrite(ledPin1, HIGH);
} else {
digitalWrite(ledPin1, LOW);
}
if (buttonState2 == LOW) {
digitalWrite(ledPin2, HIGH);
} else {
digitalWrite(ledPin2, LOW);
}
}