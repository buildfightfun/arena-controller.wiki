# Load-in State
- eStop ACTIVE (LED ON)
 - When eStop pressed again, goes to Pre-Match (LED off)
- Button States (meaning available or not)
  - Start (off)
  - Pause (off)
  - Reset (ON)
  - Blue Ready (off)
  - Red Ready (off)
  - eStop (ON)
- Status Indicators Lamps
  - Blue Ready (off)
  - Red Ready (off)
  - In Match (off)
  - Standby (ON)
  - Wait for Ready (off)
- Safety Lights (ON = GREEN)
- Timer to preset time (only on initial load of UI)

# Pre-Match State
- eStop OFF (led off)
 - If eStop pressed goes immediately to Load-In
- Button States (meaning available or not)
  - Start (off)
  - Pause (off)
  - Reset (ON)
  - Blue Ready (ON BLINKING)
  - Red Ready (ON BLINKING)
  - eStop (ON)
- Status Indicators Lamps
  - Blue Ready (follow button led)
  - Red Ready (follow button led)
  - In Match (off)
  - Standby (ON)
  - Wait for Ready (ON Blinking when BOTH Red/Blue Ready Solid/Go)
- Safety Lights (ON = Alternating Red/Blue)
- When driver buttons pressed go solid, flash arena lights, and play sound fx
- ready light blinking when both pressed

# Match State
- Safety button open position
- Start button pressed
- in match indicator lit
- 3,2,1 countdown sound fx - lights blink in sync
- Match Timer starts
- if driver button is pressed - flash lights in other alliance color - play sound fx - and stop timer (tapout)
- if pause is pressed - lights go to pink - pause timer - resume on start press again (3,2,1 countdown)
- flash white lights at 30sec left
- if safety button is pressed  - stop timer - go to load-in - wait for reset
- when matches stop before full time, either by tapout or early stop, keep time displayed until reset hit

