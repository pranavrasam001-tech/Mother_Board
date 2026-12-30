# date: 25/12

# time spent: 1.75 hr

## Processor power pins

## description:

So this is where the motherboard starts. I picked the NXP i.MX 8M Mini as the main chip. KiCad didn't have a ready-made symbol for it, so I had to create the symbol from the datasheet. This was difficult because the processor has a large number of pins, and each pin name and number had to be checked carefully. I started with the power and ground pins, grouping the different voltage pins correctly and making sure the ground connections were identified. Even a small pin-mapping mistake here could affect the whole board.

## Images:

![Journal image](images/image_001.png)

![Journal image](images/image_002.png)

![Journal image](images/image_003.png)

------

# date: 25/12

# time spent: 1.25 hr

## Small capacitors for the processor

## description:

Every power pin on the processor needs small capacitors close to it, to keep the voltage steady when the chip suddenly pulls more current. So this part is mostly the same thing again and again: go through each voltage, see how many capacitors it needs and what value, and add them. Not exciting, but the board won't work properly without it.

## Images:

![Journal image](images/image_005.png)

![Journal image](images/image_006.png)

![Journal image](images/image_007.png)

------

# date: 25/12

# time spent: 1 hr

## Clocks and reset

## description:

The processor needs a clock to run, like a heartbeat. There is a 24 MHz crystal for the main chip and a slow 32.768 kHz one for keeping time. I also added the reset button and the pull-up resistors, so the chip doesn't restart by itself. Some test points went in too, so I can check these signals with a meter later.

## Images:

![Journal image](images/image_008.png)

![Journal image](images/image_009.png)

![Journal image](images/image_010.png)

![Journal image](images/image_011.png)

------

# date: 25/12

# time spent: 1.75 hr

## Memory (RAM)

## description:

This is the RAM. I went with LPDDR4, which is fast but not easy to work with. It has a lot of data lines going to the processor, and each one has to go to the right pin. After that came its power pins, its own set of capacitors, and a few resistors that need exact values. The empty pins are marked as not connected, so KiCad doesn't complain about them.

## Images:

![Journal image](images/image_012.png)

![Journal image](images/image_013.png)

![Journal image](images/image_014.png)

![Journal image](images/image_015.png)

![Journal image](images/image_016.png)

------

# date: 25/12

# time spent: 1.75 hr

## Main power chip

## description:

The processor needs many voltages, and they have to turn on in the right order. Doing that with separate parts would be messy, so I used one chip made for this, the PCA9450. It takes 5 V and makes most of the voltages for the board. The coils and capacitors are on its right side, and the control lines from the processor are on the left.

## Images:

![Journal image](images/image_017.png)

![Journal image](images/image_018.png)

![Journal image](images/image_019.png)

------

# date: 26/12

# time spent: 1.5 hr

## 12 V input and 5 V supply

## description:

The board runs from a normal 12 V adapter. After the power jack there is a fuse, then a part that protects the board if the power is connected the wrong way round, and one more that takes care of voltage spikes. Then a converter brings 12 V down to 5 V for everything else. There is also a tiny regulator here that makes 1.2 V.

## Images:

![Journal image](images/image_020.png)

![Journal image](images/image_021.png)

![Journal image](images/image_022.png)

![Journal image](images/image_023.png)

------

# date: 26/12

# time spent: 1.5 hr

## Storage and boot settings

## description:

This is the 16 GB storage chip, where the operating system will sit. I decided the board should start only from this chip, no SD card, just to keep it simple. The resistors in the last photo tell the processor where to look when it turns on. The two big blocks full of crosses are only pins that aren't used.

## Images:

![Journal image](images/image_024.png)

![Journal image](images/image_025.png)

![Journal image](images/image_026.png)

![Journal image](images/image_027.png)

------

# date: 26/12

# time spent: 1.5 hr

## USB ports

## description:

I wanted two USB ports on the board. Each one has a small switch chip that cuts the power if something plugged in takes too much current. Each one also has a protection chip, so a static shock from your hand doesn't kill the processor. The rest is a few resistors, capacitors and test points around them.

## Images:

![Journal image](images/image_028.png)

![Journal image](images/image_029.png)

![Journal image](images/image_030.png)

![Journal image](images/image_031.png)

![Journal image](images/image_032.png)

------

# date: 26/12

# time spent: 1.75 hr

## HDMI output

## description:

The processor doesn't have HDMI by itself, so a converter chip (ADV7535) goes in between. It takes the display signal from the processor and turns it into HDMI. Then there are filters and protection parts before the connector. This chip also wants a few clean supplies of its own, that's why there are so many small parts in the last photo.

## Images:

![Journal image](images/image_033.png)

![Journal image](images/image_034.png)

![Journal image](images/image_035.png)

![Journal image](images/image_036.png)

![Journal image](images/image_037.png)

![Journal image](images/image_038.png)

------

# date: 26/12

# time spent: 1.75 hr

## Ethernet

## description:

This one is for the network port. I used the AR8031, because NXP uses it too, so there is something to compare with. It needs its own 25 MHz crystal and a lot of small parts around it. The chip and the processor don't use the same voltage on some lines, so two small converter chips sit in between. The port also has its LEDs.

## Images:

![Journal image](images/image_039.png)

![Journal image](images/image_040.png)

![Journal image](images/image_041.png)

![Journal image](images/image_042.png)

![Journal image](images/image_043.png)

![Journal image](images/image_044.png)

------

# date: 27/12

# time spent: 1.5 hr

## Audio

## description:

For sound I used the SGTL5000 chip. The board has three jacks: headphone, line out and microphone. The audio ground is kept separate and joins the main ground at only one point, because otherwise you can hear noise from the rest of the board.

## Images:

![Journal image](images/image_045.png)

![Journal image](images/image_046.png)

![Journal image](images/image_047.png)

![Journal image](images/image_048.png)

------

# date: 27/12

# time spent: 1.5 hr

## Camera and display connectors

## description:

I added one camera and one display connector, in the Raspberry Pi style, because those cables and modules are easy to get. The processor has only one display output, and HDMI already uses it. So I added a switch chip which sends the signal either to HDMI or to the display. These photos show 4 data lanes for the display. Later, during routing, I changed the display to 2 lanes.

## Images:

![Journal image](images/image_049.png)

![Journal image](images/image_050.png)

![Journal image](images/image_051.png)

------

# date: 27/12

# time spent: 1.5 hr

## Extra pins and headers

## description:

This part is for connecting other things later. There is a pin header with free pins, two serial ports for debugging, and connectors for I2C and SPI. The outside world mostly uses 3.3 V and the processor uses 1.8 V here, so small converter chips go in between. Protection chips are there too, because people will touch these pins.

## Images:

![Journal image](images/image_052.png)

![Journal image](images/image_053.png)

![Journal image](images/image_054.png)

![Journal image](images/image_055.png)

![Journal image](images/image_056.png)

![Journal image](images/image_057.png)

![Journal image](images/image_058.png)

![Journal image](images/image_059.png)

------

# date: 27/12

# time spent: 1.75 hr

## Processor signals and debug port

## description:

This is the biggest symbol of all, with all the signal pins of the processor: memory, USB, network, display, audio, everything. Each pin got a name so it connects to the right block. I also added the debug connector, two power LEDs, an on/off button and test points. With this, the schematic side was complete.

## Images:

![Journal image](images/image_060.png)

![Journal image](images/image_061.png)

![Journal image](images/image_062.png)

![Journal image](images/image_063.png)

![Journal image](images/image_064.png)

![Journal image](images/image_065.png)

![Journal image](images/image_066.png)

------

# date: 28/12

# time spent: 1.75 hr

## Placing the connectors

## description:

Now the PCB. I started with the connectors, because their place is more or less fixed. They have to be at the edge so a cable can go in. The audio jacks are on the left, power, HDMI, USB and network on the top, camera and display on the right, and pin headers at the bottom. The protection parts stay close to their connectors. I also made the board bigger, because everything was too tight.

## Images:

![Journal image](images/image_067.png)

![Journal image](images/image_068.png)

![Journal image](images/image_069.png)

![Journal image](images/image_070.png)

![Journal image](images/image_071.png)

![Journal image](images/image_072.png)

------

# date: 28/12

# time spent: 1 hr

## Placing the power section

## description:

This is the 12 V to 5 V part. It looks small, but placing matters a lot here. The big coil and the capacitors have to be close to the chip, or it can make noise and disturb the rest of the board. The names are overlapping in the photo, so that still needs cleaning.

## Images:

![Journal image](images/image_073.png)

------

# date: 28/12

# time spent: 1.75 hr

## Placing the processor, memory and storage

## description:

This is the most crowded place on the board. The processor is in the middle, the RAM is on its left and the storage chip is on its right. They are close together because the memory lines should be short. All the thin blue lines are connections still to be routed, and seeing so many of them shows how much work is left.

## Images:

![Journal image](images/image_074.png)

------

# date: 29/12

# time spent: 1 hr

## First tracks: power input

## description:

The first tracks are the power input: from the jack to the fuse, then the protection part, and then on to the rest. These are wider than the others because all the current of the board goes through here.

## Images:

![Journal image](images/image_075.png)

------

# date: 29/12

# time spent: 1.5 hr

## Tracks around HDMI

## description:

This is near the HDMI chip. The pins are very small and very close to each other, so there is not much space for a track. Some lines had to go down to another layer and come out somewhere else, that's the orange one in the photo.

## Images:

![Journal image](images/image_076.png)

------

# date: 29/12

# time spent: 30 to 40 hr

## Routing the full board

## description:

This is the full board while the routing was still going on. It has 8 layers and more than 500 components, so routing it was a major challenge. I had to work through a large number of connections while keeping tracks clear of one another and choosing suitable paths across the different layers. The processor, memory and other high-speed interfaces made the routing especially difficult because their signal paths need careful planning. I checked the routing in KiCad as I worked through the board.

## Images:

![Journal image](images/image_077.png)

------

# date: 30/12

# time spent: 0.5 hr

## First error check

## description:

I ran the error check in KiCad and it showed more than 1000 errors, with 33 connections still open. It looks scary, but many of them were the same problem repeated. In the photo, most are about the copper ring around the small holes being too thin.

## Images:

![Journal image](images/image_078.png)

------

# date: 30/12

# time spent: 8 to 10 hr

## Fixing the errors

## description:

After several rounds of checking and correcting the PCB, the errors came down to around 450, with only 1 open connection remaining. Most of the remaining issues involved pairs of signal tracks that needed to be the same length. Finding and correcting these problems was difficult because the connections had to be checked carefully without creating new clearance or routing issues. I continued reviewing the board in KiCad until the check showed 0 errors. Around 400 warnings are still present, mostly related to printed text on the board. The board is not ready to order yet because the memory signal lengths still need to be matched.

## Images:

![Journal image](images/image_079.png)

![Journal image](images/image_080.png)
