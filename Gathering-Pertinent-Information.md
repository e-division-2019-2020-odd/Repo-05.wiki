# walking bot
## Need statement
 A school is interested to showcase in its biology lab about how the different animals and insect walk.They desire that they must be at least 6-8 walking bot so that the children can learn about the diversity in the way the bones are arranged for walking.due to the space constraints in the lab, the bot must be as small as possible.
## introduction
* a robot is a machine to execute one or more tasks automatically with the speed and precision.there are as many different types of robots as there are tasks for them to perform
* an autonomous robot acts as a stand-alone system, complete with its own computers
* the most advanced example is the smart robot, which has a built in artificial intelligence system that can learn from its environment and its experience and build on its capabilities based on that knowledge
* building a robot is different from any other project by using micro controllers.a robot can move respond to the environment and exhibit behaviors that mimic living creatures. it is the device that automatically performs complicated action when it is programmed.
## the actual problem
* robots work without breaks or the need to sleep or eat,allowing manufactures to streamline processes and improve output.
* the worlds needs robots for a countless number of reasons , including hazardous jobs and automated manufacturing.
* robot are employed in the roles ranging from cleaning up dangerous waste and chemical spills to disarming bombs and protecting soldiers in the field.
* new, humanoid robot and exo-suits ,originally designed for military use, are now being developed in the private sector for uses ranging from manual labor to helping those with handicaps and mobility issues.   
## source of information
the information regarding the source is collected by the following source:
* internet
* subject experts
* journals
## about the project
* this project design of the leg drive mechanism, hardware architecture and the leg control methods for walking machines. the body of knowledge that applies robots is quite well developed
* the difficulty factor in building a legged robot is also considerably higher than that for a wheeled robot.
* In designing a walking robot, a power supply issue must be considered, which is the required power to generate movement of the joint using a servomotor and the required of a suitable algorithm to enable the robot to move.    
* In addition, the use of suitable devices to allow users to move the robot also should be considered. The objective of this study is to develop the walking robot using minimum number of servomotor. 
*The minimum number of servomotor allows the walking robot to minimize the power consumption while construct a program that can produce coordination of multi-degree of freedom for the movement of the robot.
## Types of walking robot 
They can be categorized by the number of limbs they use

https://commons.wikimedia.org/wiki/Category:Animations_of_leg_mechanisms
* One legged robot
* Two legged robot
* Three legged robot
* Four legged robot
* Six legged robot
* Eight legged robot
## Importance of walking robot
* A good walking robot can traverse all kinds of terrains as human beings do, there is no point of a walking robot for a smooth surface wheels are better suited for such an application because walking robots consume significantly more energy.
* Walking robots have great application in the defense industry; the next war will be fought by machines not humans.
* Legged robots can navigate on any kind of surfaces
* Legged robots can avoid undesirable footholds
* Legged robot helps us in exploring human & animal locomotion.
* They can imitate legged animals, such as humans or insects, in an example of  bio mimicry.
* Robots are simpler than animals, with fewer degrees of freedom and more well-defined morphology and kinematics
* Robots are much more repeatable, while animals vary from one individual to another and from one trial to another and thus generate data with large variability.
* Robots can often be modified more easily and allow easier parameter variation, whereas animals can be hard to modify without affecting their behavior
## list of components and sub-components used for the project with the detailed information about the working principle,construction,interaction aspects.
|sl.no| components/part uses| mechanism and principle identified| links| pictures|
|---|---|---|---|----|
|1| ardunio mega|arduino is an open source micro controller which can be programmed Arduino Uno is an ATmega 328p Microcontroller based prototyping board.it processes the input data and give output commands.| www.forum.arduino.cc|![Aurdino mega 2560](http://www.alselectro.com/images/mega2.jpg) |
|2| dc motor| electrical machine which converts electrical energy in to mechanical chassis.For the Multidirectional Movement of the Petbot, So as to give the User a Pet pulls guiding experience.|www.electronic-tutorials.com|* ![DC Motor](https://www.electronicscomp.com/image/cache/catalog/dc-geared-motor-center-shaft-white-gearbox-228x228.jpg) |
|3| servo motor |a servo motor is a actuator that allow for precise control of angular or linear position, velocity and acceleration.Servo Motor can rotate the HCSR Module by 90 degrees in each direction| www.freetronics.com|![Servo Motor](https://hackster.imgix.net/uploads/attachments/543071/blob_sKvliM1hRk.blob?auto=compress%2Cformat&w=400&h=300&fit=min) |
|4| stepper motor| motors with the special arrangement of coils that allows you to turn a fraction of a degree by sending a pulses to the motor.Stepper motors are the class of widely used engines in many applications such as 3Dprinters. They are also widely used in robotics they convert an electric pulse in a defined angular movement called steps. The stepper motors do not require feedback loop to ensure precise movement|www.freetronic.com|![Stepper Motor](https://robokits.co.in/bmz_cache/7/76e331394a09d76ceb21bcde1e62a7fb.image.350x262.jpg)|
|5| IR sensors|In walking robots the infrared sensors are used to sense the obstacles coming in between the path of robot. They are used to control and enable the appropriate behavior and function effectively. An IR sensor is the device which emits in order to sense some aspects of surrounding which detects IR radiation falling on it.|https://binged.it/2Uy0pM7|![IR Sensor](https://5.imimg.com/data5/PH/XF/MY-45321773/ir-sensor-module-for-arduino-2f-rasberry-pi-500x500.jpg)  |
|6| Female Dc power adapter |If you need to connect a DC power wall wart to a board that doesn't have a DC jack - this adapter will come in very handy! There is a 2.1mm DC jack on one end, and a screw terminal block on the other. The terminals are labeled with positive/negative assuming a positive-tip configuration (which is the most common)| |![Female dc power adaptor](https://acura.creativepixel.agency/wp-content/uploads/2018/08/dc-female-2-1.jpg) |
## The mechanism behind the working of walking robot
* When the walking robot is powered on, both the motors of the robot will run normally and the robot moves forward. During this time, the IR sensors continuously calculate the number of footsteps and even which leg to put forward. This information is processed by the Arduino.
  http://www.instructables.com/id/Ardui...
* If the distance between the walking robot and the obstacle is less than 15cm, the Robot stops and scans in left and right directions for new distance using Servo Motor and IR Sensor.
* If the distance towards the left side is more than that of the right side, the robot will prepare for a left turn. But first, it backs up a little bit and then activates the Left leg Motor in reversed in direction. Similarly, if the right distance is more than that of the left distance, the Robot prepares right rotation. This process continues forever and the robot keeps on moving without hitting any obstacle.
 https://www.youtube.com/watch?v=1YT_NI-38Dk#action=share

  https://binged.it/2Uy0pM7

* We describe the design and control of a four legged walking robot, 500 g in weight and 15cm × 15 cm × 25 cm in size. Each leg consists of two actuators that are bonded at the free end by a flexure and end-effectors. The robot generates stick-slip locomotion when applying saw tooth shaped voltage signals. Friction between legs and a contact surface is analyzed by using the Coulomb friction model. Locomotion characteristics are measured in several experiments. The robot was driven with frequencies up to 75 Hz, and a maximum velocity of 65 mm/s was obtained at two frequencies: 45 Hz with 190 Vpp (peak to peak voltage) driving voltage and 60 Hz with 170 Vpp driving voltage, respectively.
* A leg mechanism (walking mechanism) is a mechanical system designed to provide a propulsive force by intermittent frictional contact with the ground Mechanical legs are linkages that can have one or more actuators, and can perform simple planar or complex motion.
* The trajectory for every joint can be calculated using the inverse kinematics theory, in such a way that the robots where able to walk and keep their balance simultaneously. During the walking process, robots walk depending on the pre-designed trajectories. The trajectories can be attained by experience or some offline optimization method. But the limitation is the pre-designed trajectories are unchangeable.
* Principle and method of speed control for dynamic walking
1. Speed control method with adaptive regulation of step length
1. Speed control principle by regulation of input energy, which is implemented by regulation of the force of ground push
1. Walking by kinematics extension from simplified model to complete mod

* Mechanical Hardware Structure:The mechanical design drawings have been created as in three dimension (3D) mode by using the AutoCAD software. The process of shaping the brackets basically involved cutting, bending, drilling, and filing in order to form the shape of each component. The completed bipedal robot design outlook and the complete physical assembled mechanical structure
## reference 
* https://doi.org/10.1016/j.robot.2014.11.017  
* https://www.quora.com/
* https://www.online-sciences.com/robotics/legged-robots-features-types-uses-advantages-and-disadvantages/
*https://www.google.com/searchq=nuts+and+bolts&rlz=1C1NHXL_enIN826IN826&oq=nuts+and+bo&aqs=chrome.0.0j69i57j0l4.5023j0j0&sourceid=chrome&ie=UTF-8
* https://www.electronicshub.org/obstacle-avoiding-robot-arduino/
* https://journals.sagepub.com/doi/10.1177/0278364906069150
* https://commons.wikimedia.org/wiki/Category:Leg_mechanism
* https://vlab.amrita.edu/?sub=3&brch=257&sim=1669&cnt=1
* https://doi.org/10.1016/j.robot.2014.11.017
* https://www.sciencedirect.com/science/article/abs/pii/S0921889014002917
* https://www.youtube.com/watch?v=1YT_NI-38Dk#action=share
* https://binged.it/2Uy0pM7
