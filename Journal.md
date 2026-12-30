# date: 25/12

# time spent: 1.75 hr

## Processor power pins

## description:

So this is where the motherboard starts. I picked the NXP i.MX 8M Mini as the main chip. KiCad didn't have a ready-made symbol for it, so I had to create the symbol from the datasheet. This was difficult because the processor has a large number of pins, and each pin name and number had to be checked carefully. I started with the power and ground pins, grouping the different voltage pins correctly and making sure the ground connections were identified. Even a small pin-mapping mistake here could affect the whole board.

## Images:
<img width="862" height="752" alt="image" src="https://github.com/user-attachments/assets/5d02e41c-1d96-453a-92bd-ee9c4f6fd8f5" />
<img width="563" height="422" alt="image" src="https://github.com/user-attachments/assets/873d9f40-0ec8-4572-9269-a3a1a18fa127" />
<img width="493" height="752" alt="image" src="https://github.com/user-attachments/assets/a772380a-0e55-4231-b387-4459e07cc7d9" />

------

# date: 25/12

# time spent: 1.25 hr

## Small capacitors for the processor

## description:

Every power pin on the processor needs small capacitors close to it, to keep the voltage steady when the chip suddenly pulls more current. So this part is mostly the same thing again and again: go through each voltage, see how many capacitors it needs and what value, and add them. Not exciting, but the board won't work properly without it.

## Images:
<img width="530" height="500" alt="image" src="https://github.com/user-attachments/assets/70ac125c-eed5-4c48-bf25-6422f1286e13" />
<img width="451" height="517" alt="image" src="https://github.com/user-attachments/assets/0cd37ba6-bf0e-4bb1-a4eb-50ca9c6bda84" />
<img width="370" height="505" alt="image" src="https://github.com/user-attachments/assets/4fda514b-2bb4-4c8a-a1db-8b589ebc900f" />

------

# date: 25/12

# time spent: 1 hr

## Clocks and reset

## description:

The processor needs a clock to run, like a heartbeat. There is a 24 MHz crystal for the main chip and a slow 32.768 kHz one for keeping time. I also added the reset button and the pull-up resistors, so the chip doesn't restart by itself. Some test points went in too, so I can check these signals with a meter later.

## Images:
<img width="457" height="360" alt="image" src="https://github.com/user-attachments/assets/8f50767f-b875-4e29-85ac-217b1dcce0de" />
<img width="626" height="482" alt="image" src="https://github.com/user-attachments/assets/31f0434d-86c8-47fc-ae87-4a1e0a20557a" />
<img width="1338" height="365" alt="image" src="https://github.com/user-attachments/assets/9a61641e-501b-4675-86bd-02bd2698ae11" />
<img width="1116" height="412" alt="image" src="https://github.com/user-attachments/assets/c6574f0a-0812-4ec3-b970-f5f2ae79caa6" />

------

# date: 25/12

# time spent: 1.75 hr

## Memory (RAM)

## description:

This is the RAM. I went with LPDDR4, which is fast but not easy to work with. It has a lot of data lines going to the processor, and each one has to go to the right pin. After that came its power pins, its own set of capacitors, and a few resistors that need exact values. The empty pins are marked as not connected, so KiCad doesn't complain about them.

## Images:
<img width="947" height="427" alt="image" src="https://github.com/user-attachments/assets/79a42aba-1261-42cd-8a8f-a2b57fe38d3f" />
<img width="912" height="490" alt="image" src="https://github.com/user-attachments/assets/5cbe2582-0c3a-471d-a320-e4c69a8b5717" />
<img width="565" height="276" alt="image" src="https://github.com/user-attachments/assets/db35c90e-a33a-48d9-86ae-140075dddc58" />
<img width="452" height="762" alt="image" src="https://github.com/user-attachments/assets/c605a11e-e3d1-430a-bde8-b18e91f00df9" />
<img width="555" height="638" alt="image" src="https://github.com/user-attachments/assets/f59de1ca-f3e9-4bea-aa3d-d88668def687" />

------

# date: 25/12

# time spent: 1.75 hr

## Main power chip

## description:

The processor needs many voltages, and they have to turn on in the right order. Doing that with separate parts would be messy, so I used one chip made for this, the PCA9450. It takes 5 V and makes most of the voltages for the board. The coils and capacitors are on its right side, and the control lines from the processor are on the left.

## Images:
<img width="513" height="777" alt="image" src="https://github.com/user-attachments/assets/19097b10-79ee-4e1e-9329-ab8273f304f5" />
<img width="590" height="427" alt="image" src="https://github.com/user-attachments/assets/62c47e72-30d6-4f8e-b8fc-56ddbeeaeeea" />
<img width="752" height="712" alt="image" src="https://github.com/user-attachments/assets/2786de9c-6e1a-4f6e-aae7-f2559425bd53" />

------

# date: 26/12

# time spent: 1.5 hr

## 12 V input and 5 V supply

## description:

The board runs from a normal 12 V adapter. After the power jack there is a fuse, then a part that protects the board if the power is connected the wrong way round, and one more that takes care of voltage spikes. Then a converter brings 12 V down to 5 V for everything else. There is also a tiny regulator here that makes 1.2 V.

## Images:
<img width="592" height="578" alt="image" src="https://github.com/user-attachments/assets/61a66906-7b79-44af-8088-177c03740779" />
<img width="1198" height="570" alt="image" src="https://github.com/user-attachments/assets/e826620b-3d19-4814-83c1-e9356b64c48c" />
<img width="876" height="722" alt="image" src="https://github.com/user-attachments/assets/8e427d7a-beca-449f-999c-c34804ac9d01" />
<img width="1075" height="442" alt="image" src="https://github.com/user-attachments/assets/24cec55a-7eb7-4ee6-b833-0b564e97b3cf" />

------

# date: 26/12

# time spent: 1.5 hr

## Storage and boot settings

## description:

This is the 16 GB storage chip, where the operating system will sit. I decided the board should start only from this chip, no SD card, just to keep it simple. The resistors in the last photo tell the processor where to look when it turns on. The two big blocks full of crosses are only pins that aren't used.

## Images:
<img width="617" height="567" alt="image" src="https://github.com/user-attachments/assets/f65f44cc-eb31-4eee-a38b-ac75339a8a04" />
<img width="677" height="667" alt="image" src="https://github.com/user-attachments/assets/2fefac28-dc5a-4b09-b394-8f64c8e98431" />





------

# date: 26/12

# time spent: 1.5 hr

## USB ports

## description:

I wanted two USB ports on the board. Each one has a small switch chip that cuts the power if something plugged in takes too much current. Each one also has a protection chip, so a static shock from your hand doesn't kill the processor. The rest is a few resistors, capacitors and test points around them.

## Images:

------

# date: 26/12

# time spent: 1.75 hr

## HDMI output

## description:

The processor doesn't have HDMI by itself, so a converter chip (ADV7535) goes in between. It takes the display signal from the processor and turns it into HDMI. Then there are filters and protection parts before the connector. This chip also wants a few clean supplies of its own, that's why there are so many small parts in the last photo.

## Images:

------

# date: 26/12

# time spent: 1.75 hr

## Ethernet

## description:

This one is for the network port. I used the AR8031, because NXP uses it too, so there is something to compare with. It needs its own 25 MHz crystal and a lot of small parts around it. The chip and the processor don't use the same voltage on some lines, so two small converter chips sit in between. The port also has its LEDs.

## Images:

------

# date: 27/12

# time spent: 1.5 hr

## Audio

## description:

For sound I used the SGTL5000 chip. The board has three jacks: headphone, line out and microphone. The audio ground is kept separate and joins the main ground at only one point, because otherwise you can hear noise from the rest of the board.

## Images:

------

# date: 27/12

# time spent: 1.5 hr

## Camera and display connectors

## description:

I added one camera and one display connector, in the Raspberry Pi style, because those cables and modules are easy to get. The processor has only one display output, and HDMI already uses it. So I added a switch chip which sends the signal either to HDMI or to the display. These photos show 4 data lanes for the display. Later, during routing, I changed the display to 2 lanes.

## Images:

------

# date: 27/12

# time spent: 1.5 hr

## Extra pins and headers

## description:

This part is for connecting other things later. There is a pin header with free pins, two serial ports for debugging, and connectors for I2C and SPI. The outside world mostly uses 3.3 V and the processor uses 1.8 V here, so small converter chips go in between. Protection chips are there too, because people will touch these pins.

## Images:

------

# date: 27/12

# time spent: 1.75 hr

## Processor signals and debug port

## description:

This is the biggest symbol of all, with all the signal pins of the processor: memory, USB, network, display, audio, everything. Each pin got a name so it connects to the right block. I also added the debug connector, two power LEDs, an on/off button and test points. With this, the schematic side was complete.

## Images:

------

# date: 28/12

# time spent: 1.75 hr

## Placing the connectors

## description:

Now the PCB. I started with the connectors, because their place is more or less fixed. They have to be at the edge so a cable can go in. The audio jacks are on the left, power, HDMI, USB and network on the top, camera and display on the right, and pin headers at the bottom. The protection parts stay close to their connectors. I also made the board bigger, because everything was too tight.

## Images:

------

# date: 28/12

# time spent: 1 hr

## Placing the power section

## description:

This is the 12 V to 5 V part. It looks small, but placing matters a lot here. The big coil and the capacitors have to be close to the chip, or it can make noise and disturb the rest of the board. The names are overlapping in the photo, so that still needs cleaning.

## Images:

------

# date: 28/12

# time spent: 1.75 hr

## Placing the processor, memory and storage

## description:

This is the most crowded place on the board. The processor is in the middle, the RAM is on its left and the storage chip is on its right. They are close together because the memory lines should be short. All the thin blue lines are connections still to be routed, and seeing so many of them shows how much work is left.

## Images:

------

# date: 29/12

# time spent: 1 hr

## First tracks: power input

## description:

The first tracks are the power input: from the jack to the fuse, then the protection part, and then on to the rest. These are wider than the others because all the current of the board goes through here.

## Images:

------

# date: 29/12

# time spent: 1.5 hr

## Tracks around HDMI

## description:

This is near the HDMI chip. The pins are very small and very close to each other, so there is not much space for a track. Some lines had to go down to another layer and come out somewhere else, that's the orange one in the photo.

## Images:

------

# date: 29/12

# time spent: 30 to 40 hr

## Routing the full board

## description:

This is the full board while the routing was still going on. It has 8 layers and more than 500 components, so routing it was a major challenge. I had to work through a large number of connections while keeping tracks clear of one another and choosing suitable paths across the different layers. The processor, memory and other high-speed interfaces made the routing especially difficult because their signal paths need careful planning. I checked the routing in KiCad as I worked through the board.

## Images:

------

# date: 30/12

# time spent: 0.5 hr

## First error check

## description:

I ran the error check in KiCad and it showed more than 1000 errors, with 33 connections still open. It looks scary, but many of them were the same problem repeated. In the photo, most are about the copper ring around the small holes being too thin.

## Images:

------

# date: 30/12

# time spent: 8 to 10 hr

## Fixing the errors

## description:

After several rounds of checking and correcting the PCB, the errors came down to around 450, with only 1 open connection remaining. Most of the remaining issues involved pairs of signal tracks that needed to be the same length. Finding and correcting these problems was difficult because the connections had to be checked carefully without creating new clearance or routing issues. I continued reviewing the board in KiCad until the check showed 0 errors. Around 400 warnings are still present, mostly related to printed text on the board. The board is not ready to order yet because the memory signal lengths still need to be matched.

## Images:
