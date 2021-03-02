# Arduino
```c++
#include "Adafruit_seesaw.h"

Adafruit_seesaw ss;

void setup() {
  Serial.begin(115200);

  Serial.println("seesaw Soil Sensor example!");

  if (!ss.begin(0x36)) {
    Serial.println("ERROR! seesaw not found");
    while(1);
  } else {
    Serial.print("seesaw started! version: ");
    Serial.println(ss.getVersion(), HEX);
  }
}

void loop() {
  float tempC = ss.getTemp();
  uint16_t capread = ss.touchRead(0);

  //Serial.print(tala1);
  //Serial.print(",");
  Serial.print(tempC);
  Serial.print(",");
  Serial.println(capread);
  delay(1000);

  //Serial.print("Temperature: "); Serial.print(tempC); Serial.println("*C");
  //Serial.print("Capacitive: "); Serial.println(capread);
  //delay(100);
}
```


# python
```py
import serial
import time
from Adafruit_IO import Client, Feed, RequestError

ser = serial.Serial('/dev/ttyACM1', 115200)

ADAFRUIT_IO_USERNAME = "agustbirgir"
ADAFRUIT_IO_KEY = "aio_ifRM86UZOEQCBczuRCOkBU9rc9S5"

aio = Client(ADAFRUIT_IO_USERNAME, ADAFRUIT_IO_KEY)

FEEDS = ["temperature", "moisture"]

while True:
    try:
        fra_arduino = ser.readline().decode("utf-8") # Fáum 3 gildi í einum streng 
        print("1")                                             # t.d. "1.23, 2.34, 3.45"
        gildi1 = fra_arduino.split(",")[0]
        gildi2 = fra_arduino.split(",")[1]
        print("2")
        
        aio.send(FEEDS[0], gildi1)
        aio.send(FEEDS[1], gildi2)
        print("3")
        time.sleep(10)
    except IndexError:
        print("Óvænt gildi fra arduino",fra_arduino)
```