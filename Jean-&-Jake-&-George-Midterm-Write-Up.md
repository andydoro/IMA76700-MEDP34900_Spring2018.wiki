List of Materials:

Board: Arduino UNO
* Standard LCD Screen 16x2
* 8 x Pushbutton 12mm
* 1 x Piezo Buzzer
* 1 x Potentiometer 
* Jumper wires 
* Breadboard
* Resistors 

***
We'll be building a fun little Arduino piano. It'll be an 8-button piano that anybody can fun making music with it. It'll also have an LCD screen that will visually display the notes you are playing based on what buttons you press. The LCD screen will also have pre-programmed songs that the piano can play by itself.

The device is designed to be easy to use. Any user can simply start playing it with just a push of a button. They'll get audio and visual feedback from the buzzer and LCD screen and know what this device is.

Each of our 8 buttons will have a specific note/frequency programmed to be played by the Piezo buzzer when pressed. The potentiometer will be able to adjust the volume and or change the set of notes for the set of buttons. The LCD screen will be able to display what note/frequency is being played. You'll also be able to use the LCD screen to play a pre-programmed song that is stored in its memory. A button and an LED will help the user know that they are controlling the LCD screen properly.

We wanted to create a fun and interactive project that once built, will let our users have fun and express themselves with music. Each of us pitched an idea and then combined it into creating an Arduino piano. People can play it and have fun making music while others can listen to it and enjoy songs that users create on it.  

***
Here's are draft code. We managed to get the code for the piano to work but we still need to figure out in getting the LCD screen to be able to read and display inputs of notes and pre programmed songs to be played. 

```C++


// Music Note Keys - Set frequency values
int notes[] = {262, 294, 330, 349, 392, 440, 494}; // Set notes C, D, E, F, G, A, B




void setup() {
  
  Serial.begin(9600);
  
  lcd.begin(16, 2);
  pinMode(LCDswitchPin, INPUT);
  pinMode(blueLED, OUTPUT);
  digitalWrite(blueLED, LOW); // LED stays off while piano keys are on
  

} 

void loop() {
  
  LCDswitchState = digitalRead(LCDswitchPin);
  int keyVal = analogRead(A0);
  Serial.println(keyVal);
  lcd.noDisplay();
  digitalWrite(blueLED, LOW); // Turn LED back off every time main loop starts
  


// START "LCDstart" WHEN MENU BUTTON IS PUSHED 

    if (LCDswitchState == HIGH)  {
      digitalWrite(blueLED, HIGH); // Turn LED on to show piano keys are disabled and device is in "menu mode"
      lcd.display();
      lcd.clear();
      LCDstart();
      }
   
   

  
  

////// KEYBOARD NOTES


  if(keyVal == 1023)  {
    tone(8, notes[0]); // C
    } // end if
    
        else if(keyVal >= 990 & keyVal <=1010)  {
          tone(8, notes[1]); // D
          } // end else if
    
        else if(keyVal >= 960 && keyVal <= 980)  {
          tone(8, notes[2]); // E
          } // end else if
        
        else if(keyVal >= 900 && keyVal <= 945)  {
          tone(8, notes[3]); // F
          } // end else if
        
        else if(keyVal >= 650 && keyVal <= 710)  {
          tone(8, notes[4]); // G
          } // end else if
        
        else if(keyVal >= 500 && keyVal <= 550)  {
          tone(8, notes[5]); // A
          } // end else if
        
        else if(keyVal >= 5 && keyVal <= 10)  {
          tone(8, notes[6]); // B
          } // end else if
        
        else if(keyVal <= 1)  { // if no switch is pressed, do not play tone
          noTone(8);
          } // end else if

} 
```
***