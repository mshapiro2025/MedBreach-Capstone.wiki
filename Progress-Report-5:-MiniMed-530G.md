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

The next step was to use a logic analyzer to test for 

![IMG_0879](https://github.com/user-attachments/assets/d37d1f0a-9ef1-42f9-af0f-3b358cde86e6)

<img width="862" alt="Screenshot 2025-02-13 at 3 21 48 PM" src="https://github.com/user-attachments/assets/9108a6be-3ba7-4430-9171-dfd8ec9b6841" />

Confirmed WE, CE, BLE

Connected to address pin

<img width="334" alt="Screenshot 2025-02-13 at 3 29 02 PM" src="https://github.com/user-attachments/assets/884f2c76-e1f3-4ef6-a94e-6b9a15813a45" />
Testing just sending 0x01 to the Arduino
<img width="844" alt="Screenshot 2025-02-13 at 3 29 38 PM" src="https://github.com/user-attachments/assets/2de78ab5-b010-4202-aa78-fbad74c78e69" />
Logic capture of address pin
<img width="858" alt="Screenshot 2025-02-13 at 3 30 51 PM" src="https://github.com/user-attachments/assets/3edffb97-ff59-4f99-bcd3-60e5c6117e8d" />
Logic capture of I/O pin

<img width="858" alt="Screenshot 2025-02-13 at 3 34 25 PM" src="https://github.com/user-attachments/assets/0055f61b-d9f1-4796-9692-618a69056b0b" />
Logic capture of I/O pin with 0x32 sent

<img width="850" alt="Screenshot 2025-02-13 at 3 40 13 PM" src="https://github.com/user-attachments/assets/da86d5de-767d-4790-a543-dc89ebe587cf" />
Logic capture of I/O pin with loop

Problem: seeing I/O data through the logic analyzer but not in the Arduino IDE. 

<img width="983" alt="Screenshot 2025-02-13 at 3 59 36 PM" src="https://github.com/user-attachments/assets/7ae9cb7b-aec3-4dd6-8f7f-857032c2c57c" />
Saved 10-second data stream capture as binary and opened in 010 editor



