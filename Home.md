# Introduction
The main purpose of this project is to create a standard interface that all the various official and unofficial badges can communicate over at large events. This interface is aimed to be accessible by all classes of processors and is intentionally kept on the low feature side. Due to the short runway for the 2018 conferences I am mainly concentrating on the wired interface option. I do want to expand this spec to include one or more wireless interfaces in the future. 

# Hardware
## Wired interface
The good folks over at QueerCon found a excellent Hermaphroditic Board to Board connector for their 2017 badge. <br/>
![connector](https://media.digikey.com/Photos/FCI%20Photos/10120045-400LF_sml.jpg)<br/>
Decided to pick up the same one for the badge bus wired hardware interface. The reason I like this is the exact same connector can be on each side of the link and it has some miss plug prevention build right in. The connector is a FCI SSL RCPT & BLADE 4POS 3MM PN 10120045-401LF. Digikey stocks them in small quantities under PN 609-5015-1-ND here:<br> 
https://www.digikey.com/product-detail/en/amphenol-fci/10120045-401LF/609-5015-1-ND/5731726<br>
There is also a version without the mounting pegs and instead 2 extra solder pads available under FCI PN 10120045-400LF / Digikey PN 609-4673-1-ND here:<br>
https://www.digikey.com/product-detail/en/amphenol-fci/10120045-400LF/609-4673-1-ND/4128733<br>
(Note picture above is of the non peg version 10120045-400LF. Also the non peg version is a slightly more expensive than the peg version of the same connector.) <br>
### footprints and pinouts
I have included KiCad libraries for both peg, non peg, and a universal symbol that will take either. If you are drawing your own symbol I arbitrary set pin one to the left most pin when looking into the connector contacts when mounted on top of a PCB surface. When 2 connectors are plugged into each other the signals twist as shown:
| Connector 1  | Connector 2 |
| ------------- | ------------- |
| 1  | 4  |
| 2  | 3  |
| 3  | 2  |
| 4  | 1  |



## Wireless interface
I am currently looking for opinions on wireless options. My current thoughts on requirements is low cost / power device that is available in mass quantity. Some good options out there like the ESP series but at this time we cannot get them in large enough quantities (30k+) reliably to use them in a design. As for protocol open to just about anything. WiFi, BT, LoRa others?

# Software 

