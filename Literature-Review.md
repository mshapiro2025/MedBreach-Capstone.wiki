# Literature Review

## Medical Device Cybersecurity

[Stakeholders' Perspectives on Wearable Internet of Medical Things Privacy and Security (International Journal of Computations, Information and Manufacturing, 2022)](https://doi.org/10.54489/ijcim.v2i2.109)
> 

https://doi.org/10.54489/ijcim.v2i2.114

https://doi.org/10.54489/ijcim.v1i1.32

https://doi.org/10.54489/ijcim.v2i2.106

https://doi.org/10.54489/ijcim.v2i2.107

## Medtronic Minimed 530G

Previous research has been performed to determine the internal functions of insulin pumps. There have been several examples of independent testing, like Jerome Radcliffe's examination of an insulin pump and continuous glucose monitor's data transmissions [3]. This study contains the steps taken to perform reconnaissance on the devices, capture data transmissions, and determine the methods of encoding of these transmissions to be able to replicate them. This indicates that Arduino radio frequency modules are a viable option for working with insulin pump data transmissions, as well as demonstrates the useful information that can be found in data sheets for microchips within insulin pumps. However, this document does not state what type of insulin pump this is, which makes it less useful for MiniMed-specific testing. 

There are other examples of MiniMed-specific testing being performed. A Youtube video from Antonis Karafotakis demonstrates how to disassemble the MiniMed 530G and labels the parts as the disassembly is performed [1]. This begins with identifying the external parts like the insulin reservoir, the battery compartment, and the end cap, before removing each to access the PCBs inside. The video then identifies a few of the internal elements, like the screen and a CMOS chip. However, several other internal elements remain unmarked. This video is extremely useful for learning how to disassemble the MiniMed 530G pump without any experimentation or potential unintended damage to the PCBs or chips inside. 

### Citations
1. Karafotakis, Antonis. “What’s inside an Insulin Pump - MiniMed530.” YouTube, YouTube, 19 Mar. 2019, www.youtube.com/watch?v=TqwQqCbmgoE. 
2. STAKEHOLDERS’ PERSPECTIVES ON WEARABLE INTERNET OF MEDICAL THINGS PRIVACY AND SECURITY. (2022). International Journal of Computations, Information and Manufacturing (IJCIM), 2(2). https://doi.org/10.54489/ijcim.v2i2.109
3. Radcliffe, Jerome. “Hacking Medical Devices for Fun and Insulin.” University of New Orleans, cs.uno.edu/~dbilar/BH-US-2011/materials/Radcliffe/BH_US_11_Radcliffe_Hacking_Medical_Devices_WP.pdf. Accessed 29 Sept. 2024. 
4. “CVE-2018-14781.” NIST National Vulnerability Database, 13 Aug. 2018, nvd.nist.gov/vuln/detail/CVE-2018-14781. 