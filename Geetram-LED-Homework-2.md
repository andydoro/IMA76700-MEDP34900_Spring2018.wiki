#Geetram's LED code

```c++

void setup() {
   // put your setup code here, to run once:
  // Three lights will be used, 2,3,and 4, 
  //2=red light
  //3=blue light
  //4=white light
  //each light is connected the respetive slot on the microcontroller
  pinMode(2, OUTPUT);//red
  pinMode(3, OUTPUT);//blue
  pinMode(4, OUTPUT);//white
}

void loop() {
  // put your main code here, to run repeatedly:
  // A not too slow on and off rotation of all three lights
  
  //RED
  digitalWrite(2, HIGH);//on
  delay(300);
  digitalWrite(2, LOW);//off
  delay(500);
 
  //BLUE
  digitalWrite(3, HIGH);//on
  delay(300);
  digitalWrite(3, LOW);//off
  delay(500);
 
  //WHITE
  digitalWrite(4, HIGH);//on
  delay(300);
  digitalWrite(4, LOW);//off
  delay(500);
  
  //The lights will now blink twice each AFTER THE FIRST SECTION ABOVE RUNS
  
  //RED
  digitalWrite(2, HIGH);//on
  delay(100);
  digitalWrite(2, LOW);//off
  delay(100);
   digitalWrite(2, HIGH);//on
  delay(100);
  digitalWrite(2, LOW);//off
  delay(100);
  
  //BLUE
  digitalWrite(3, HIGH);//on
  delay(100);
  digitalWrite(3, LOW);//off
  delay(100);
 digitalWrite(3, HIGH);//on
  delay(100);
  digitalWrite(3, LOW);//off
  delay(100);
  
  //WHITE
 digitalWrite(4, HIGH);//on
  delay(100);
  digitalWrite(4, LOW);//off
  delay(100);
  digitalWrite(4, HIGH);//on
  delay(100);
  digitalWrite(4, LOW);//off
  delay(100);
  
  //The lights will blink four times and even faster AFTER THE SECOND SECTION ABOVE RUNS
  
  //RED
  digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
  digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
  
  //BLUE
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
 
  //WHITE
 digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);
   digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);
  digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);
   digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);

  //The blue BLUE light will now blink fast 8x
  //This is meant to indicate that the light pattern should reverse after these 8 blinks are done

  //BLUE
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(200);//increased the delay on the last time it blinks

  //The lights will now blink from the WHITE light first, at a steady rotation from WHITE to RED(same as section one did, but reverse)

  //WHITE
  digitalWrite(4, HIGH);//on
  delay(300);
  digitalWrite(4, LOW);//off
  delay(500);

   //BLUE
  digitalWrite(3, HIGH);//on
  delay(300);
  digitalWrite(3, LOW);//off
  delay(500);

  //RED
  digitalWrite(2, HIGH);//on
  delay(300);
  digitalWrite(2, LOW);//off
  delay(500);

  //The lights will blink twice, starting from White to Red(reverse of section two)

  //WHITE
 digitalWrite(4, HIGH);//on
  delay(100);
  digitalWrite(4, LOW);//off
  delay(100);
  digitalWrite(4, HIGH);//on
  delay(100);
  digitalWrite(4, LOW);//off
  delay(100);

   //BLUE
  digitalWrite(3, HIGH);//on
  delay(100);
  digitalWrite(3, LOW);//off
  delay(100);
 digitalWrite(3, HIGH);//on
  delay(100);
  digitalWrite(3, LOW);//off
  delay(100);

   //RED
  digitalWrite(2, HIGH);//on
  delay(100);
  digitalWrite(2, LOW);//off
  delay(100);
   digitalWrite(2, HIGH);//on
  delay(100);
  digitalWrite(2, LOW);//off
  delay(100);

  //The lights will now blink four times starting from WHITE to RED)(reverse of section three

  //WHITE
 digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);
   digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);
  digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);
   digitalWrite(4, HIGH);//on
  delay(50);
  digitalWrite(4, LOW);//off
  delay(50);

  //BLUE
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);

  //RED
  digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
  digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(2, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);

  //The blue BLUE light will now blink fast 8x
  //This is meant to indicate that the light pattern should reverse after these 8 blinks are done

  //BLUE
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(2, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
  digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(50);
   digitalWrite(3, HIGH);//on
  delay(50);
  digitalWrite(3, LOW);//off
  delay(200);//increased the delay on the last time it blinks
}