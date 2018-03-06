[Homework Video 5](https://youtu.be/_hv1M_jCGx4)

```C++
int ledPin[] = {3,5,6,8,9,10,11};
int soundBrightness;

void setup() {
  for (int i = 0; i<7; i++){
    pinMode(ledPin[i],OUTPUT);
  }
  for (int i = 0; i<7; i++){
    digitalWrite(ledPin[i],HIGH);
    delay(150);
  }
  for (int i = 0; i<4; i++){
    for (int i = 0; i<7; i++){
      digitalWrite(ledPin[i],LOW);
    }
    delay(500);
    for (int i = 0; i<7; i++){
      digitalWrite(ledPin[i],HIGH);
    }
    delay(500);
  }
  for (int i = 0; i<7; i++){
    digitalWrite(ledPin[i],LOW);
  }
  Serial.begin(9600);
}

void loop() {

  if (Serial.available()){
    soundBrightness = Serial.read();
 
    digitalWrite(ledPin[3],HIGH);

    for(int i = 0; i<3; i++){
      analogWrite(ledPin[i],soundBrightness);
    }
    for(int i = 4; i<7; i++){
      analogWrite(ledPin[i],soundBrightness);
    }
    
  }

}
```

MaxMSP Code
<pre><code>
----------begin_max5_patcher----------
1075.3ocwX00japBF95jeELd4YRyHfXh8p1eCmK6blLDCqKsJ3AwsYamt+1K
BZxtcMIXV1zazQD4kmm2m2OveNeVzV4dVSD3ifu.lM6mymMyNT2.y5edVTEc
edIswNsHsrnnjEsv8pF8ilG5FeXDYqtjo0OVybqZDWni.+W+aqo5764hhMJV
t1MADIYY7BPBNs6FJY35guQzVwEl0zZeX+f7cVqJ290OfRhNr5JZESyTaXB5
V2FK93p31ZtkoaveMed2kEdhbA66FyMXKMauE.Q0JCBA2UJoZyzAepVV2VCf
mlgFgCvYvNXiWk0cCRbTA9RjvcRgtg+C6xCMydDtAE8r4JLri8UeVwokQixL
wgiYLygW0VA5T.SSur3xxlAJKwxUNhCgNEigdM0jLN9QWA9MNeyhLAL1AvsT
QwYQHb8ZKBgYKIK.j3yivQBLRPSOv.cPtnpn1MRZ3DD+C.FGubB7jMpxGRBk
4RhflrL.uNJbYHZq1xTuS5.hMB+ZzAXxUnCBmWuImVx.wKMN+kfXS9dxTXHe
hPb4.fwjySMoiPMvv48sD6SAUcmZc4PjSVaS3AShmfqGFP0M6G6n4OMo5ZNG
CouBOY3p2AmvzvUjpfxESw6zvKDcEI8oTzy8RnqvKciBPCdua8AfoquxV2fn
+tstwneiVU+jIo56RQoU1b0qSlbQorPlUpogVvdE1k0LA3yJMsc2l+ssloxk
6X6WVUiCU149vB20U3ISBjn2a+eyc0kzGeB7oRo7rsreljCWr7siFbgHYqld
+IQmsOsF5CrcaLSzXuMTsVw21pcmna1AxvPOzFdttUv61reDjjzGa00nWYo7
6EkxszRMqpV9rHu91.E5bopCPbo3EusxHYraT6xGMLrTwK3F5ojIJz22yBwH
BlrjrhPfFVSyy+VyAZ63mbXG.QwKOXmZtgUOwd3+aokb8iirMzbi1WqXlu0s
GLjt8UVwSnjPrRylxrzSQ8X0LKNd2qyG6RijdgNbwiczPzXGMDGO0iFhCX5m
7RYCKTYZ5on9NjwddVvKSQH3TonPlgtVpzf7fwQlbOjCbTBLTbDL6uJGol1O
W37YpSdgLJMXTD9VPQmLAUmY.YowwS+mv304RWYKpkl424R8ftRlJc87dgsV
OpjK9yeqoEAci+RNrQ1pxGf8vuSDbDD6L0PLUlFp67kiIOGpm7J+juVpSWbQ
KASBgkxtUVpKk4MBSDOrzKwsTsioN84G80x9HP59wquYHh8gLwjwwH7sgQjO
lFdq.Yx6geDStUZUeB+59QjuYC4Chvgvos1GmVPhAh8IZCFJKAujbHKDVxGc
G4VkiDtd7fKzMvzoiaZ7MxzvPm1Dhtp.PWSKz55GXpl9IasgoEuuJs6qUKrO
xEtGsmyKRwdfOL+D6HTkoMMsoGsVkqso8ot1orGVWIZ48fzX4eM+2aM52H.
-----------end_max5_patcher-----------
</code></pre>
