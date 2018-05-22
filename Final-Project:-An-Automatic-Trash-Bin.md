# About the Idea:
My original idea was to create a robotic car that can be used using a Bluetooth connection using the HC-06 module. The project was a robotic car that has the ability to move in any direction the user would want it to move via a Bluetooth remote and connection. However, I was unable to successfully work the Bluetooth connection to the car since most of the apps for the Bluetooth to Arduino connection are Android-based and not IOS compatible. I had come across one app for IOS phones that had a control system set up, but after testing it countless times the car wouldn't budge. 

After, I had to quickly scramble to a different idea because one of the DC motors stopped working(stopped rotating). So as I was walking tot he kitchen I went up to the trash to throw out a few papers and it came to my mind that trashcans would be awesome if they can automatically detect motion and open up and then close when someone has thrown something out. After research and ideas, I decided to create an automatic trash can that detects the user's motion/the trash.

The target audience for this project is anyone who needs a trash can in the kitchen. It also came to my mind that people in wheelchairs can have an easier life if they can just simply throw out things without much movement. The simplicity of life allows a better and easier life. 

# Parts: 
An Ultrasound Sensor

A Servo Motor

Servo Arm and piece of board to make it longer

A trash bin made from cardboard or any other already made bin

# Photos and Diagrams:
![](Fritzing Diagram)
# Video:

Video of [working project]()

# Code:

    pinMode(echoPin, INPUT); 

    servo.attach(3);

    }

    void loop()

    { int duration, distance;

    digitalWrite(trigPin, HIGH); 

    delay(1);

    digitalWrite(trigPin, LOW);

    // Measure the pulse input in echo pin

    duration = pulseIn(echoPin, HIGH);

    // Distance is half the duration devided by 29.1 (from datasheet)

    distance = (duration/2) / 29.1;

    // if distance less than 0.5 meter and more than 0 (0 or less means over range) 

    if (distance <= 50 && distance >= 0) {

    servo.write(50);

    delay(3000);

    } else {
  

    servo.write(160);

    }

    // Waiting 60 ms won't hurt any one

    delay(60);

    }


