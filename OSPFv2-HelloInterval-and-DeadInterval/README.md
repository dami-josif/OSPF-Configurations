Objectives


Part 1: Modify OSPF Default Settings


Part 2: Verify Connectivity


Scenario


In this activity, OSPF is already configured and all end devices currently have full connectivity. You will modify
the default OSPF routing configurations by changing the hello and dead timers and adjusting the bandwidth of
a link. Then you will verify that full connectivity is restored for all end devices.


Instructions


Part 1: Modify OSPF Default Settings


Step 1: Test connectivity between all end devices.


Before modifying the OSPF settings, verify that all PCs can ping the web server and each other.


Step 2: Adjust the hello and dead timers between R1 and R2.


a. Enter the following commands on R1.


Open configuration window


R1(config)# interface s0/0/0


R1(config-if)# ip ospf hello-interval 15


R1(config-if)# ip ospf dead-interval 60



<img width="1366" height="768" alt="Screenshot (95)" src="https://github.com/user-attachments/assets/b0ee109e-6f9f-4394-8ac1-6b169a113212" />


<img width="1366" height="768" alt="Screenshot (96)" src="https://github.com/user-attachments/assets/59412820-e850-4cf0-96bf-141bc4d44a59" />
