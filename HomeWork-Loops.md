```c++

 
//LED Pin Variables
const int ledPins[] = {2,9,3,8,4,7,5,6}; //An array 
                            
int buttonstate = 0;

int numOfTimes =3;


void setup()
{
  
  
  for(int i = 0; i < 8; i++){        
      pinMode(ledPins[i],OUTPUT); 
  }        
pinMode(ledPins, OUTPUT);
}
 

  

 
 

void loop()  // run over and over again


   

   { for(int i = 0; i < 8; i++){        
      digitalWrite(ledPins[i],HIGH); 
      delay(100);
  }  

   for(int i = 0; i < 8; i++){        
      digitalWrite(ledPins[i],LOW); 
      delay(100);
  }  

  for(int i = 0; i < 5; i++){        
      digitalWrite(ledPins[6],HIGH); 
      delay(10);
  }  


    for(int i = 0; i < 5; i++){        
      digitalWrite(ledPins[6],HIGH); 
      delay(10);
  }  

   for(int i = 0; i < 8; i++){        
      digitalWrite(ledPins[6],LOW); 
      delay(10);
  }  

  
    for(int i = 0; i < 5; i++){        
      digitalWrite(ledPins[7],HIGH); 
      delay(10);
  }  

   for(int i = 0; i < 8; i++){        
      digitalWrite(ledPins[7],LOW); 
      delay(10);
  }  
         
}

 


 


