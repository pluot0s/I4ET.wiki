### **Welcome to the I4ET wiki!**
***

Group members:
Adil Hassan
Safarli Mirhasan
Arnold Quispe
Gopikrishnan Sanal


## **Title of the project:**
Adaptive Ballast System for Roll and Trim Optimization for a Surface Vessel

## **Description of Project:**
This project focuses on the design and implementation of an adaptive ballast system for an existing surface vessel. The system aims to improve the ship's
stability and overall performance by actively optimizing its roll (side-to-side) and trim (fore-and-aft) angles. This intelligent system uses sensors and control algorithms to automatically adjust ballast distribution in response to changing sea conditions and vessel load conditions.

## **Required sensors:**
1 Gyroscope
4 Water Lvl
2 Flashing LED
1 Buzzer
1 Pump
2 Servomotor for the valves
4 ultrasonic sensor

## **Description of Operation:**
The process starts with determination of values of roll and pitch using the MPU sensor. After that the readings of ultrasonic sensors and waterlevel sensors will be taken and trim is calculated by subtracting the forward and aft draft as well as the starboard and port draft for list. We have set certain thresholds for trim and list. If the values goes above threshold, the LED sensor will indicate that shows presence of trim and list in ship. In order to remove that we have four option valve system. The options include port to starboard, starboard to port, bow to stern and stern to bow along with pump system which provide water movement between the tanks. A relay is used to control pump operation. We used a buzzer to indicate the operation of valve system. 
The flowchart used for performing our operation is attached below:

<img width="575" alt="Flowchart" src="https://github.com/pluot0s/I4ET/assets/162128584/d85db16a-e3b1-4583-aaf1-b347485ef318">

The operating dashboard of our system is attached below:

![dashboard2](https://github.com/pluot0s/I4ET/assets/162128584/a2f0321c-d04a-406d-b49a-649747f64c72)
![Dashboard](https://github.com/pluot0s/I4ET/assets/162128584/0ba94033-d623-4d9f-9fca-549b0a12975b)


## **Outcomes of this Project:**
With installation of this system onboard results in optimized safety, the operation of ship stability system is optimized. We can make use of this system to optimized the trim of the vessel, that also results in decreasing the fuel consumption, thereby the operational cost and lower emissions. 

## **About Us and Motivation**
We are a company called Nautical and we provide services including ship design and ship 
optimization along with ship stability solutions. At Nautical, we are a team of naval architects 
specialized in the field of vessel performance analysis, adaptive stability systems and seakeeping 
solutions. 
Ship stability is an integral part of vessel operation and loss of vessel stability results in capsizing. 
Ships operating at high sea states are subjected to large roll and pitch situations that render many 
operations impossible. So, the ships should be installed with systems that keep the ship under 
acceptable limits of roll and pitch. Due to severity of this problem and need of such products, we 
opted to provide a solution in form our indigenously develop system called “Adaptive ballast 
system for Roll and Trim optimization for a surface vessel”. 
Our company sells this product to clients all over the world and our agreements are carried out 
using blockchain technology by drafting smart contracts between client and our company because 
of several reasons which include automation and efficiency, trust and transparency, cost reduction, 
security, accuracy and precision, global accessibility, programmability, reliability, and backup. 

The product is designed with ship owners, ship operators and ship builders in mind. In order to perform an agreement between the client and our company we opted blockchain technology and developed a smart contract on solidity.\

## **Smart Contract**
 
The code of smart contract is attached as shown below:
![image](https://github.com/pluot0s/I4ET/assets/162128584/dbeb692d-11c7-447f-aaba-bed540359e30)
![image](https://github.com/pluot0s/I4ET/assets/162128584/8784f511-73a8-4a22-b0f7-53930933a642)
The deployed code and interaction variables:
![image](https://github.com/pluot0s/I4ET/assets/162128584/4c7a4ce9-7e9e-4796-8939-0ac348ed82e5)


