# MiniMed 530G Teardown

## Teardown Process

### Removing End Cap

* use small, sharp utensils (ex. pocket knife) to remove glue from end seam
* use heat gun on glue on end seam
* put pump in vice
* wedge small tool (ex. flathead screwdriver) in end seam
* use hammer or other blunt object to hit end of small tool
* once pump end cap is off, remove ribbon cable from end cap and put end cap aside
* use pliers to remove PCB stack
* separate PCBs

## Chip Analysis

Two notable chips were identified, all on the front of PCB 2. The lowest chip on the board is a Cypress 48-pin FBGA static RAM chip.

This chip will require chip-off analysis, so further investigation of its use was postponed.&#x20;

The highest chip on the board is a Hitachi H8/3067 series CPU. The data sheet is below:&#x20;

{% embed url="https://www.farnell.com/datasheets/101894.pdf" %}

By searching in the data sheet for information regarding exploitable protocols (UART, JTag, etc.), we discovered that this chip utilizes UART.&#x20;

The next step is to identify which pins are the UART pins. By searching for serial communications in the list of pins, we can find the Tx and Rx pins listed and correlate those IDs to the chip diagram. We can also identify the VCC and VSS pins for ground and voltage.&#x20;


## Chip Exploitation

Since the 48-pin FBGA chip requires chip-off analysis with a custom tool for its form factor, we began with the Hitachi CPU. Our chip analysis informed us that this chip had two sets of pins (pins 12-15) that use UART, which is potentially exploitable. Since the power source for the device has been removed, the device must be powered using alternate methods. Before attempting to use a DC power source, the chip must be tested for functionality. By using a VR table to make connections to the individual pins, we can avoid soldering.&#x20;

Four of the arms on the VR table were attached to four pins: VCC (Pin 1), VSS (Pin 11), Tx (Pin 13), and Rx (Pin 15). A camera aimed at the CPU and connected to a monitor was used to get a close-up of the pins and make the connections properly.

Once the pins were connected, the four arms of the VR table could be used to connect the chip to an Attify Badge. The ground pin on the CPU was connected to a ground pin on the Badge, the voltage pin on the CPU was connected to a 5V pin on the Badge, and the Tx and Rx pins on the CPU were connected to the Rx and Tx pins on the badge, respectively. The Badge was then connected to a Kali Linux laptop. The following commands allowed us to see the connected Badge and test for data flow:

```
ls /dev
sudo screen /dev/ttyUSB0 115200
```

In the screen command, "ttyUSB0" is the name of the USB as found using the first command, and 115200 is a random bit rate. After a few moments of the screen command being active, data appeared. It was illegible, indicating that the bit rate was incorrect, but it verifies that data is flowing and the chip is powered.&#x20;

The next step was to perform a logic capture to visualize the data flow with a Saleae Logic Analyzer. The ground cable connecting the VR table to the Attify Badge was removed, as were the Tx and Rx cables. One ground cable on the Saleae was connected to the VR table where the chip's ground pin was, and another was connected to the Attify Badge's ground pin. Two non-ground cables on the Saleae were connected to the VR table where the Tx and Rx pins were. The voltage cable was left on the Attify Badge, and the Badge was unplugged from the Kali laptop.&#x20;

We downloaded Saleae's Logic 2 application onto a separate Windows laptop and opened it, then selected the Saleae device and started a logic capture before plugging the Badge back into the Kali laptop to power it again. Once it was powered, the logic analyzer showed data and voltage movement. It was determined based on the logic analyzer that utilizing this chip may not yield a shell, so the testing switched to the static RAM chip.&#x20;

# Moving Forward

Practice soldering- will need to solder to the pins on the bottom of the static RAM

Take static ram chip off with chip-off
> Set PCB with RAM on hot plate- preheat with heating function on hot plate to 200-300 degrees Celsius. 
> Apply flux to the PCB while preheating.
> Begin to apply heat with the hot air gun at 300-500 degrees Celsius around the edges of the chip. 
> Continue to apply flux as heat is applied. 
> Test for movement with a pair of tweezers. If the chip is moving, remove immediately. 
> If necessary, leave the hot air gun suspended over the chip for a few minutes, then check again. 
> Once the chip is removed, this step is complete. 

Analyze static RAM sheet to determine what needs to happen to pull data
> Search data sheet for information regarding which pins take part in data transfer.
> Search data sheet for information regarding how those pins must be utilized.
> Search data sheet for information regarding how the pins must be manipulated to output data.

Connect static RAM chip to Arduino and write script to pull data
> Write Arduino script based off of information pulled from data sheet. 
> Solder wires to pins on static RAM chip based on information found on data sheet.
> Connect soldered wires to Arduino.
> Run Arduino script to obtain all information from static RAM chip.

Pull firmware and analyze with binwalk or dd
> Take data obtained from static RAM chip and analyze.
> Test binwalk and dd commands to see if the data obtained is a firmware image.
> If so, use binwalk and dd to extract firmware. 
> Search for useful information like data from pump usage, password hashes, etc.