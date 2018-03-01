


`int ledPins[6] = {3, 5, 6, 9, 10, 11};`

`const int ledPin = 3;`

`int numOfTimes = 1;`

`void setup() {`
  `// put your setup code here, to run once:`

  `Serial.begin(9600);`

  `//Serial.print(ledPins[6]);`

  `for (int i = 0; i < 6; i = i + 1) {`
    `pinMode(ledPins[i], OUTPUT);`
  `}`
 `pinMode(ledPin, OUTPUT);`

`}`

`void loop() {`
  `// put your main code here, to run repeatedly:`

  `// blink some number of times with some delay`
  `/*`
    `for (int i = 1; i < numOfTimes; i++) {`
      `digitalWrite(ledPins[0], HIGH);`
      `delay(1000 / numOfTimes);`
      `digitalWrite(ledPins[0], LOW);`
      `delay(1000 / numOfTimes);`
    `}`
  `*/`

  `blinkLED(numOfTimes, 1000 / numOfTimes);`

  `delay(500);`
  `Serial.println(numOfTimes);`
  `numOfTimes++;`


  `//int i=0;`
  `/*`
    `for (float j = 0.0; j < TWO_PI * 6; j = j + 0.01) {`
      `for (int i = 0; i < 6; i++) {`
        `//int thisFade = fadeAmount + i * 21;`
        `//thisFade = thisFade % 255;`
        `//  for (int thisFade = 0; thisFade < 255; thisFade++) {`
        `float thisFade = sin(i + (j * PI / 6)) * 127 + 128;`
        `analogWrite(ledPins[i], thisFade);`
  `*/`
  `/*`
    `Serial.print(i);`
    `Serial.print(" , ");`
    `Serial.println(thisFade);`
  `*/`
  `//}`
  `// digitalWrite(ledPins[i], LOW);`
  `//delay(5);`
  `//}`
  `//delay(-2);`
  `// }`


  `/*`
      `for (int i = 5; i > -1; i--) {`
      `digitalWrite(ledPins[i], HIGH);`
      `delay(200);`
      `digitalWrite(ledPins[i], LOW);`
    `}`
  `*/`
  `//i++;`

`}`

`void blinkLED(int numBlinks, int delayTime) {`
  `for (int i = 0; i < numBlinks; i++) {`
    `digitalWrite(ledPin, HIGH);`
    `delay(delayTime);`
    `digitalWrite(ledPin, LOW);`
    `delay(delayTime);`
  `}`
`}`


