# **Musical LED's**
![](https://github.com/geetram/Midterm-Pics/blob/master/leds.jpg)

_March 2018_<br>
_Jason & Geetram_<br>
_Physical Computing_<br>
_Midterm Project_<br>


### Overview
We want to create an interactive design utilizing an Arduino microcontroller and concepts we have been exposed to in the past few weeks. The design/unit should engage an audience or individual and draw their attention for a certain amount of time. It should be able to spark curiosity and interest as well as perform under common circumstances without much effort or complications. The design should also have the ability to record and replay the audience/individuals experience for them to see.

### Goals
1. Have the ability to regulate volume and intensity of buzzer/LED's with potentiometer.
2. Pair the individual LED's with the musical note the Piezo is making
3. Utilize code and the micro-controller to replicate a musical theme/scale.
4. Improve project’s capabilities with user feedback.

### Materials
* LED(s)
* Joystick
* Speaker(s)
* Resistor(s)
* Breadboard
* Breadboard wires/cables
* Arduino-Uno Microcontroller
* Snips/wirecutter 
* Shift Register? 

### Resources
* https://www.arduino.cc/reference/en/
* https://www.arduino.cc/reference/en/language/functions/advanced-io/tone/
* https://www.arduino.cc/en/Tutorial/JoyStick
* https://learn.adafruit.com/experimenters-guide-for-metro/circ06-intro

### Steps
1. Lay out objectives of project 
2. Research and review necessary components and resources 
3. Produce prototype onto Arduino board
4. Draw a technical sketch of the prototype 
5. Draft and revise prototype code
6. Test and record prototype 
7. Find improvements for user interface, user interest, and usability 
8. Repeat steps 3-6 until code completion of final product
9. Record final product

### Project Work
**Prototype**
![](https://github.com/geetram/Midterm-Pics/blob/master/image%20one.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/image%20two.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/image%20three.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/image%20four.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/image%20five.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/image%20six.jpg)
<br>
**Working Model**
![](https://github.com/geetram/Midterm-Pics/blob/master/Midterm%20Fin1.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/Midterm%20Fin2.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/Midterm%20Fin3.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/Midterm%20Fin4.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/midterm%20fritz.JPG)

_**-Code**_
<br>
[Video](https://youtu.be/4OwSMJ3dt_M)
```C++
//setup
int xPin = A1;
int yPin = A0;
int buttonPin = 2;
int led[] = {13,12,11,10,9,8,7,6};
int xPosition = 0;
int yPosition = 0;
int current = 0;
int old = -1;
int scale[] = {261.63, 293.66,329.63,349.23,392,440,493.88,523.25};


void setup()
{
Serial.begin(9600);
pinMode(xPin, INPUT);
pinMode(5, OUTPUT);
pinMode(yPin, INPUT);
for(int i = 0; i < 8; i++){        
   pinMode(led[i],OUTPUT); 
 } 
}

void loop()

{
//read joystick
  xPosition = analogRead(xPin);
  yPosition = analogRead(yPin);
//play setup
    digitalWrite(led[current],HIGH);
    digitalWrite(led[old],LOW);
    tone(5,scale[current]);

    
//read moves
  if (xPosition>=1000 and current<8 and old<6){
    current ++;
    old = current-1;
    delay(200);
    
  }
  if (xPosition<=0 and current>-10 ){
    current--;
    old = current+1;
    delay(200);
  }
    if (yPosition>=1000 and current >1){
    current-=2;
    old = current+2;
    delay(200);
    
  }
  if (yPosition<=0 and current <6 ){
    current +=2;
    old = current-2;
    delay(200);
    
  }
  
  
}
 


//
//507 =  neutral
//up/right = 1000 
//down/left = 0
```



_**StarWars Side Project**_
<br>
[Video](https://www.youtube.com/watch?v=n320i_a0kU0)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/midterm%20code%20fritz_bb.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180328_164820.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180328_210810.jpg)
<br>
![](https://github.com/geetram/Midterm-Pics/blob/master/20180328_210813.jpg)
<br>
This side project utilized LED's and a Piezo Speaker. The code would input specific Hertz's with a combination of PWM and the speaker and LED's would give an output. The output would sound similiar to that of the Star Wars theme and the LED's would dim as a response to the PWM occurring and would synchronize with the rthyme of the theme.

_**-Code**_
**_(Borrowed not written, but combined with unique wiring)_**
```C++
#define  c3    7634
#define  d3    6803
#define  e3    6061
#define  f3    5714
#define  g3    5102
#define  a3    4545
#define  b3    4049
#define  c4    3816    // 261 Hz 
#define  d4    3401    // 294 Hz 
#define  e4    3030    // 329 Hz 
#define  f4    2865    // 349 Hz 
#define  g4    2551    // 392 Hz 
#define  a4    2272    // 440 Hz 
#define  a4s   2146
#define  b4    2028    // 493 Hz 
#define  c5    1912    // 523 Hz
#define  d5    1706
#define  d5s   1608
#define  e5    1517
#define  f5    1433
#define  g5    1276
#define  a5    1136
#define  a5s   1073
#define  b5    1012
#define  c6    955

// Define a special note, 'R', to represent a rest
#define  R     0

// Set up speaker on a PWM pin (digital 9, 10 or 11)
int speakerOut = 9;


void setup() { 
 pinMode(speakerOut, OUTPUT);
}


//  melody[] is an array of notes, accompanied by beats[], 
//  which sets each note's relative length (higher #, longer note) 

// star wars theme
int melody[] = {  f4,  f4, f4,  a4s,   f5,  d5s,  d5,  c5, a5s, f5, d5s,  d5,  c5, a5s, f5, d5s, d5, d5s,   c5};//
int beats[]  = {  21,  21, 21,  128,  128,   21,  21,  21, 128, 64,  21,  21,  21, 128, 64,  21, 21,  21, 128 }; 

//imperial march
//int melody[] = {  a4, R,  a4, R,  a4, R,  f4, R, c5, R,  a4, R,  f4, R, c5, R, a4, R,  e5, R,  e5, R,  e5, R,  f5, R, c5, R,  g5, R,  f5, R,  c5, R, a4, R};
//int beats[]  = {   50, 20, 50, 20, 50, 20, 40, 5, 20, 5,  60, 10, 40, 5, 20, 5, 60, 80, 50, 20, 50, 20, 50, 20, 40, 5, 20, 5,  60, 10, 40, 5,  20, 5, 60, 40 }; 

int MAX_COUNT = sizeof(melody) / 2; // Melody length, for looping.

// Set overall tempo
long tempo = 10000;
// Set length of pause between notes
int pause = 1000;

int rest_count = 50; 

// Initialize variables
int toneM = 0;
int beat = 0;
long duration  = 0;


// Pulse the speaker to play a tone for a particular duration
void playTone() {
  long elapsed_time = 0;
  if (toneM > 0) { // if this isn't a Rest beat, while the tone has 
  //  played less long than 'duration', pulse speaker HIGH and LOW
  while (elapsed_time < duration) {

 digitalWrite(speakerOut,HIGH);
 delayMicroseconds(toneM / 2);

 // DOWN
 digitalWrite(speakerOut, LOW);
 delayMicroseconds(toneM / 2);

// Keep track of how long pulsed
elapsed_time += (toneM);
 } 
 }
 else { // Rest beat; loop times delay
 for (int j = 0; j < rest_count; j++) { // See NOTE on rest_count
 delayMicroseconds(duration);  
 }                                
 }                                 
 }


void loop() {
 // Set up a counter to pull from melody[] and beats[]
 for (int i=0; i<MAX_COUNT; i++) {
 toneM = melody[i];
 beat = beats[i];

 duration = beat * tempo; // Set up timing

 playTone(); 
 // Pause between notes...
 delayMicroseconds(pause);
}
}
```


### Audience
This design is meant to target anyone that might enjoy LED's or music. It will most likely peak the interest of those who play instruments or have some familiarity with musical notes. The usage of LED's and the joystick will also make it appealing to kids of a younger age(ages 6+) because they are stimulating and engaging. The design itself can be used in bigger projects and modified to perhaps play a song instead of just a specific sound. We see it potentially being used in video games or arcade games. Perhaps if someone wanted to create their own Christmas lights or enhance their Christmas tree, they could use a design like this to do so. Lastly, it was something that we both found interesting simply because of our interests in both lights and music.






