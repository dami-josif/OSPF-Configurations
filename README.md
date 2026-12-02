Objectives


Part 1: Configure Router IDs.


Part 2: Configure Networks for OSPF Routing.


Part 3: Configure Passive Interfaces.


Part 4: Verify OSPF configuration.


Background


In this activity, you will activate OSPF routing using network statements and wildcard masks, configuring
OSPF routing on interfaces, and by using network statements quad-zero masks. In addition, you will configure
explicit router IDs and passive interfaces.

Configuration command used:

Start the OSPF routing process on all three routers. Use process ID 10.


Open configuration window
Router(config)# router ospf process-id

Router(config-router)# router-id rid

Router(config-router)# network network-address wildcard-mask area area-id

Configure each interface using the command syntax shown below:


Router(config-if)# ip ospf process-id area area-id


Configure the OSPF process on each of the three routers with the passive-interface command.


Open configuration window


Router(config-router)# passive-interface interface

Router# show ip protocols

Router# show ip ospf interface g0/0/0

<img width="1366" height="768" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/ab908181-069c-4c95-968c-64329ae468a0" />
<img width="1366" height="768" alt="Screenshot (93)" src="https://github.com/user-attachments/assets/068fc371-a478-4ab8-b602-8c61b77b23d2" />
<img width="1366" height="768" alt="Screenshot (92)" src="https://github.com/user-attachments/assets/d247d9bb-0631-472e-a634-957990a2f102" />
