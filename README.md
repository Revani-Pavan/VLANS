# VLANS

What is a VLAN?

A Virtual Local Area Network (VLAN) is a logical segmentation of a physical network that divides devices into separate broadcast domains, regardless of their physical location. VLANs improve network security, performance, and manageability by isolating traffic between different groups such as departments or teams.

now we will configure this to get better understanding of VLANS
<img width="1341" height="1105" alt="image" src="https://github.com/user-attachments/assets/2d3459f1-7c2c-41fb-b8ab-a9de2cd252de" />

1) IP Addressing on PCs (all are /26 = 255.255.255.192)
VLAN 10 (Engineering) — 10.0.0.0/26

Network: 10.0.0.0

Usable: 10.0.0.1 – 10.0.0.62

Broadcast: 10.0.0.63

Gateway (last usable): 10.0.0.62

Set:

PC1: 10.0.0.1 /26, GW 10.0.0.62
<img width="1341" height="1328" alt="image" src="https://github.com/user-attachments/assets/5b464d87-eccb-4c59-b731-f43249774e47" />
<img width="1330" height="1344" alt="image" src="https://github.com/user-attachments/assets/298f923d-9310-4753-a645-ea5d9977b51a" />


PC2: 10.0.0.2 /26, GW 10.0.0.62
<img width="1252" height="1287" alt="image" src="https://github.com/user-attachments/assets/cb1f40a6-3c90-47ce-8340-096767f5eaf0" />

<img width="1221" height="1388" alt="image" src="https://github.com/user-attachments/assets/0b9a4b96-d4a7-42c9-bb6d-1e5fca824db1" />

**VLAN 20 (HR) — 10.0.0.64/26**

Network: 10.0.0.64

Usable: 10.0.0.65 – 10.0.0.126

Broadcast: 10.0.0.127

Gateway (last usable): 10.0.0.126

Set:

PC3: 10.0.0.65 /26, GW 10.0.0.126
<img width="1332" height="1398" alt="image" src="https://github.com/user-attachments/assets/50f91a2c-03d2-4232-ae70-968afdbbf85d" />
<img width="1328" height="1408" alt="image" src="https://github.com/user-attachments/assets/2cab3cbb-eddf-4640-ba74-9e43812d3385" />


PC4: 10.0.0.66 /26, GW 10.0.0.126
<img width="1358" height="1354" alt="image" src="https://github.com/user-attachments/assets/82debaf6-7cfc-45a5-826d-db6b4fe000e5" />
<img width="1340" height="1376" alt="image" src="https://github.com/user-attachments/assets/a2c14715-600a-4ad3-894e-84611d5d40c2" />


VLAN 30 (Sales) — 10.0.0.128/26

Network: 10.0.0.128

Usable: 10.0.0.129 – 10.0.0.190

Broadcast: 10.0.0.191

Gateway (last usable): 10.0.0.190

Set:

PC5: 10.0.0.129 /26, GW 10.0.0.190

<img width="1369" height="1341" alt="image" src="https://github.com/user-attachments/assets/f754e733-14f3-4c7a-a4eb-85bdbd640fb2" />

<img width="1336" height="1373" alt="image" src="https://github.com/user-attachments/assets/087ee465-1b71-43a8-a321-76705e8efbaa" />



PC6: 10.0.0.130 /26, GW 10.0.0.190
<img width="1356" height="1382" alt="image" src="https://github.com/user-attachments/assets/a0c67edb-44bb-4695-a1cc-1ba79c60cefc" />
<img width="1346" height="1358" alt="image" src="https://github.com/user-attachments/assets/08852d95-649b-4706-81a8-649098067651" />

In Packet Tracer: PC → Desktop → IP Configuration.

2) Cable Connections (as per the instruction in picture)

You need 3 separate links from R1 to SW1 (one per VLAN).
So connect:

R1 G0/0 → SW1 G0/1

R1 G0/1 → SW1  G1/1

R1 G0/2 → SW1 G2/1



3) Configure VLANs on the Switch (SW1)

<img width="1336" height="1315" alt="image" src="https://github.com/user-attachments/assets/c3b6158a-0729-449c-962a-a22206472343" />


4) Put PC Ports into Correct VLANs (Access Ports) & router interfaces to the vlans

From the picture (typical mapping shown):

VLAN10 PCs are on F3/1 and F4/1 and  interface g0/1

<img width="1452" height="330" alt="image" src="https://github.com/user-attachments/assets/d477d20a-433e-4c96-ab1f-2a1f7b74e680" />



VLAN20 PCs are on F5/1 and F6/1 and  interface g1/1

<img width="1640" height="353" alt="image" src="https://github.com/user-attachments/assets/98436849-5e51-441a-ab7a-190ac61f50c7" />


VLAN30 PCs are on F7/1 and F8/1 and  interface  g2/1

<img width="1763" height="299" alt="image" src="https://github.com/user-attachments/assets/506ba7f4-669c-4ffb-88f2-46bbd40133fc" />



6) Configure Router Interfaces (R1) — one per VLAN

Router gateways must match the PC gateway values:

<img width="1782" height="1206" alt="image" src="https://github.com/user-attachments/assets/d21a6fa5-3790-4ed8-9ee7-3d812d3788bd" />


7) Verify
On Switch:
show vlan brief
show interfaces status
<img width="2406" height="1043" alt="image" src="https://github.com/user-attachments/assets/24c386f1-2a45-42c7-bed8-ab9568f8866f" />
<img width="2661" height="958" alt="image" src="https://github.com/user-attachments/assets/9e678297-4674-41e1-8227-a218ac7dc403" />




On Router:
show ip interface brief
<img width="2291" height="920" alt="image" src="https://github.com/user-attachments/assets/c7ec1316-32ee-415e-85f2-5c134be7dc57" />


Ping Tests:

Within VLAN10: PC1 → ping PC2 
<img width="2155" height="911" alt="image" src="https://github.com/user-attachments/assets/7ffd9a68-33c1-402c-a50b-a2e49048bb09" />


Inter-VLAN: PC1 → ping PC3
<img width="1953" height="1329" alt="image" src="https://github.com/user-attachments/assets/72a21c42-6234-4308-a973-10fd36b9148f" />

Inter-VLAN: PC1 → ping PC5
<img width="1889" height="1336" alt="image" src="https://github.com/user-attachments/assets/1c734ff2-ec96-4626-a4cb-fc0af94fa172" />

Broadcast ping test (Simulation mode): when you ping the broadcast address you will get only ping from those network devices.

From VLAN10 PC: ping 10.0.0.63

Only VLAN10 PCs should receive it.
<img width="1917" height="649" alt="image" src="https://github.com/user-attachments/assets/ca59ead1-7982-4b0c-bed6-0b96eeadd7b0" />



From VLAN20 PC: ping 10.0.0.127
<img width="2042" height="1054" alt="image" src="https://github.com/user-attachments/assets/6eefc9e2-2dd4-4c97-a760-3755fe991e80" />


From VLAN30 PC: ping 10.0.0.191
<img width="1254" height="1204" alt="image" src="https://github.com/user-attachments/assets/6e8c4447-373f-4d35-8552-d6639058bacd" />

