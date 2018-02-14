//LED Pin Variables

`int ledPins[] = {2,3,4,5,6,7,8,9};` 
  
                                    //An array to hold the pin each LED is connected to
                                   //i.e. LED #0 is connected to pin 2, LED #1, 3 and so on
                                   //to address an array use ledPins[0] this would equal 2
                                   //and ledPins[7] would equal 9

void setup()
{
   
for(int i = 0; i < 8; i++){         
      pinMode(ledPins[i],OUTPUT);
  }                                  
}

                    //Set each pin connected to an LED to output mode (pulling high (on) or low (off)
                    //this is a loop and will repeat eight times
                    //we use this to set each LED pin to output
                    //the code this replaces is below


void loop()                    
{
  inAndOut();               
                           
  oneAfterAnotherLoop();    
                             
  oneOnAtATime();          
                             
                              
}

                             // run over and over again

                             //lights the two middle LEDs then moves them out then back 
                             //in again
                             //does the same as oneAfterAnotherNoLoop but with 
                             //much less typing
                             //this will turn one LED on then turn the next one
                             //on turning the 
                             //former off (one LED will look like it is scrolling 
                             //along the line

void oneAfterAnotherLoop(){
  int delayTime = 100; 
                       
 

  for(int i = 0; i <= 7; i++){
    digitalWrite(ledPins[i], HIGH);  
     analogWrite(ledPins[i], 100);    
     delay(delayTime);                
  }                                
                                     
 

  for(int i = 7; i >= 0; i--){  
    digitalWrite(ledPins[i], LOW);  
    delay(delayTime);                
  }                                  
                                     
                                     
                                     
}
  



[LED Video Test](https://youtu.be/cjCTGDkoG34)