### RGB 100% Colors
- Red
- Green = Safe to Enter Arena
- Blue
- Red + Blue = Purple
- Red + Green = Brown
- Blue + Green = Cyan
- All On = White

### GPIO Buttons
|      Name         | GPIO |  Resister  |
|:-----------------:|:----:|:----------:|
|   Start Button    |  17  |  Pull Down |
|   Pause Button    |  8   |  Pull Down |
|   Reset Button    |  27  |  Pull Down |
|                   |      |            |
|  e-Stop Switch    |  22  |  Pull Down |
|                   |      |            |
| Blue Ready Button |  23  |  Pull Up   |
|  Red Ready Button |  24  |  Pull Up   |

### GPIO LEDs
|      Name         | GPIO |
|:-----------------:|:----:|
| MCP Blue Rdy LED  |  25  |
| MCP Red Ready LED |   5  |
| Start Button LED  |  16  |
| Pause Button LED  |  20  |
| Reset Button LED  |  21  |
|                   |      |
| In-Match LED      |   9  |
| e-Stop LED        |   6  |
| Standby LED       |  26  |
| Wait-For-Ready LED|  11  |
|                   |      |
| Blue Rdy Btn LED  |   4  |
| Red Ready Btn LED |  10  |
|                   |      |
|PWM                |  12  |
|PWM                |  13  |
|PWM                |  18  |
|PWM                |  19  |



### GPIO Assignment Master List
|      Name     |   GPIO  | Pin# |    |   | Pin# |   GPIO  |        Name        |
|:-------------:|:-------:|:----:|:--:|:-:|:----:|:-------:|:------------------:|
|               |         |  01  | [] | O |  02  |         |                    |
|               |         |  03  |  O | O |  04  |         |                    |
|               |         |  05  |  O | O |  06  |         |                    |
|Blu Rdy Btn LED| GPIO 04 |  07  |  O | O |  08  |         |                    |
|               |         |  09  |  O | O |  10  |         |                    |
|  Start Button | GPIO 17 |  11  |  O | O |  12  | GPIO 18 |PWM                 |
|  Reset Button | GPIO 27 |  13  |  O | O |  14  |         |                    |
| e-Stop Switch | GPIO 22 |  15  |  O | O |  16  | GPIO 23 |  Blue Ready Button |
|               |         |  17  |  O | O |  18  | GPIO 24 |  Red Ready Button  |
|Red Rdy Btn LED| GPIO 10 |  19  |  O | O |  20  |         |                    |
|  In-Match LED | GPIO 09 |  21  |  O | O |  22  | GPIO 25 | MCP Blue Ready LED |
|Wait4Ready LED | GPIO 11 |  23  |  O | O |  24  | GPIO 08 |    Pause Button    |
|               |         |  25  |  O | O |  26  | GPIO 17 |                    |
|               |         |  27  |  O | O |  28  |         |                    |
|MCP Red Rdy LED| GPIO 05 |  29  |  O | O |  30  |         |                    |
|   e-Stop LED  | GPIO 06 |  31  |  O | O |  32  | GPIO 12 | PWM                |
|PWM            | GPIO 13 |  33  |  O | O |  34  |         |                    |
|PWM            | GPIO 19 |  35  |  O | O |  36  | GPIO 16 |  Start Button LED  |
|  Standby LED  | GPIO 26 |  37  |  O | O |  38  | GPIO 20 |  Pause Button LED  |
|               |         |  39  |  O | O |  40  | GPIO 21 |  Reset Button LED  |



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
