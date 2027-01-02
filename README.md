# edge-hill-unitree-r1-humanoid-robot-documentation
Overview on the Unitree R1 Humanoid Robo. Exploring Saftey, Operation, Handling, Onboard Computers, Sensors and the Development Environenment Setup in ROS 2 Foxy for the Edge Hill University Unitree R1 EDA Humanoid Robot.

# Contents
- 1. Basic Health and Saftey
- 2. Robot Overview 
- 3. Robot Power on and Startup
- 4. Robot Status
- 5. The Remote Controller
- 6. Robot Shutdown
- 7. Sensors
- 8. Onboard Computer
- 9. Network Setup
- 10. ROS2 Foxy Overview
- 11. Setting up a Development Environment
- 12. Unitree SDK Overview 

# Contacts

|   Name                |    Role    |        Email            | 
|-----------------------|------------|-------------------------|
| Michael Clayton-Brown | Technician | Brownmic@edgehill.ac.uk |
| Swagat Kumar          | Lecturer   | Kumars@edgehill.ac.uk   |
| Jack Carr             | Student    | 26211050@edgehill.ac.uk |

# 1. Basic Health and Saftey

# 2. Robot Overview

# 3. Robot Power on and Startup
## 3.1 Startup from Lying Down

### 1. Lie the R1 Flat on the Ground
   Place the R1 lying flat on its back facing the Upwards in an open space with no obstacles around. Have it placed in a natural position legs out straight and arms by its side as shown in the figure below.
   <img width="4591" height="1839" alt="image" src="https://github.com/user-attachments/assets/0c0dbf98-2858-43a7-a4a4-a90c661a1e55" />

### 2. Powering On the R1
a) Lift the left arm of the R1 and inserth the battery until a click sound is heard. Ensure that the Latches are correctly seated and securley locked in place.

b) Press the Power Button for approximatley 1 second then press and hold down the power button for more than 2 seconds to power on the R1. 

c) after holding and releasing the power button the chest light will illuminate purple and the voice prompt will say "Startup Complete" indicating that the startup process is c omplete and the R1 has sucessfully powered on.
   

| Step 1: Insert the Battery | Step 2: Power on and Start |
|----------------------------|----------------------------|
|<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/2ca02b77-a159-4b03-8307-bcfa683a403a" />|<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/9200d658-318c-41fd-9c3d-6bb4d68bd208" />|

### 3. Powering on and connecting the Controller
a) Press the Power Button for approximatley 1 second then press and hold down the power button for more than 2 seconds to power on the R1 Remote Controller. 

b) When the DL indicator on the remote is steadily lit the connection to the R1 is Successful. 

### 4. Standing the Robot up
a) First press [L2 + UP] to engague standing lock mode (Note: only dissenguage standing lock mode when the robot is lying down or on its stand otherwise it will be unable to balance and fall over)

b) Long press [L2 + X] and the robot will automatically go from lying down to standing up entering the R1 into standing mode (Note: Again make sure there is nothing around the R1 and you are stood back before transitioning from lying down to standing)

## 3.2 Startup from Bracket 
Note: Only proceed with this method if there are 2 people persent to set the R1 up, if you are alone proceed wit hthe startup from a lying down position

### 1. Hang the R1 on the Bracket
Hang the Unitree R1 onto the bracket (as shown in the bracket setup section), ensuring that the R1 is facing forward with no obstacles around, keeping the limbs in a natural position. Legs hanging straight down and Arms by its side.

### 2. Powering on the R1 
a) Lift the left arm of the R1 and inserth the battery until a click sound is heard. Ensure that the Latches are correctly seated and securley locked in place.

b) Press the Power Button for approximatley 1 second then press and hold down the power button for more than 2 seconds to power on the R1. 

c) after holding and releasing the power button the chest light will illuminate purple and the voice prompt will say "Startup Complete" indicating that the startup process is c omplete and the R1 has sucessfully powered on.

| Step 1: Insert the Battery | Step 2: Power on and Start |
|----------------------------|----------------------------|
|<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/880660ff-096b-4261-942a-ee20b0d24679" />|<img width="850" height="500" alt="image" src="https://github.com/user-attachments/assets/3ee1286f-0474-4227-9b86-88e9b9c56f59" />

### 3. Powering on and connecting the Controller
a) Press the Power Button for approximatley 1 second then press and hold down the power button for more than 2 seconds to power on the R1 Remote Controller. 

b) When the DL indicator on the remote is steadily lit the connection to the R1 is Successful. 

### 4. Standing the Robot up
a) First press [L2 + UP] to engague standing lock mode (Note: only dissenguage standing lock mode when the robot is lying down or on its stand otherwise it will be unable to balance and fall over).

b) With both hands support the robot by its waist from the front as shown in the figure below and lift the R1 off of its bracket placing both feet on the floor in a clear area (Note: DO NOT let go of the R1 at this point otherwise it will fall over.

c) with both feet on the ground Long press [L2 + A] and the robot will aenter walking / running mode. You can now let go of the R1 and it will stand by itself.

|How to pick up the R1 from its stand for Standing Startup|
|---------------------------------------------------------|
|<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/c3d868a9-b65f-4b1b-bffd-ebfc2c59929d" />|


# 4. Robot Status

|      Chest LED Colour     |            Meaning            | Notes |
|---------------------------|-------------------------------|-------|
| White Light Steady on     | Normal Opperation and Control |       |
| Orangle Light Steady on   | Damping Mode                  |       |
| Yellow Light Steady on    | Debug Mode                    |       |
| Purple Light Steady on    | Zero Torque Mode              |       |
| Dark Blue Light Steady on | Prep Mode                     |       |
| Red Breathing Light       | Abnormal Status               |       |
| Yellow Breathing Light    | Low Battery                   |       |


# 5. The Remote Controller


## 5.1. Mode Control

|    Mode      |   Button Combination   | Length of Press | Description |
|--------------|------------------------|-----------------|-------------|
|Zero Moment   | L2 + Y                 |   Short Press   | All motors of the robot stop active movement, and there is no damping feeling when swinging.|
|Damping       | L2 + B                 |   Short Press   | All motors of the robot stop active movement, and there is obvious damping feeling when swinging, so they can enter the preparation mode |
|Standing Lock | L2 + Up D Pad          |   Short Press   |   |
|Lie <-> Stand | L2 + X                 |   Long Press    |   |
|Seated Mode   | L2 + Left D pad        |   Long Press    |   |
|Debug Mode    |                        |                 |  	for underlying development. When you need to use the SDK for development debugging, make sure that R1 has entered debug mode (in damping or zero torque mode, the remote control presses L2+ R2 to enter debug mode) to stop the motion control program from sending instructions, so as to avoid potential instruction collisions. You can press L2+ A to confirm that you have entered debug mode. During commissioning, if there is an emergency, press L2+ B through the remote control to put the equipment into the damping state. |
|Prepare Mode  |                        |                 | The robot will slowly take the preparation pose before the motion mode within 5 seconds (no balance control) |

## 5.2. Motion Control

| Motion Control | Button Combination | Length of Press | Description |
|----------------|--------------------|-----------------|-------------|
|  Running Mode  | R2 + A             | Short Press |The mode of robot movement can be controlled by the remote control|
|   Low Speed    | R2 + Down D Pad    | Short Press |  |
|  High Speed    | R2 + Up D Pad      | Short Press |  |
| Dance Mode     |Enter Running Mode For Dance mode Features     |  | In Dance Mode Double Click Start For EMERGENCY STOP |
|Kung Fu         | R1 + Select        | Short Press |
|Dance 1         | R1 + Up D Pad      | Short Press |
|Dance 2         | R1 + Left D Pad    | Short Press |
|Dance 3         | R1 + Right D Pad   | Short Press |
|Jeet Kune Do    | R1 + Down D Pad    | Short Press |
|Twist           | R2 + Right D Pad   | Short Press |


## 5.3. Interaction Control 

| Interactions |    Button Combination    | Length of Press |   Description   |
|--------------|--------------------------|-----------------|-----------------|
|Handshake     | Select + A               |   Short Press   |                 |
|Wave Hand     | Select + Y               |   Short Press   | |
|Reject        | Select + X               |   Short Press   | |
|Face Wave     | Double Press Y           |   Short Press   | |
|Right Kiss    | Double Press X           |   Short Press   | |
|Clap          | Double Press A           |   Short Press   | |
|Right Raise   | Double Presss B          |   Short Press   | |
|Flex Left     | Double Press Left D Pad  |   Short Press   | |
|Flex Right    | Double Press Right D Pad |   Short Press   | |
|Flex Both Arms| Double Press Up D Pad    |   Short Press   | |



# 6. Robot Shutdown
Before Shutting down the R1 ensure it is in an open space with no obstacles around. 

a) Long Press [L2 + X] on the remote control, the R1 will lie down in the inverse to the startup (Note: DO NOT turn off the standing lock otherwise the R1 Will Fall over).

b) Briefly press, then press and hold the battery power switch for more than 2 seconds to turn the power off. 

c) Lift the Left arm of the R1 and themove the battery in the inverse to the setup by pulling the clips together and pulling the battery out.

d) Finally place the R1 back in its storage space or back onto its stand 

| Step 1: Pinch the clips together | Step 2: Pull out the battery |
|----------------------------------|------------------------------|
|<img width="500" height="800" alt="image" src="https://github.com/user-attachments/assets/163df847-5798-4976-8aaa-c41f2d9ce3f9" /> |<img width="500" height="800" alt="image" src="https://github.com/user-attachments/assets/6f22860c-2aeb-4242-a98f-1cf8b2736532" />|



# 7. Sensors

# 8. Onboard Computer

# 9. Network Setup

# 10. ROS2 Foxy Overview

# 11. Setting up a Development Environment

# 12. Unitree SDK Overview
