####Open Systems Interconnection model (OSI model)
* Is reference model/conceptual model for how applications can communicate over a network.
* At each layer, certain things happen to the data that prepare it for the next layer.

#####Structure

|   | Layers    |Examples|
|-------|:-----------------|:------------------------------------|
|Host| 7.Application |[HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol), [FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol), [SMTP](https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol)|
|| 6.Presentation|[HTML](https://en.wikipedia.org/wiki/HTML), [CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets), [GIF](https://en.wikipedia.org/wiki/GIF)|
|layer| 5.Session     |[RFC](https://en.wikipedia.org/wiki/Remote_procedure_call), [SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security), [SQL](https://en.wikipedia.org/wiki/SQL)|
|| 4.Transport   |TCP, UDP|
|Media| 3.Network     |IPv4, IPv6, [Apple Talk](https://en.wikipedia.org/wiki/AppleTalk)|
|| 2.Data Link   |MAC, [IEEE 802.2](https://en.wikipedia.org/wiki/Logical_link_control)|
|layer| 1.Physical    |Ethernet Physical Layer, USB, [ISDN](https://en.wikipedia.org/wiki/Integrated_Services_Digital_Network)|
