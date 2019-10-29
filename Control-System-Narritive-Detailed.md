### Initial Boot State (Development)
* HDMI Out - boot to raspian os desktop
* All GPIO Outputs (LEDs) OFF

### Initial Boot State (Production)
* Node.js Initialized and Starts Arena-Controller code
* Screen (via HDMI out) Full screen (kiosk) mode browser to localhost
* GPIO Test Sequence
  * All OFF (initialize gpio)
  * ON in sequence one per 500ms (3 loops)
  * Final is Blink All ON for 2 seconds
  * All OFF
* Timer Defaults to 00:03:00 (3 min)
* Screen Defaults to Pre-Match State

### Load-in State
* Required Input
  * eStop Switch = ON (closed/down)
* LEDs
  * eStop Switch LED = ON
  * Reset Button LED = ON
  * Standby LED = ON
  * Safety Rope LED = ON (Green)
  * All other LEDs = OFF
* Timer to 3min Preset
* Input Expected
  * eStop Switch is twisted to OFF
* [Note] Load-In State remains until eStop switch is released and OPEN

### Pre-Match State
* Required Input
  * eStop Switch = OFF (open/twisted up)
* LEDs
  * Safety Rope LEDs alternate Red/Blue
  * Wait-for-Ready LED = ON
  * Blue/Red Player Button LEDs (Blink) (MCP Matches)
    * Player button goes solid when pressed
  * All other LEDs = OFF
* Input Expected
  * Blue Ready Button pushed when driver ready
  * Red Ready Button pushed when driver ready
  * Start Button LED blinks when both drivers have pressed button

### Match State
* Required Input
  * eStop Switch = OFF (open/twisted up)
  * Start Button Pressed
* LEDs
  * Green Start Button LED = OFF (on for 1 sec) (prev Blinking)
  * Yellow Pause Button LED = ON
  * In-Match LED = ON
* FX
  * Sound - 3,2,1 Countdown with driver lights sync'd

### Match Events
* 30 Seconds Remaining
  * driver lights flash white and blink slowly
* eStop Switch engaged (stop timer, go to load-in state, Reset Button LED Flashes)






 
