Welcome to the ECE317---FANUC-LR-Mate-Robotic-Stacking-and-Sorting-Application wiki!

### **Operation Overview**
* Stacks and unstacks cups, shakes head if doesn’t recognize card
* Card number determines stack height using robot vision
* Image recognition for card value

### **Features Used**
* Use of WAIT Command
* Use of PR Offsets
* Use of PR Offsets in 2 dimensions (Y & Z Axis)
* Initialization of PR registers & Offsets
* Proper robotics programming such as use of Above Pick, Above Place positions and return to these positions after picking or placing parts
* Use of camera and image recognition
* Use of branching in the program
* Use of vacuum gripper

### **Props Used**
* Solo Cups
* Playing Cards 
* Ace, 2, 3, 4 are used for stacking.

### **IRVision Setup**
* Use images of four playing cards
* Train using an existing image model 
* Set the score threshold to 30%.
* Use different parts of playing cards to better distinguish the shapes

### **Suggestions for Future Work**
* Get Conveyor Belt working in program
* Trophies used with randomization
* Communicate with other robot to do same operation
* Audio Features








