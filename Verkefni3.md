# Verkefni 3

---

#### 3.1. Arduino og Raspberry Pi
  1. Hver er munurinn á Arduino Uno og Raspberry Pi, nefndu helstu atriði? ```Svar = Arduino er meira gert fyrir Iput og output og maður notar annaðhvort C/C++. En Raspberry pi er meira eins og talva sem maður getur notað eins og Arduino ```
  1. Hver er munurinn á Arduino Uno og Arduino Nano IoT 33 ``` Svar =ef maður þarf að nota sensor eða motors þa væri gott að nota Arduino og tengja það til raspberry pi og gefa Raspberry pi Values ```
  1. Hvenær og afhverju getur það verið gagnlegt að tengja Arduino og Raspberry Pi saman? Komdu með dæmi.
  
---

### 3.2 Serial tenging, Arduino til RPi

kóðinn af bæði rpi og arduino er fyrir neðan
[kóðinn](https://github.com/agustbirgir/VESM2V-05CU/wiki/3.2-arduino-til-rpi)

[myndband](https://youtu.be/6DjERqTQr0w)

---
### 3.3 Serial tenging, RPi til Arduino
kóðinn af bæði rpi og arduino er fyrir neðan
[CODE](https://github.com/agustbirgir/VESM2V-05CU/wiki/3.3-Serial-tenging,-RPi-til-Arduino)

[Myndband](https://youtu.be/LiGlF_7eVKA)

---

### 3.8. SPI
1. Hvað er SPI? Hverjir eru helstu kostir og ókostir? ```Svar= SPI(eða Serial Peripheral Interface) er fyrir stutta samskiptum fyrir master og slave. Helstu kostir fyrir það er að þu getur haft nokkra slaves og bara 1 master og það notar push-pull fyrir master and slave. Helstu okostir eru að master mun ekki vita ef einn slave er ekki á staðnum```
 2. Hvenær er betra að nota SPI fremur en Serial Ports (TX og RX) ```Svar = ef þu ætlar að nota master og slave mjög lengi og villt að allt gerist sneggra þá myndi ég nota SPI```
 3. Hver er helsti munurinn á SPI og I2C og hvenær myndir þú frekar nota SPI ```Svar=SPI er betri þegar það kemur að long term use en ég mundi helst nota I2C bara afþvi eg veit hvernig það er```
---
### Auka verkefni
#### 1. SPI
   1. Hvað er átt við með samstilltum (e. synchronous) samskiptastaðli? Svar = **þetta þýðir að transmitter og reciever þurfa að vera á sama tíma eða space til þess að þeir munu virka**
   1. Hvað er master-slave samband, útskýrðu útfrá; MISO, MOSI, SCLK og CS/SS? Svar = ****
   1. Hverjir eru helstu kostir og ókostir við SPI?

---
### 3.9 Þráðlaus samskipti tveggja Arduino Uno með notkun nRF24L01.


---