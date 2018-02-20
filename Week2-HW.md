
```c++
//what I wanted to do is do the car's sliding led followed by a beat in the theme song
//video documentation: https://www.youtube.com/edit?o=U&video_id=gCEWEIbwzg0



int ledPins[] = {2,3,4,5,6}; //pins
int counter = 0; //sliding forward counter
int rev = 4; // how to reverse the counter
int slip = 0; // how to signal when to do the next function


void setup() {
 for(int i = 0; i < 8; i++) //setup for pins
 {  
     pinMode(ledPins[i],OUTPUT);
 }
}

void loop() {
  slide();
  flashes();

}

void slide(){
  while(slip < 3 ){
    if(counter < 4){
      digitalWrite(ledPins[counter], HIGH);
      delay(150);
      digitalWrite(ledPins[counter], LOW);
      counter += 1;
    }
    else{
      if (rev >0){
        digitalWrite(ledPins[rev], HIGH);
        delay(150);
        digitalWrite(ledPins[rev], LOW);
        rev -= 1;
        }
      else{
        counter -=4;
        rev +=4;
        slip+=1;
        
        }   
    }
  }
   
  
}

void flashes(){
  if (slip = 3){
    for(int n = 0; n < 3; n++){
      digitalWrite(ledPins,HIGH);
      delay(100);
      digitalWrite(ledPins,LOW);
      delay(100);
      digitalWrite(ledPins,HIGH);
      delay(100);
      digitalWrite(ledPins,LOW);
      delay(200);
    }
    
    delay(1000);
    
    for(int n = 0; n < 2; n++){
      digitalWrite(ledPins,HIGH);
      delay(100);
      digitalWrite(ledPins,LOW);
      delay(100);
      digitalWrite(ledPins,HIGH);
      delay(100);
      digitalWrite(ledPins,LOW);
      delay(1000);
      
      
    }
    slip -=3;
  
  }
  
     


}
