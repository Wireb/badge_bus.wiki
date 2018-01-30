# Introduction
The main purpose of this project is to create a standard interface that all the various official and unofficial badges can communicate over at large events. This interface is aimed to be accessible by all classes of processors and is intentionally kept on the low feature side. Due to the short runway for the 2018 conferences I am mainly concentrating on the wired interface option. I do want to expand this spec to include one or more wireless interfaces in the future. <br>
<br>
Send any feedback via tweet or direct message to https://twitter.com/wireengineer

# Hardware
## Wired interface
The good folks over at QueerCon found a excellent Hermaphroditic Board to Board connector for their 2017 badge. <br/>
![connector](https://media.digikey.com/Photos/FCI%20Photos/10120045-400LF_sml.jpg)<br/>
Decided to pick up the same one for the badge bus wired hardware interface. The reason I like this is the exact same connector can be on each side of the link and it has some miss plug prevention build right in. The connector is a FCI SSL RCPT & BLADE 4POS 3MM PN 10120045-401LF. Digikey stocks them in small quantities under PN 609-5015-1-ND here:<br> 
https://www.digikey.com/product-detail/en/amphenol-fci/10120045-401LF/609-5015-1-ND/5731726<br>
There is also a version without the mounting pegs and instead 2 extra solder pads available under FCI PN 10120045-400LF / Digikey PN 609-4673-1-ND here:<br>
https://www.digikey.com/product-detail/en/amphenol-fci/10120045-400LF/609-4673-1-ND/4128733<br>
(Note picture above is of the non peg version 10120045-400LF. Also the non peg version is a slightly more expensive than the peg version of the same connector.) <br>
### footprints and physical pin outs
I have included KiCad physical libraries (under KiCad/pretty/FCI.pretty) for both peg, non peg, and a universal symbol that will take either. For a logical symbol use any standard 4 pin (pins numbered 1 to 4) for the peg version. For the non peg versions use a 6 pin symbol (numbered 1 to 6). Note in this case pins 5 and 6 are the 2 mounting tabs and can be left disconnected. Typically I connect this pads to the ground fill for better mechanical stability to reduce the chance the pads are ripped off the card. If you are drawing your own symbol I arbitrary set pin one to the left most pin when looking into the connector contacts when mounted on top of a PCB surface. When 2 connectors are plugged into each other the signals twist as shown:

| Connector 1  | Connector 2 |
| --- | --- |
| 1  | 4  |
| 2  | 3  |
| 3  | 2  |
| 4  | 1  |

This twist removes the need to have a inbound and outbound port on the badge as TX and RX will be swapped properly when plugged in. 
### Logical pin out


## Wireless interface
I am currently looking for opinions on wireless options. My current thoughts on requirements is low cost / power device that is available in mass quantity. Some good options out there like the ESP series but at this time we cannot get them in large enough quantities (30k+) reliably to use them in a design. As for protocol open to just about anything. WiFi, BT, LoRa others?

# Software 

