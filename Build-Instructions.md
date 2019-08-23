Page Links:
* [Getting Started](#getting-started)
* [Building the LCD Board](#steps-for-building-lcd-board)
* [Building the Flight Control Unit Board](#steps-for-building-the-fcu)
* [- Part 1 Removing the FCU from the Syma X5](#--part-1-removing-the-fcu-from-the-syma-x5)
* [- Part 2 Building the Badge Flight Control Unit Board](#--part-2-building-the-badge-flight-control-unit-board)
* [STEPS for BUILDING MAP BOARD](#steps-for-building-map-board)

## Getting Started

 WITH THE BADGE BY POWERING IT UP

[YouTube Video on Steps to Power Up and **Use _YOUR BADGE_!!**](https://youtu.be/RTE5jPerCiI)

 To get started, the first step is to power up the badge!!  Do so by:
- Cutting the provided red/black cable in half
- Solder the FEMALE half to the 3 AA (or AAA) battery pack
- Solder the MALE half to the Skull Badge on the side with the components (*BE SURE TO GET RED to +, BLACK to -)
- Turn the badge on buy moving the switch on the right top bone from FCU POWERED to BADGE POWERED, if not already in that position.
- If you did is correctly, the badge should power up and POST (Power On Self Test) with the sound of a music scale and the lighting of all the REG LEDs (all red, then all blue, then all green, then off)
- Finish by velcro-ing the battery back on the back, onto of the main IC, near the top of the skull, lower half resting agains the header pin sockets D10 to D1
- If you plan on flying the badge, be sure to place velcro along the top side of the header pin sock and the battery socket connected to the badge, to hold the socket in place while flying (so as not to interfere with the spinning blades)

## STEPS FOR BUILDING LCD BOARD
- open kit
- set aside the (QTY 2) 3-header pin sets, and the full row of header pins 
- - (these are not used now)
- - the 3-pin sets are used to solder onto the add on board if you need ICSP pins
- - the extra full row of header pins is just in case I missed some, and for further hacking
- Take the 4 header-pin set and solder onto the LCD, end opposite the pins with the yellow supports
- - solder in the same orientation as the yellow pins
- - in the 4-hole section of the LCD for the SD card
- INSERT THE SD EXTENSION CABLE INTO THE RED LCD BOARD SD MINI SOCKET
- - If you don't do this BEFORE SOLDERING the LCD to the Add-on board, you will NOT be able to use the SD Mini slot
- confirm holes along the sides of the add on board are clean/open
- - some of the ones I built had solder in them from the factory
- seat the LCD into the add-on board
- - this may take some doing.  I used pliers to assist (BUT DON'T OVER DO!!!  IT'S A FINESSE THING)
- Solder the pins to hold the LCD into the add-on badge
- - I found the pins soldered easier if I cut them down before soldier (allows better heat transfer to pad and pins)
testing

## STEPS FOR BUILDING THE FCU
Broken down into _smaller_ steps for building the FCU Board
- [Part 1 Removing the FCU from the Syma X5](#--part-1-removing-the-fcu-from-the-syma-x5)
- [Part 2 Building the Badge Flight Control Unit Board](#--part-2-building-the-badge-flight-control-unit-board)

## - Part 1 Removing the FCU from the Syma X5
Taking the Syma X5 apart for its Flight Control Unit (FCU), the red board inside it.  Also taking out the motors, gears, and gear shaft tubing for later use or spares.

[YouTube Video on Steps to remove the FCU from the Syma X5](https://youtu.be/5dDDRfKWZxI)

- Remove the battery from its compartment inside the X5
- - There is a hatch that holds the battery in, open and remove the battery
- Remove the screws holding the Syma X5 together
- - The screw on each of the 4 caps protecting the gears
- - - Rotate and feel the amount of (or lack of) resistance on the gears by turning them with your finger.  There should _be no more then this amount of resistance when you put your badge together and install the gears!!_ 
- - 4 main ones around the center
- Separate the two halves
- Pull the motors out, **_leaving the wiring intact_**!
- Pull out the LED board on each leg
- - From the inside, push the clip at the top of the red or green plastic cover to remove it
- - _Carefully_, with a blunt object, push the LED boards out from the inside of the X5 shell
- - Pull each LED board out through the hole the clip was secured in
- Remove the 3 screws holding the red flight control unit board in place on the drone shell
- Remove the power switch and camera board
- - Held in place by the _two lower screws_ on the side of where the FCU was screwed in
- - Lift the board out, but _**do not** pull it out by the wires_ as they are likely to break off if you do so
- Thread the battery cable from the FCU out of the shell
- Set the shell with the gears to the side, for extracting the gears/shafts/bearing-sleeve later 

## - Part 2 Building the Badge Flight Control Unit Board
**_Preparing the FCU for Mounting_**

[YouTube Video on how to prepare the red FCU board from the Syma X5 and the badge's FCU mounting board](https://youtu.be/R4xicgeznok)

- Organize the parts of the FCU
- - Motors each laid out to their respective corners off the board
- - LED boards placed together and twisted, just to keep them together
- - Power switch and camera board _gently_ placed next to the FCU (_wires remain intact_!)
- Take each motor set and cut the wires, _leaving approx 1.5 inches attached to the FCU_
- - Place motors aside for now, will need them when we put the motor mounts on the badge
- Cut the LED board wires, leaving just enough attached to the board (say .25 inches) to see their color
- - The LED boards can now be placed into you generic project box, as _we won't use them_
- Trim and tin the ends of the motor wires still attached to the FCU 
- - To prepare them to be soldered to the badge's FCU mounting board
- - **_DO NOT APPLY HEAT to the WIRES_** for more then **_3-4 SECONDS_**!
- - - There are _diodes_ on the bottom of the FCU board that _do NOT like heat_, and **_WILL POP & BE DESTROYED if overheated_**.
- - - - Diode part number is 1N5819HW-7-F, Schottky diode SOD-123 diode 40V 1A 
- - - - - [Mouser](https://www.mouser.com/ProductDetail/Diodes-Incorporated/1N5819HW-7-F) sells them for about 25 cents each
- - - - - [AliExpress](https://www.aliexpress.com/premium/1N5819HW%25252d7%25252dF.html) for about a penny a piece
- _Optional_ LED Repair
- - If you so _desire_ (and are ok at surface mount soldering, or want to try it for the first time) there is a _green LED on the mounting board that needs to be rotated_
- - - Was placed on the board in the wrong orientation, neg to pos, pos to neg
- - _**NOT** required_, as the board is fully functional without it
- - - Board was designed with a green and red LEDs on each side of the board, the green one on the opposite side works fine


**Attaching the FCU to the Badge's FCU Mounting Board**

[YouTube Video on how to connect and secure the red FCU board from the Syma X5 to the badge's FCU mounting board](https://youtu.be/zcTHBf3KN8M)

- Prepare the badge's FCU mounting board
- - Tin the _motor pads_ 
- - - Two per motor
- - - 8 in total
- - Tin the _LED pads_
- - - One set for the red LEDs on the badge's FCU mounting board
- - - One set for the green LEDs
- - - 4 pads in total
- - - Found on the rear or back of the badge's FCU mounting board, though wire color placement is found on the front
- - - - _Yeah, I suck!  Build your own badge some time and we can share a beer over both our mistakes!_
- Attach the red FCU to the badge's FCU mounting board _loosely_ with zip ties 
- - Both holes on the left
- - NOT the one on the top right
- - - Need access to the LED wire pads on the RED FCU that would be blocked if this zip tie is placed
- Solder the motor wires from the red FCU to their respective pads on the badge's FCU mounting board
- - **_DO NOT APPLY HEAT to the WIRES_** for more then **_3-4 SECONDS_**!
- - - There are _diodes_ on the bottom of the FCU board that _do NOT like heat_, and **_WILL POP & BE DESTROYED if overheated_**.
- - _Heat the pad_ on the badge's FCU mounting board _first_, till molten
- - _Then place the wire into the molten solder on the pad_, touching it to the soldering iron _**for no more then 3-4 seconds!**_
- - - Diode part number is 1N5819HW-7-F, Schottky diode SOD-123 diode 40V 1A 
- - - - [Mouser](https://www.mouser.com/ProductDetail/Diodes-Incorporated/1N5819HW-7-F) sells them for about 25 cents each
- - - - [AliExpress](https://www.aliexpress.com/premium/1N5819HW%25252d7%25252dF.html) for about a penny a piece
- Solder the LED wires to from the red FCU to their respective pads on the badge's FCU mounting board
- - - Found on the rear or back of the badge's FCU mounting board, though wire color placement is found on the front
- - - - _Yeah, AGAIN, I suck!  Have you built your own badge yet so we can share a beer over both our mistakes?_
- Solder wires from the red FCU board's _**B-**_ and _**B+**_ to the badge's FCU mounting board's **_+ Batt - pads_**
- - Use a larger gauge wire to match the one from the battery cable on the red board, if possible.
- - - Sorry, I did _not_ supply larger gauge wire in the kit (_Yeah, I SUCK, I KNOW!!_)
- Time for some hot glue
- - To the base of the antenna
- - - Reinforces the soldered joint
- - - - Point of failure, joint is weak and _may break if antenna moved too many times_
- - To the bottom of the Power and Camera Port board, to attach it to the badge's FCU mounting board


 


## STEPS for BUILDING MAP BOARD 
- solder caps and filter
- solder ICs
- solder antenna 
- Prepare for front power LED Move
- - move to the right, solder left edge of LED to right pad
- - cut the black wire completely off one of the 2-battery holders
- - - ** this battery holder will now be the back left battery holder
- - solder the cut black wire 
- - - large top pad on the 3.3 v-reg
- solder speaker on back
- move front LED and solder to 3.3 v-reg
- LCD Screen socket: bend and solder
- joy sticks
- - Dark Green joystick on left
- - bend 3 pins from outside in slightly \ | /
- - bend corner pins our slightly at 45 away from badge 
- - start from bottom pins then side pins
- - ensure the 3 pins of each pot come through
- Header Socket pins soldered
- prep back left battery socket
- - ensure the black wire is totally cut off
- - shorten red wire to 1/4" and tin end
- prep back right battery socket
- - mount to back of map with double sided tape along right edge
- - thread red/blk wires through the header socket pins
- - solder black wire to neg (back right) battery hole
- - solder red wire to black terminal of left battery socket
- solder the left battery socket 1/4" red wire to left battery hole on back of map board
- mount left battery socket to map board with double-sided tape just below the 
- Thread LCD Screen wire to from front through to back of badge
- - wrap around socket and connect
- Put the Joy Sticks on
- - Finish by putting the skull caps on the joy sticks!
- - - invert the cap on a finger
- - - - Roll inside out down the thumb or index finger
- - - Balance on the top of the joy stick
- - - - Line up the skull inside the rolled cap so it has the proper orientation
- - - - Roll down the edge of the cap at one point and roll it around the rest of the joy stick
- Finalizing the front power LED Move
- - solder the cut black wire 
- - - to the right side of the LED

 [Next Case]
(#anchors-in-markdown)

