LED Code:
```c++
 

// Global Variables in an array 
// The array is designed to save space and time
//in this case for naming the LEDs

int pins[] = { 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13 }; // arrays initialize at 0 so pin 2 is pin[0]and pin 13 is pi[11]

float delayTime = 100.0; // float makes delaytime a variable with a fractional value. allows for division without rounding

void setup() {
  // put your setup code here, to run once:

// for loop 
for(int i = 0; i < 11; i++){         // this is a loop and will repeat eight times
      pinMode(pins[i],OUTPUT);       // set each LED pin to output
  }                   

}

void loop() {
// put your main code here, to run repeatedly:
 
  unsigned long currentMillis = millis();  // Time keeping 
                                //Returns the number of milliseconds since the Arduino board began running the program
                                // unsigned long extends size variables for number storage, milliseconds add up quickly

  
  
  
  //lights should run for 20 and during those 20 secs they should change patterns 
  
  //If statement that if less than 5 secs have passed, turn on and off the leds 
  if(currentMillis < 5000){

    for(int i= 0; i < 11; i++){
       digitalWrite(pins[i], HIGH);  //Turns on LED #0 (connected to pin 2 )
        delay(delayTime);                //waits delayTime milliseconds

        digitalWrite(pins[i], LOW);  //Turns OFF LED #0 (connected to pin 2 )
      delay(delayTime);                //waits delayTime milliseconds
      }
        
  /*digitalWrite(pins[0], HIGH);  //Turns on LED #0 (connected to pin 2 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[1], HIGH);  //Turns on LED #1 (connected to pin 3 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[2], HIGH);  //Turns on LED #2 (connected to pin 4 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[3], HIGH);  //Turns on LED #3 (connected to pin 5 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[4], HIGH);  //Turns on LED #4 (connected to pin 6 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[5], HIGH);  //Turns on LED #5 (connected to pin 7 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[6], HIGH);  //Turns on LED #6 (connected to pin 8 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[7], HIGH);  //Turns on LED #7 (connected to pin 9 )
  delay(delayTime);                //waits delayTime milliseconds  
  digitalWrite(pins[8], HIGH);  //Turns on LED #8 (connected to pin 10 )
  delay(delayTime);                //waits delayTime milliseconds  
  digitalWrite(pins[9], HIGH);  //Turns on LED #9 (connected to pin 11 )
  delay(delayTime);                //waits delayTime milliseconds  
  digitalWrite(pins[10], HIGH);  //Turns on LED #10 (connected to pin 12 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[11], HIGH);  //Turns on LED #11 (connected to pin 13 )
  delay(delayTime);                //waits delayTime milliseconds   
    
  digitalWrite(pins[0], LOW);  //Turns OFF LED #0 (connected to pin 2 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[1], LOW);  //Turns OFF LED #1 (connected to pin 3 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[2], LOW);  //Turns OFF LED #2 (connected to pin 4 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[3], LOW);  //Turns OFF LED #3 (connected to pin 5 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[4], LOW);  //Turns OFF LED #4 (connected to pin 6 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[5], LOW);  //Turns OFF LED #5 (connected to pin 7 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[6], LOW);  //Turns OFF LED #6 (connected to pin 8 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[7], LOW);  //Turns OFF LED #7 (connected to pin 9 )
  delay(delayTime);                //waits delayTime milliseconds  
  digitalWrite(pins[8], LOW);  //Turns OFF LED #8 (connected to pin 10 )
  delay(delayTime);                //waits delayTime milliseconds  
  digitalWrite(pins[9], LOW);  //Turns OFF LED #9 (connected to pin 11 )
  delay(delayTime);                //waits delayTime milliseconds  
  digitalWrite(pins[10], LOW);  //Turns OFF LED #10 (connected to pin 12 )
  delay(delayTime);                //waits delayTime milliseconds
  digitalWrite(pins[11], LOW);  //Turns OFF LED #11 (connected to pin 13 )
  delay(delayTime);                //waits delayTime milliseconds */ 
  
  
  } 
  
  
  //Conditional && means and so this will only run after 5 secs have passed AND for 10 secs long.
  if(currentMillis > 5000 && currentMillis < 15000){ 


    for(int i= 11; i >= 0; i--){
       digitalWrite(pins[i], HIGH);  //Turns on LED #0 (connected to pin 2 )
        delay(delayTime/2);                //waits delayTime milliseconds

        digitalWrite(pins[i], LOW);  //Turns OFF LED #0 (connected to pin 2 )
      delay(delayTime/2);                //waits delayTime milliseconds
      }

    
  /*digitalWrite(pins[11], HIGH);  //Turns on LED #0 (connected to pin 2 )
  delay(delayTime/2);                //waits delayTime milliseconds divided by 2 they should power on faster
  digitalWrite(pins[10], HIGH);  //Turns on LED #1 (connected to pin 3 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[9], HIGH);  //Turns on LED #2 (connected to pin 4 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[8], HIGH);  //Turns on LED #3 (connected to pin 5 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[7], HIGH);  //Turns on LED #4 (connected to pin 6 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[6], HIGH);  //Turns on LED #5 (connected to pin 7 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[5], HIGH);  //Turns on LED #6 (connected to pin 8 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[4], HIGH);  //Turns on LED #7 (connected to pin 9 )
  delay(delayTime/2);                //waits delayTime milliseconds  
  digitalWrite(pins[3], HIGH);  //Turns on LED #8 (connected to pin 10 )
  delay(delayTime/2);                //waits delayTime milliseconds  
  digitalWrite(pins[2], HIGH);  //Turns on LED #9 (connected to pin 11 )
  delay(delayTime/2);                //waits delayTime milliseconds  
  digitalWrite(pins[1], HIGH);  //Turns on LED #10 (connected to pin 12 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[0], HIGH);  //Turns on LED #11 (connected to pin 13 )
  delay(delayTime/2);                //waits delayTime milliseconds   
    
  digitalWrite(pins[0], LOW);  //Turns OFF LED #0 (connected to pin 2 )
  delay(delayTime/2);                //waits delayTime milliseconds divided by 2 should power off faster
  digitalWrite(pins[1], LOW);  //Turns OFF LED #1 (connected to pin 3 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[2], LOW);  //Turns OFF LED #2 (connected to pin 4 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[3], LOW);  //Turns OFF LED #3 (connected to pin 5 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[4], LOW);  //Turns OFF LED #4 (connected to pin 6 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[5], LOW);  //Turns OFF LED #5 (connected to pin 7 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[6], LOW);  //Turns OFF LED #6 (connected to pin 8 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[7], LOW);  //Turns OFF LED #7 (connected to pin 9 )
  delay(delayTime/2);                //waits delayTime milliseconds  
  digitalWrite(pins[8], LOW);  //Turns OFF LED #8 (connected to pin 10 )
  delay(delayTime/2);                //waits delayTime milliseconds  
  digitalWrite(pins[9], LOW);  //Turns OFF LED #9 (connected to pin 11 )
  delay(delayTime/2);                //waits delayTime milliseconds  
  digitalWrite(pins[10], LOW);  //Turns OFF LED #10 (connected to pin 12 )
  delay(delayTime/2);                //waits delayTime milliseconds
  digitalWrite(pins[11], LOW);  //Turns OFF LED #11 (connected to pin 13 )
  delay(delayTime/2);                //waits delayTime milliseconds       
     
    }

     
    
    
    
    //commented out because it creates lag in the loop
    // else states that if none of the conditions are met this will happen
    /*else{
      // should power down all the leds 
         digitalWrite(pins[0], LOW);  //Turns OFF LED #0 (connected to pin 2 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[1], LOW);  //Turns OFF LED #1 (connected to pin 3 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[2], LOW);  //Turns OFF LED #2 (connected to pin 4 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[3], LOW);  //Turns OFF LED #3 (connected to pin 5 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[4], LOW);  //Turns OFF LED #4 (connected to pin 6 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[5], LOW);  //Turns OFF LED #5 (connected to pin 7 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[6], LOW);  //Turns OFF LED #6 (connected to pin 8 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[7], LOW);  //Turns OFF LED #7 (connected to pin 9 )
  delay(delayTime*2);                //waits delayTime milliseconds  
  digitalWrite(pins[8], LOW);  //Turns OFF LED #8 (connected to pin 10 )
  delay(delayTime*2);                //waits delayTime milliseconds  
  digitalWrite(pins[9], LOW);  //Turns OFF LED #9 (connected to pin 11 )
  delay(delayTime*2);                //waits delayTime milliseconds  
  digitalWrite(pins[10], LOW);  //Turns OFF LED #10 (connected to pin 12 )
  delay(delayTime*2);                //waits delayTime milliseconds
  digitalWrite(pins[11], LOW);  //Turns OFF LED #11 (connected to pin 13 )
  delay(delayTime*2);                //waits delayTime milliseconds     
      
      
      
      }*/

    }
      //random function randomly picks a number from the pins array to turn off or on the led lights 
  if(currentMillis > 15000 && currentMillis < 25000){
  
  digitalWrite(pins[random(0,11)], HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);                       // wait for a second
  digitalWrite(pins[random(0,11)], LOW);    // turn the LED off by making the voltage LOW
  delay(100);                       
    
    }
  
  
}


```




[Leds](https://www.youtube.com/watch?v=QHGAE7Rz61c)