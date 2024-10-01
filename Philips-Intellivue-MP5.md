Prior work on Philips Intellivue mp5 patient monitor::
There are known exploits on the operating system of the Intellivue mp5 unfortunately there is very little documentation on exploitation and nothing on active pentesting against the device so there is not a lot of prior work on the MP5 monitor specifically. Even though there are no tests for the Intellivue mp5, there have been tests done on other types of patient monitors which can be used as a point of reference for active exploitation. While these tests are helpful, just like with the MP5 there is very little to find in regards to past pentests against monitors. Having such little documentation/tests against patient monitors will make testing the Intellivue difficult but will also make this project more interesting as it is covering a mostly unexplored topic
 
In one test against an unnamed monitor, researchers exploited the health level 7 v2 (HL7v2) messaging system used on clinical data systems [1]. Patient data can be transferred between systems through a scannable barcode so they performed this exploit using a scannable barcode to deploy the payload onto the monitor.


It should be noted that complete HL7v2 messages cannot be injected, however enough can be injected into to falsify patient data onto the device which can lead to misdiagnosis or not getting the proper treatment needed. While this manipulation of data can seem small, the consequences can be massive and potentially fatal.


Claroty’s Team82 did a talk/presentation on attacking a patient monitor through remote access. They describe the process of disassembling the monitor to analyze the hardware and PCBs of the device as well as how they remotely accessed the monitor. For accessing the monitor they made a backdoor in which they also made a custom phone app to use the backdoor with. Through the backdoor they were able to use code injection to alter the data for vitals on the monitor, which similar to the other example, can have devastating effects on a patient. The researchers were also able to inject malware into the system through the backdoor which they demonstrate in the video.

References:
 [1]Suleder, J. (2020a, April 23). Medical device security: HL7V2 injections in patient monitors. Insinuator.net. https://insinuator.net/2020/04/hl7v2-injections-in-patient-monitors/
[2] Preminger, A., & Brizinov, S. (2023, January 10). Team82 Patient Monitoring System Hacking. YouTube. https://www.youtube.com/watch?v=lHZtDS7jPbo






