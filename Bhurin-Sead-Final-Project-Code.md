The first idea of the final project was geared to making the heart rate monitor a driver that would dictate the pace and feel of a performance. While testing the monitor, I found that it was more interesting to watch a user try to activate and accelerate their heart rate, especially in a short amount of time. 

Thinking of that, I shifted the final project to become an interactive performance where an invited user was to wear the heart rate monitor and try to accelerate their heart rate. The heart rate was tied to the speed of a video that was being projected for the user. Their heart rate beats per minute were also displayed to give a reference point of their acceleration.

While the user actively engaged with the video and heart rate monitor, they were being recorded. The recording would be played at the end to reveal their ridiculous movements.

***

I'll be using the Feather 32u4 with the RFM69HCW radio as the transceiver and receiver. Attached to the transceiver is the heart rate sensor and three buttons. 

The transceiver will be sending the following data: heart rate, heart pulse (based on it peaking above a threshold), button state A, button state B and button state C. 

The receiver will receive the data and send it over to MaxMSP. The receiver will also send a message to the transceiver saying that it is connected.

The code for both Feathers are based off the Adafruit example codes. I used snprintf() to help put all the data into an array to send over.

***

Transceiver Code
``` C++
//Radio Library
#include <SPI.h>
#include <RH_RF69.h>

//Radio frequency
#define RF69_FREQ 915.0

//Feather 32u4 w/Radio
#define RFM69_CS      8
#define RFM69_INT     7
#define RFM69_RST     4
#define LED           13

//Singleton instance of the radio driver
RH_RF69 rf69(RFM69_CS, RFM69_INT);

//Packet Counter
int16_t packetnum = 0; 

//Buttons
int buttonPinA = 2;
int buttonPinB = 3;
int buttonPinC = 5;
int buttonStateA = 0;
int buttonStateB = 0;
int buttonStateC = 0;

//Heart Rate Sensor
int PulseIn = 0;
int LED13 = 13;
int Signal;
int Threshold = 550;
int Pulse;

//Radio Data Variable
char radiopacket[32];

void setup()
{
  //Begin Serial
  Serial.begin(115200);

  //Setup Radio
  pinMode(LED, OUTPUT);    
  pinMode(RFM69_RST, OUTPUT);

  //Setup Buttons
  pinMode(buttonPinA, INPUT);
  pinMode(buttonPinB, INPUT);
  pinMode(buttonPinC, INPUT);
  pinMode(LED13,OUTPUT);

  //Test Radio
  digitalWrite(RFM69_RST, LOW);

  Serial.println("Feather RFM69 TX Test!");
  Serial.println();

  //Manual Reset
  digitalWrite(RFM69_RST, HIGH);
  delay(10);
  digitalWrite(RFM69_RST, LOW);
  delay(10);
 
  if (!rf69.init()) {
    Serial.println("RFM69 radio init failed");
    while (1);
  }
  
  Serial.println("RFM69 radio init OK!");
  
  if (!rf69.setFrequency(RF69_FREQ)) {
    Serial.println("setFrequency failed");
  }

  //Setting Radio Power
  rf69.setTxPower(20, true);

  // The encryption key has to be the same as the one in the server
  uint8_t key[] = { 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08,
                    0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08};
  rf69.setEncryptionKey(key);
 
  pinMode(LED, OUTPUT);

  Serial.print("RFM69 radio @");  
  Serial.print((int)RF69_FREQ);  
  Serial.println(" MHz");
}



void loop() {

  buttonStateA = digitalRead(buttonPinA);
  buttonStateB = digitalRead(buttonPinB);
  buttonStateC = digitalRead(buttonPinC);
  
  Signal = analogRead(PulseIn);
  if(Signal > Threshold){
    digitalWrite(LED13,HIGH);
    Pulse = 1;
  }
  else{
    digitalWrite(LED13,LOW);
    Pulse = 0;
  }

  snprintf(radiopacket, 32,"%i %i %i %i %i", Signal, Pulse, buttonStateA, buttonStateB, buttonStateC); 
  itoa(packetnum++, radiopacket+13, 10);
  Serial.println(radiopacket);
  
  // Send a message!
  rf69.send((uint8_t *)radiopacket, strlen(radiopacket));
  rf69.waitPacketSent();

  // Now wait for a reply
  uint8_t buf[RH_RF69_MAX_MESSAGE_LEN];
  uint8_t len = sizeof(buf);

  if (rf69.waitAvailableTimeout(100))  {
    // Should be a reply message for us now  
    if (rf69.recv(buf, &len)) {
      Serial.print("Got a reply: ");
      Serial.println((char*)buf);
    } 
    else {
      Serial.println("Receive failed");
    }
  } 
  else {
    Serial.println("Not connected");
  }
}

```

***
Receiver Code
``` C++
//Radio Library
#include <SPI.h>
#include <RH_RF69.h>

//Radio frequency
#define RF69_FREQ 915.0

//Feather 32u4 w/Radio
#define RFM69_CS      8
#define RFM69_INT     7
#define RFM69_RST     4
#define LED           13

//Singleton instance of the radio driver
RH_RF69 rf69(RFM69_CS, RFM69_INT);

//Radio Data Variable
char radiopacket[32];
char reply[20] = "Connected!";

void setup()
{
  //Begin Serial
  Serial.begin(115200);

  //Setup Radio
  pinMode(LED, OUTPUT);    
  pinMode(RFM69_RST, OUTPUT);

  //Test Radio
  digitalWrite(RFM69_RST, LOW);

  Serial.println("Feather RFM69 TX Test!");
  Serial.println();

  //Manual Reset
  digitalWrite(RFM69_RST, HIGH);
  delay(10);
  digitalWrite(RFM69_RST, LOW);
  delay(10);
 
  if (!rf69.init()) {
    Serial.println("RFM69 radio init failed");
    while (1);
  }
  
  Serial.println("RFM69 radio init OK!");
  
  if (!rf69.setFrequency(RF69_FREQ)) {
    Serial.println("setFrequency failed");
  }

  //Setting Radio Power
  rf69.setTxPower(20, true);

  // The encryption key has to be the same as the one in the server
  uint8_t key[] = { 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08,
                    0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08};
  rf69.setEncryptionKey(key);
 
  pinMode(LED, OUTPUT);

  Serial.print("RFM69 radio @");  
  Serial.print((int)RF69_FREQ);  
  Serial.println(" MHz");
}

void loop() {
 if (rf69.available()) {
    uint8_t buf[RH_RF69_MAX_MESSAGE_LEN];
    uint8_t len = sizeof(buf);
    if (rf69.recv(buf, &len)) {
      if (!len) return;
      buf[len] = 0;
      Serial.println((char*)buf);
      
      rf69.send(reply, sizeof(reply));
      rf69.waitPacketSent();
    }
    else {
      Serial.println("Not Connected!");
    }
  }
}
```