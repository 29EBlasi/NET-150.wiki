Deliverable 1:

Source IP: 192.168.1.113
Destination IP: 132.198.255.246
TTL: 1

Deliverable 2:

Source IP: 192.168.1.251
Destination IP: 192.168.1.113

Deliverable 3: Three TTL exceeded packets came from 192.168.1.251.

Deliverable 4: 

Source IPs/TTLs of Preceding Requests:
192.168.1.251 / 255
10.0.0.112 / 63
10.0.2.2 / 253

Deliverable 5: The successful ping requests were targeted towards 132.198.255.246

Deliverable 6: The TTL for the ping requests towards 132.198.255.246 is 128.

Deliverable 7: Traceroute finds the path of routers between a source and destination IP by utilizing the TTL (Time-To-Live) field present in each IP. Once the ping reaches its destination it (unsurprisingly) traces its route back towards its source.