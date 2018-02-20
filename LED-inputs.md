```c#

int potPin = 0;
int pins[] = {5, 6, 9, 10, 11};
const int  buttonPin = 2;

  
int brightness = 0;  
int potReading;  


int buttonPushCounter = 0;   // counter for the number of button presses
int buttonState = 0;         // current state of the button
int lastButtonState = 0;



void setup() {  
  // put your setup code here, to run once:
  for(int i = 0; i < 5; i++){  
    pinMode(pins[i], OUTPUT);  
      
  }

 pinMode(buttonPin, INPUT);


  
  //digitalWrite(ledPin, LOW);  
  Serial.begin(9600);  
}  

void loop() {  
  // put your main code here, to run repeatedly:

  potReading = analogRead(potPin);  

  brightness = potReading / 4;  

  analogWrite(pins[2], brightness);  

  Serial.print("raw: ");  
  Serial.println(potReading);  
  Serial.println(brightness);  
  delay(0);  


buttonState = digitalRead(buttonPin);

  // compare the buttonState to its previous state
  if (buttonState != lastButtonState) {
    // if the state has changed, increment the counter
    if (buttonState == HIGH) {
      // if the current state is HIGH then the button went from off to on:
      buttonPushCounter++;
      Serial.println("on");
      Serial.print("number of button pushes: ");
      Serial.println(buttonPushCounter);
    } else {
      // if the current state is LOW then the button went from on to off:
      Serial.println("off");
    }
    // Delay a little bit to avoid bouncing
    delay(5);
  }
  // save the current state as the last state, for next time through the loop
  lastButtonState = buttonState;


  // turns on the LED every four button pushes by checking the modulo of the
  // button push counter. the modulo function gives you the remainder of the
  // division of two numbers:
  
  /*if(brightness >= 200){
      
      digitalWrite(pins[1], HIGH);
      }
      else{
    
       digitalWrite(pins[1], LOW);
      }*/
  
  
  
    if (buttonPushCounter % 2 == 0 &&  brightness > 0 && brightness < 64) {
      digitalWrite(pins[0], HIGH);
      }
      else {
      digitalWrite(pins[0], LOW);
    }

    /*if(brightness == 64){ 
      buttonPushCounter = 0;
      buttonState = LOW;
    }*/

    if (buttonPushCounter % 3 == 0 &&  brightness > 64 && brightness < 127) {
      digitalWrite(pins[1], HIGH);
      }
      else {
      digitalWrite(pins[1], LOW);
    }

  
  if (buttonPushCounter % 2 == 0 &&  brightness > 128 && brightness < 191) {
      digitalWrite(pins[3], HIGH);
      }
      else {
      digitalWrite(pins[3], LOW);
    }


  if (buttonPushCounter % 3 == 0 &&  brightness > 192 && brightness <= 255) {
      digitalWrite(pins[4], HIGH);
      }
      else {
      digitalWrite(pins[4], LOW);
    }


  


}

  

```


[Video](https://www.youtube.com/watch?v=3s8cdVXITvg)