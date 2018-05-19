## About Project:
For my final I decided to make a snack dispenser where you would have to enter a password in the keypad in order to get your snacked. What the snack dispenser does is give candy to the user by entering a password. How the snack dispenser works is when the password is entered correctly it goes from lighting a red LED to a green LED, to let the user know they entered the password right. After the password is entered correctly the servo inside the box moves in order to let the candy drop and then the user has to open the flab to get the candy. 
	I decided to make a snack dispenser because I just like the idea of having a small one to have at home. Also, I included a keypad to enter a password because sometimes if you have a snack at home, other people in the family tend to take other people’s snacks. I wanted to make this so people can have their own snack dispenser and just have fun entering a password to get the snack. Also, to keep their snack save from others who would take it. 
When I was making this project I was not sure if I would use a servo or a stepper motor because I was not sure what was better. At first I was going to use a stepper motor because it goes 360. But then I was told it would be harder because a stepper motor does not know where it is and does not have a start and end point. So I chose a servo because it knows it’s positions and even though it only goes 180 that’s all I really needed. Then another part was how to use the servo to make the candy drop. I was sent a video and I used what that person did in the video for inspiration. I was also going to use an LCD to have the user be able to see what they are pressing but it was just hard to set it up and there was too much wires involved. Maybe if I had more time and could have put the LCD in it.    



## Circuit Diagram:
![](https://github.com/Monicar333/Monicar/blob/master/Candy%20Dispeneser_bb.png)


## Photos of My Design Process:

![](https://github.com/Monicar333/Monicar/blob/master/IMG_1046.jpg)
![](https://github.com/Monicar333/Monicar/blob/master/IMG_1047.jpg)
![](https://github.com/Monicar333/Monicar/blob/master/IMG_1048.jpg)
![](https://github.com/Monicar333/Monicar/blob/master/IMG_1068.jpg)
![](https://github.com/Monicar333/Monicar/blob/master/IMG_1067.jpg)

## Videos:
* [Video](https://www.youtube.com/watch?v=0SnBE2ZK6bc) This is of the inside of the Snack Dispenser. 
* [Video](https://www.youtube.com/watch?v=Mj1_4XfgHeM) This is of the outside of the Snack Dispenser. 


## Final Code:
```C++
#include <Keypad.h>
#include <Servo.h>

Servo servo_Motor; 
const char *password = "042";
int position = 0;
/*to here*/
const byte ROWS = 4; //four rows
const byte COLS = 3; //three columns
char keys[ROWS][COLS] = {
  {'1','2','3'},
  {'4','5','6'},
  {'7','8','9'},
  {'*','0','#'}
};

//Change the following pins your yours keypad pinout!
byte rowPins[ROWS] = {5, 6, 7, 8}; //connect to the row pinouts of the keypad
byte colPins[COLS] = {2, 3, 4};    //connect to the column pinouts of the keypad

Keypad keypad = Keypad( makeKeymap(keys), rowPins, colPins, ROWS, COLS );
/* */
int redPin = 12; //the red LED
int greenPin = 13; //the Green LED
/* */


void setup(){
  Serial.begin(9600); //Init serial communication
  /* */
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  servo_Motor.attach(11);
  setLocked(true);
 
  /* */
}

void loop()
{
char key = keypad.getKey();
if (key != NO_KEY){
Serial.println(key);
}

if (key == '*' || key == '#')
{
position = 0;
setLocked(true);
}
if (key == password[position])
{
position ++;
}
if (position == 3)
{
setLocked(false);
delay(250);
setLocked(true);
}
delay(100);

}
void setLocked(int locked)
{
if (locked)
{
digitalWrite(redPin, HIGH);
digitalWrite(greenPin, LOW);
servo_Motor.write(11);
Serial.println("locked");
}
else
{
digitalWrite(redPin, LOW);
digitalWrite(greenPin, HIGH);
Serial.println("unlock");
servo_Motor.write(90);
}
}