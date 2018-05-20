## Project Overview: ##
My final project was a portable gaming device with interactive sound. I want to create a cool touch screen game where is i can bring with me when i go outside. Unfortunately, I want it to make a ultra sonic sensor connecting to a buzz to play music but i couldn't get any coding working. So ,therefore a buzz sound was replaced. This buzz sound can key you off the screen when you're too close to the touch screen. The TFT LCD screen in connected to the mega uno , originally i want the buzz sounding to work with the flappy bird, But there was also problems with the coding. This is why i choose two uno for this portable screen interact. My ultimate goal is to make this flappy bird game have a sounding system. At first i tried many coding of the flappy bird , but none of the coding worked. finally i found one coding resources that actually worked. In the coding, i couldn't change some of the important aspect of the game, like the bird it self ,or the color of the background. It was more complex than i expected. I changed some of the words and color of the words in the game, so i make the game more mean or funnier. Anyone can play this game with an USB cable or without , because i added a battery around the board. 

**List of supplies:**

[TFT LCD screen](https://www.amazon.com/dp/B0722DPHN6/ref=sxbs_sxwds-stvpv2_3?pf_rd_m=ATVPDKIKX0DER&pf_rd_p=2708083022714283574&pd_rd_wg=LTUvy&pf_rd_r=N5VG8J13C3564991KHNB&pf_rd_s=desktop-sx-bottom-slot&pf_rd_t=301&pd_rd_i=B0722DPHN6&pd_rd_w=YooMH&pf_rd_i=tft+screen+arduino&pd_rd_r=3ff62d04-2574-4b57-a5c2-66a2b1b2d8a8&ie=UTF8&qid=1526831032&sr=3)

Elegoo UNO R3

[Mega UNO](https://www.amazon.com/Elegoo-EL-CB-003-ATmega2560-ATMEGA16U2-Arduino/dp/B01H4ZLZLQ/ref=pd_sim_328_3?_encoding=UTF8&pd_rd_i=B01H4ZLZLQ&pd_rd_r=6MXDW2HBDJA7N9TH295Y&pd_rd_w=GmPNH&pd_rd_wg=lBrql&psc=1&refRID=6MXDW2HBDJA7N9TH295Y)

small bread board

Buzzer

Ultrasonic sensor 


## Circuit Diagram:
![pic](https://user-images.githubusercontent.com/36018485/40280699-5ed50fba-5c25-11e8-9fc4-e15fc3365afd.jpg)


## Pictures:
![pic](https://user-images.githubusercontent.com/36018485/40280720-8db7270a-5c25-11e8-9ad0-cd8881818c88.jpeg)
![pic](https://user-images.githubusercontent.com/36018485/40280718-8d9ba804-5c25-11e8-9c71-14586d38b994.jpeg)
![pic](https://user-images.githubusercontent.com/36018485/40280717-8d9080be-5c25-11e8-9df8-5724e89b2f29.jpeg)
![pic](https://user-images.githubusercontent.com/36018485/40280719-8da7e254-5c25-11e8-9319-f8a4839de3c3.jpeg)

## LCD Code:
```C++
#include <SPFD5408_Adafruit_GFX.h>  
#include <SPFD5408_Adafruit_TFTLCD.h> 
#include <SPFD5408_TouchScreen.h>
#if defined(__SAM3X8E__)
    #undef __FlashStringHelper::F(string_literal)
    #define F(string_literal) string_literal
#endif


#define YP A3 
#define XM A2
#define YM 9 
#define XP 8  

// Calibrate values
#define TS_MINX 164
#define TS_MINY 140
#define TS_MAXX 962
#define TS_MAXY 905


TouchScreen ts = TouchScreen(XP, YP, XM, YM, 300);

#define LCD_CS A3
#define LCD_CD A2
#define LCD_WR A1
#define LCD_RD A0
// optional
#define LCD_RESET A4


#define  BLACK   0x0000
#define BLUE    0x001F
#define RED     0xF800
#define GREEN   0x07E0
#define CYAN    0x07FF
#define MAGENTA 0xF81F
#define YELLOW  0xFFE0
#define WHITE   0xFFFF


Adafruit_TFTLCD tft(LCD_CS, LCD_CD, LCD_WR, LCD_RD, LCD_RESET);

#define BOXSIZE 40
#define PENRADIUS 3
int oldcolor, currentcolor,sc,v=0,pv=0,i=0,j=0;
float a=0.5;

void setup(void) {
  Serial.begin(9600);
  Serial.println(F("Paint!"));
  
  tft.reset();



  tft.begin(0x9341); // SDFP5408

  tft.setRotation(135); 

  


  
  // Initial screen
   
   tft.fillScreen(CYAN);

    bird(0);
   
   tft.fillRect(0,20,tft.width(),3,BLACK);
   tft.fillRect(0,0,tft.width(),20,0xD78A);
   tft.setTextSize(2);
    tft.setCursor (tft.width()/3-10, 0);
   tft.setTextColor(BLACK);
   tft.print("Score :");
   tft.print(sc);

   tft.fillRect(0,tft.height()-33,tft.width(),8,0x3F30);
   tft.fillRect(0,tft.height()-25,tft.width(),25,0xD78A);
    tft.setCursor (60,tft.height()-20);
   tft.setTextColor(BLACK);
   tft.print("Zhi's FLAPPY DUCK ");

    tft.setCursor (30,135);
   tft.setTextColor(0xF080);
   tft.setTextSize(4);
   tft.print("TAP TO LOSE  ");
   waitOneTouch();

 tft.fillScreen(CYAN);
   tft.fillRect(0,0,tft.width(),20,0xD78A);
   tft.fillRect(0,tft.height()-25,tft.width(),25,0xD78A);
   bird(0);
   
  pinMode(13, OUTPUT);
}

#define MINPRESSURE 10
#define MAXPRESSURE 1000

void loop()
{
  digitalWrite(13, HIGH);
  TSPoint p = ts.getPoint();
  digitalWrite(13, LOW);

  // if sharing pins, you'll need to fix the directions of the touchscreen pins
  //pinMode(XP, OUTPUT);
  pinMode(XM, OUTPUT);
  pinMode(YP, OUTPUT);
  //pinMode(YM, OUTPUT);

 if (p.z > MINPRESSURE && p.z < MAXPRESSURE) {

    //p.x = map(p.y, TS_MINY, TS_MAXY, 0, tft.height());
    p.x = map(p.x, TS_MINX, TS_MAXX, 0, tft.width());
    // *** SPFD5408 change -- End
    p.y = map(p.y, TS_MINY, TS_MAXY, 0, tft.height());;
  if(p.x>0 && p.x<320 && p.y>0 && p.y<240)
      {
       // j=j-5;
       /* pv=v;
        v=v+(4*a*j);
        birdcyan(pv);
        bird(v);
        Serial.println(v);
        
       **/ 
       j=-8;
       /* if(v>=-34 && v<=-0){
        j=j-1;}
        else if(v>0 && v<20){
          j=j-2;}
           else if(v>=20 && v<40){
          j=j-5;}
          else if(v>=50 && v<70){
          j=j-8;}
          else if(v>=70 && v<85){
           j=j-10;}
           else if(v>=85 && v<100){
           j=j-15;}
           else if(v>=115){
           j=j-25;}
           else if(v>=100 && v<115){
           j=j-20;}*/
        /* pv=v;
   v=v+(4*a*j);
   birdcyan(pv);
   bird(v);*/
        }
  }

//for(int i=0;i<282;i++){

  
   tft.fillRect(tft.width()-40-(i*2),20,20,50,0xD78A);
   tft.fillRect(tft.width()-40-(i*2),165,20,50,0xD78A);
   
   tft.fillRect(tft.width()-20-(i*2),20,20,50,CYAN);
   tft.fillRect(tft.width()-20-(i*2),165,20,50,CYAN);
   
   //delay(1);
   tft.fillRect(0,0,20,tft.height(),0xD78A);
  //for(int i1=0;i1<4;i1++){
   pv=v;
   v=v+(4*a*j);
   birdcyan(pv);
   bird(v);
   j++;
 // }
   i++;
   
  Serial.println(v);
  //Serial.println(p.x);
  //Serial.print(" \t    ");
  //Serial.print(p.y);
    if(i==141 &&( v<=120|| v>-34 ||(280-(2*i)<106 && 280-(2*i)>70 && 57+v>73 && 93+v<165 ) ))
    i=0;
   else if((v>=122   || v<(-34) || (280-(2*i)<106 && 280-(2*i)>70 &&( 57+v<73 || 93+v>165 ))  && i<143 ))
    {tft.fillScreen(CYAN);
    tft.setCursor(tft.width()/3+36,tft.height()/2);
    tft.setTextSize(3);
    tft.println("YOU SUCK");
    Serial.println("YOU SUCK");
      i=500;}
      else{}//a=0.4;
//}
  
}

// Wait one touch

TSPoint waitOneTouch() {

  // wait 1 touch to exit function
  
  TSPoint p;
  
  do {
    p= ts.getPoint(); 
  
    pinMode(XM, OUTPUT); //Pins configures again for TFT control
    pinMode(YP, OUTPUT);
  
  } while((p.z < MINPRESSURE )|| (p.z > MAXPRESSURE));
  
  return p;
}

void bird(int n)
{
   tft.fillCircle(tft.width()/3,tft.height()/2-45+v,18,YELLOW);
   tft.drawCircle(tft.width()/3,tft.height()/2-45+v,18,BLACK);
   tft.fillRect(tft.width()/3,tft.height()/2-40+v,20,7,RED);
   tft.drawRect(tft.width()/3,tft.height()/2-40+v,20,7,BLACK);
   tft.fillRect(tft.width()/3,tft.height()/2-37+v,20,1,BLACK);
   tft.fillCircle(tft.width()/3+7,tft.height()/2-54+v,7,WHITE);
   tft.drawCircle(tft.width()/3+7,tft.height()/2-54+v,7,BLACK);
   tft.fillCircle(tft.width()/3+7,tft.height()/2-54+v,2,BLACK);
   tft.fillRect(tft.width()/3-23,tft.height()/2-45+v,18,7,WHITE);
   tft.drawRect(tft.width()/3-23,tft.height()/2-45+v,18,7,BLACK);
  }
 void birdcyan(int pv)
 {
   tft.fillCircle(tft.width()/3,tft.height()/2-45+pv,18,CYAN);
   tft.drawCircle(tft.width()/3,tft.height()/2-45+pv,18,CYAN);
   tft.fillRect(tft.width()/3,tft.height()/2-40+pv,20,7,CYAN);
   tft.drawRect(tft.width()/3,tft.height()/2-40+pv,20,7,CYAN);
   tft.fillRect(tft.width()/3,tft.height()/2-37+pv,20,1,CYAN);
   tft.fillCircle(tft.width()/3+7,tft.height()/2-54+pv,7,CYAN);
   tft.drawCircle(tft.width()/3+7,tft.height()/2-54+pv,7,CYAN);
   tft.fillCircle(tft.width()/3+7,tft.height()/2-54+pv,2,CYAN);
   tft.fillRect(tft.width()/3-23,tft.height()/2-45+pv,18,7,CYAN);
   tft.drawRect(tft.width()/3-23,tft.height()/2-45+pv,18,7,CYAN);
  }
```

## Ultrasonic BUZZ Code:
```C++
// defines pins numbers
const int trigPin = 9;
const int echoPin = 10;
const int buzzer = 11;
const int ledPin = 13;

// defines variables
long duration;
int distance;
int safetyDistance;


void setup() {
pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
pinMode(echoPin, INPUT); // Sets the echoPin as an Input
pinMode(buzzer, OUTPUT);
pinMode(ledPin, OUTPUT);
Serial.begin(9600); // Starts the serial communication
}


void loop() {
// Clears the trigPin
digitalWrite(trigPin, LOW);
delayMicroseconds(2);

// Sets the trigPin on HIGH state for 10 micro seconds
digitalWrite(trigPin, HIGH);
delayMicroseconds(10);
digitalWrite(trigPin, LOW);

// Reads the echoPin, returns the sound wave travel time in microseconds
duration = pulseIn(echoPin, HIGH);

// Calculating the distance
distance= duration*0.034/2;

safetyDistance = distance;
if (safetyDistance <= 5){
  digitalWrite(buzzer, HIGH);
  digitalWrite(ledPin, HIGH);
}
else{
  digitalWrite(buzzer, LOW);
  digitalWrite(ledPin, LOW);
}

// Prints the distance on the Serial Monitor
Serial.print("Distance: ");
Serial.println(distance);
}


```

## Video 
[example](https://www.youtube.com/watch?v=x0bTzdHVFNw)
