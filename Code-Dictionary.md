### GPIO
* Start Button - Pin 11 / GPIO 17
* Pause Button - Pin 12 / GPIO 18
* Reset Button - Pin 13 / GPIO 27
* Blue Ready Button - Pin 16 / GPIO 23
* Red Ready Button - Pin 18 / GPIO 24
* e-Stop Switch - Pin 15 / GPIO 22
* Start LED - Pin 36 / GPIO 16
* Pause LED - Pin 38 / GPIO 20
* Reset LED - Pin 40 / GPIO 21
* Blue Ready LED - Pin 22 / GPIO 25
* Red Ready LED - Pin 29 / GPIO 5
* In-Match LED - Pin 35 / GPIO 19
* Standby LED - Pin 37 / GPIO 26
* Wait-for-Ready LED - Pin 32 / GPIO 12
* e-Stop LED - Pin 31 / GPIO 6

|      Name     |   GPIO  | Pin# |    |   | Pin# |   GPIO  |        Name        |
|:-------------:|:-------:|:----:|:--:|:-:|:----:|:-------:|:------------------:|
|      3.3V     |         |  01  | [] | O |  02  |         |         5V         |
|               |         |  03  |  O | O |  04  |         |         5V         |
|               |         |  05  |  O | O |  06  |         |         GND        |
|               |         |  07  |  O | O |  08  |         |                    |
|      GND      |         |  09  |  O | O |  10  |         |                    |
|  Start Button | GPIO 17 |  11  |  O | O |  12  | GPIO 18 |    Pause Button    |
|  Reset Button | GPIO 27 |  13  |  O | O |  14  |         |       Ground       |
| e-Stop Switch | GPIO 22 |  15  |  O | O |  16  | GPIO 23 |  Blue Ready Button |
|      3.3V     |         |  17  |  O | O |  18  | GPIO 24 |  Red Ready Button  |
|               | GPIO 10 |  19  |  O | O |  20  |         |       Ground       |
|               | GPIO 09 |  21  |  O | O |  22  | GPIO 25 |   Blue Ready LED   |
|               | GPIO 11 |  23  |  O | O |  24  | GPIO 08 |                    |
|     Ground    |         |  25  |  O | O |  26  | GPIO 17 |                    |
|               |         |  27  |  O | O |  28  |         |                    |
| Red Ready LED | GPIO 05 |  29  |  O | O |  30  |         |       Ground       |
|   e-Stop LED  | GPIO 06 |  31  |  O | O |  32  | GPIO 12 | Wait-for-Ready LED |
|               | GPIO 13 |  33  |  O | O |  34  |         |       Ground       |
|  In-Match LED | GPIO 19 |  35  |  O | O |  36  | GPIO 16 |  Start Button LED  |
|  Standby LED  | GPIO 26 |  37  |  O | O |  38  | GPIO 20 |  Pause Button LED  |
|     Ground    |         |  39  |  O | O |  40  | GPIO 21 |  Reset Button LED  |
|               |         |      |    |   |      |         |                    |
|               |         |      |    |   |      |         |                    |


### Class Objects
* StatusLED
* PixieRGBLED
* StatusCollection

### Variable Names
* buttonBlueReady
* buttonRedReady

***

* buttonStart
* buttonPause
* buttonReset
* buttonStop

***

* statusRedReady
* statusBlueReady
* statusInMatch
* statusStandby
* statusWaitForReady

***
* statusRedRGB
* statusBlueRGB
