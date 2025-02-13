# Moving the Setup

After preparing the chip for connection to the Arduino, I realized that the VR table I had was missing the cables to connect the pins to the base of the table. To resolve this and to hopefully prevent further issues from a lack of equipment, I tore down the setup and moved it to the Leahy Center. Then, I re-set up the chip on the VR table, now with the cords, as seen below. 

![IMG_0878](https://github.com/user-attachments/assets/93543220-53a9-4aa7-9150-ec9e97661415)

The VR pins were attached in a counterclockwise manner, starting with the top left (L5). The below version of the chip diagram is reversed to match the face-up chip (as per the previous progress report) and the utilized pins on the chip are highlighted. 

![IMG_0769](https://github.com/user-attachments/assets/f4a3c396-afbd-455d-ad69-f1406975f1c3)

The pins on the chip correspond to the ports on the VR table as follows:

Address Pin (A2): L5

Chip Enable (CE): L4

Input/Output Pin (I/O0): L3

Write Enable(WE): L2

Output Enable (OE): R5

Byte Low Enable (BLE): R4

Ground (Vss): R3

Voltage (Vcc): connected directly to the 1.8V port on the VR table.

In order to test that none of the pins connected to the VR table arms were touching, I used an AstroAI AM33D multimeter to test for crossover. Two cords were connected to the multimeter, each with pins on the end. Then, I held those pins to two of the plugs at the end of the cords connected to the pins on the VR table (the black and red cords seen in the earlier image). If the pins on the VR table connected to those cords were touching, the multimeter would make a sound. I repeated this process for each pair of pins that were closely situated on the chip, and none were touching. 
