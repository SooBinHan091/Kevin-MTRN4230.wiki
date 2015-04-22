

MTRN 4230 Robotics
Ass 2: Robot System Integration
Group 10: The Power Rangers




Due Date: 21/04/2015
Tutor:  Sam Binns
Kevin Kadino z3397298
Ian Yonowiharjo z3402188
Minh Khoa Tran z3414279
Mohammad Iqbal Aziz z3317424
Soo Bin Han z3330656
Roni Permana Saputra z5005883
Introduction
Short report is about our group’s project management practices such as how we planned out to control the robot using ABB and Matlab. It is organised by tracking of task done each week and the difficulties we had. 

ABB control
In the beginning of planning the project , we determined the number of tasks required by the ABB control. Three tasks includes; 
•	Task1 is controlling of the movement of the robot. 
•	Task2 is the getting user command from the Matlab (GUI). 
•	Task 3 is sending back all the status of the system which includes the end-effector position, each joint position and the IOs system’s status. 
•	Task 4 is controlling the inputs , outputs and speed. This was responsible by Ian, Minh and Kevin to make codes to comunicate with GUI/matlab using Robot studio. 
•	The CAD image and Robot cell surrounding area was done first by Ian.
TCP Protocols
From Matlab --> Rapid
1. Send the mode of the movement 0 to 3 in strings ddata type.
2. Send the data corresponds to the mode:
•	 In linear mode
'[X,Y,Z]' in string format. 
X= x-coordinate, Y=y-coordinate, Z=z-coordinate
•	 In joint mode
'[J1,J2,J3,J4,J5,J6]' in strings datatype.
J1,J2,J3,J4,J5,J6 are the joint angles.
•	 In I/O mode and speed mode
'[DO1, DO2, DO3,DO4,DO5,DO6]' in strings datatype.
DO1= Vacuum (0/1)
DO2= Solenoid  (0/1)
 DO3=Conv Run (0/1)
DO4= Conv Direction (right/left)
DO5= speed in m/s
DO6= 0
From Rapid --> Matlab
1. Rapid sends all the current status in one line as a string, separated by square brackets.
'[X,Y,Z][J1,J2,J3,J4,J5,J6][DO1, DO2, DO3,DO4,DO5,DO6]'
2. Then Matlab process the data further to extract this string into three different variable; position, joints and I/O (double)
Specs 
The maximum size of the string is 80.

GUI design
For the GUI designing, we planned checklist for starting the robot for it to not fail.  This was responisible by Roni, Iqbal and Soo Bin. In the GUI figure, we designed the layout according to the marking critria. We made it do following tasks:  
•	Moving the end effector using linear mode or joints mode
•	Moving the robot's joints.
•	Sending the speed spects to change the speed of robot movement.
•	Jogging in linear and joints mode.
•	Textbox to display the simultaneous position of robot
•	Play video
•	Stop Video
•	ClicknGo for each of conveyor and table camaera, to select co-ordinates on the video to move the robot to that co-ordinates.
•	Capture, to take image and dectect chocolate from the image 
•	Table to display the status of the chocolate, pose, reachable, pickable, flavour and position.
•	Plot the position and orientations of any chocolate.
•	Stop/Restart button to stop and restart the robot movement
•	Button to move the robot to callibrates position.

We included timeout function to deal with sending errors signal.

Using Github

Github was used to share and store codes as a back up between group members. It enable members to edit codes, and know who added the code and fixed the code.
We used Github over gitbucket as it is free but the disadvantage is that it can be seen by other users on the web.


Difficulties
Members responsible for GUI had difficulties in displaying both video at once nd on GUI. Members responsible for ABB had difficulties in connecting tasks. Overall, the most difficult task was to connecting the ABB and GUI using TCP socket.


Methods to Improve in the Future Assignment.
We can improve our assignment for the next assignment by having previous research on Robot Studio, practicing more on GUI production and Robot Studio. We can be more effiective by better time management such as getting many tasks done pre-hand to due date. We can also do more research on TCP and test the codes before the demonstration date on the real robot.
Conclusion
Overall, we managed to control the virtual robot using GUI.  Including, different type of movement such as linear and joint movement. We sent the I/O signal from the GUI to Robot Studio. We designed the GUI in a way that every task required to be done are clicked by buttons.


