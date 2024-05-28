1.1 About project in brief
Underground cables are preferred in many areas especially in urban places. When it is easy to detect and correct the faults in overhead line by mere observation, it is not possible to do so in an underground cable. As they are buried deep in the soil it is not easy to detect the abnormalities in them. Even when a fault is found to be present it is very difficult to detect fault. This leads to debugging of the entire area to detect fault between two sub section unit, which in turn causes wastage of money and manpower. The objective is to determine the cable fault and its location using IOT and microcontroller board. In the present scenario when a fault occurs, detecting fault source is difficult and entire line has to be dug in order to check entire line and fix faults. The main objective is to detect the fault nearby location to reduce the time. So, it avoids the difficulty in digging the entire line. The basic idea is to read the voltage using sub unit from different place. Hence it will detect the fault with help of sub uni65t. In this implementation we are using 3 sub units in transmission line and with help of switch we are creating transmission line. Once any fault occurs, from that point the next sub unit will not able to update status. So, fault will be from that point to next sub unit. We will able to see the status of all unit in a common IOT app from anywhere around the world.
Literature survey
 Abhishek Pandey, Presented underground cable fault detection and identification via Fourier analysis. The methods of impedance calculation via sending end voltage and differential voltage can be used for differentiating between the different types of cable defects from phase information. It needs study to be conducted to find the best way of visualizing the results, especially the magnitude response. Behavior of simultaneous fault signals in distribution underground cable using DWT. The simulations were performed using ATP/EMTP, and the analysis behavior of characteristics signals was Performed using DWT [1]. Various case studies have been carried out including the single fault and simultaneous fault. 
Yuan Liao has presented fault location algorithms without utilizing line parameters. By utilizing unsynchronized voltage and current measurements from both ends of line without requiring line parameters based on the distributed parameter line model. The fault location estimate is not sensitive to measurement errors while line parameter estimates are sensitive to measurement errors. Thus, relatively precise measurements are required to obtain accurate line parameter estimates [9]. 
McPherson, presented an automatic fault location method using TDR. This method uses acquired data from an existing TDR instrument. It enables user of TDR equipment to locate ULVDN cable faults without user interpretation [5]. 
H. Shateri, Proposed An impedance-based fault location method for phase to phase and three phase faults. This method utilized the measured impedance by distance relay and the super imposed current factor to discriminate the fault location. This method is sensitive to the measured impedance accuracy and super imposed current factor [4].
 Pooja and Lekshmi developed a resilient incipient fault location algorithm in the time-domain, which utilizes data collected by PQ monitors to estimate the fault location in terms of the line impedance by taking into account the arc voltage associated with the incipient cable faults. So, the algorithm predicts cable fault location between two adjacent manholes. The ANNs are a family of statistical learning algorithm inspired by biological neural networks and are used to appropriate functions that depend on the large number of inputs. The proposed algorithm exactly pin-points the exact fault in the underground cable [6].
Types of faults
There are 2 types of faults namely
Open circuit faults
Short circuit faults
Open circuit faults
These faults occur due to the failure of one or more conductors. The most common causes of these faults include joint failures of cables and overhead lines, and failure of one or more phase of circuit breaker and also due to melting of a fuse or conductor in one or more phases. Open circuit faults are also called as series faults. These are unsymmetrical or unbalanced type of faults except three phase open fault.
Short circuit faults
A short circuit can be defined as an abnormal connection of very low impedance between two points of different potential, whether made intentionally or accidentally. These are the most common and severe kind of faults, resulting in the flow of abnormal high currents through the equipment or transmission lines. If these faults are allowed to persist even for a short period, it leads to the extensive damage to the equipment. 
Short circuit faults are also called as shunt faults. These faults are caused due to the insulation failure between phase conductors or between earth and phase conductors or both. The various possible short circuit fault conditions include three phases to earth, phase to phase, single phase to earth, two phases to earth and phase to phase. In single line to ground fault, fault occurs between any one of the three lines and the ground. In double line to ground fault, fault occurs between any two of the three lines and the ground. In line-to-line fault, fault occurs between any two lines. When fault occurs, there is an abrupt change in voltage. This change in voltage may cause serious damages to the system if not corrected in time. So immediate step of fault correction is isolation of the faulty part from the rest of the system.

Fault detection methods
Mainly, there are two type of methods to detect faults which are discussed below.
Online method
This method utilizes and processes the sampled voltages and current to determine the fault points. Online method for underground cables is less common than overhead lines.
 Offline method
In this method special instrument is used to test out service of cable in the field. This offline method can be divided into two methods. They are tracer method and terminal method.
Tracer method: In this method fault point is detected by walking on the cable lines. Fault point is indicated from audible signal or electromagnetic signal. It is used to pinpoint fault location very accurately.
Terminal method: It is a technique used to detect fault location of cable from one or both ends without tracing. This method used to locate general area of fault, to expedite tracing on buried cable.
Methodology
Power Supply Section
A power supply circuit is a very basic circuit in learning electronics. The power supply which we will design here is very basic and it is a linear technology-based design which will go through each design step. The design of any circuit begins with a well-made general block diagram. It helps to design the sections of the circuit individually and then at the end put them together to have a complete circuit which is ready for use. The four main sub blocks are: Transformer, Rectifier Circuit, Filter and Regulator


Fig 1.5.1.1 Block Diagram of Power Supply Section
Input Transformer
A transformer is a device that is used to step up or step down the AC voltages level, keeping the input and out power the same. AC coming to your home has the voltage level of 220/120 V. We need the input transformer to step down the incoming AC to our required lower-level which is close to 5V (AC). This lower level is further used by other blocks to get the required 5V DC. Since we are using the main supply voltage which is too dangerous. We must never touch any of the terminals with bare hands or with bad instruments and must have a good and decent non-contact voltage tester and use it to always be sure of which line is the live wire coming to the transformer.
Rectifier Circuit
A rectifier circuit is the combination of diodes arranged in such a manner that converts AC into DC voltage. The transformer still didn’t step down the voltage to 5V DC. The stepped-down voltage is still AC and need to convert it into DC for a good rectifier circuit. Without the rectifier circuit, it is not possible to have the required output 5V DC voltage.
Filter
A capacitor filter is used when we need to convert a pulsating DC into pure or to remove distortion from signal. Nothing is ideal in practical electronics. The rectifier circuit converts the incoming AC to DC but it does not make it a pure DC. The output of the rectifier is pulsating and is called pulsating DC. This pulsating DC is not considered good to power up sensitive devices. The rectified DC is not very clean and has ripples and the job of the filter is to filter out these ripples and to make the voltage compatible for regulation. A rule of thumb is DC voltage must have less than 10 percent ripples to be regulated perfectly. The best filter in our case is the capacitor and the capacitor is used to charge the storing device. Actually, it can be best used as a filter. It is the most inexpensive filter for our basic 5V power supply design.
Regulator
A regulator is the integrated circuit used to give a constant output voltage regardless of input voltage changes. Voltage regulation is very important because we do not need a change in output voltage when the load changes. An output voltage independent of the load is always required. The regulator IC not just makes the output voltage independent of varying loads, but also from line voltage changes.
Objectives
	There are mainly two objectives for the proposed system which are given below
To display the distance at which the fault is occurred on LCD.
And also, to display the fault distance on Thing Speaks page using IoT.

1.7 Hardware and software used
The hardware components used in the circuit are
Arduino UNO
Power supply
Transformer
Bridge rectifier
Voltage Regulator
LCD display
Resistors
Capacitors
Transistor
Diodes
Relay driver IC
Relay
LEDs
Switches
Software required: The software used to program Arduino is Arduino IDE.
