--------------------------------------------------------------------------------------------------------------------------
Introduction
As part of ECE 287 (Digital System Design) course, students must propose and develop a project using the VDHL programming language. To this end, our team proposed to create a variation of the snake game. Our game differs from the traditional snake game such that the snake grows continuously once a control button has been pressed. The aim is to fill in the board without crashing into the borders or the snake itself.
Design 
Explain your design - Include a top level block diagram
 
 
Separate hardware blocks into different sections (or pages)
 
 
Contributions
 
The group members who worked on this project were Zhiyun Deng and Takdanai Tantiyartyanontha.
Zhiyun Deng worked on implementing the vga_driver code found from a video he found on YouTube. Once that was done, he worked together with Takdanai to write the code for the controller and snake growth procedure. Two type of controllers were designed with the intention of having the initial controller for testing the code of various features of the game. The second was designed specifically for the game. The snake growth utilizes the draw process found in the vga_driver code to send desired RGB signal for each pixel. Due to this, Zhiyun had to make slight alterations to the vga_driver code so that the RGB signal can be deliberately altered.
Takdanai Tantiyartyanontha design the overall structure on the how the game operates. He worked with Zhiyun to turn the code for the procedures into packages that could be called on when needed. With this setup, Takdanai managed to construct a simple FSM for the game where the game can transit between two states. The packages allowed for easy redrawing of the screen via VGA such that when collision is detected the state changes from the actual game to a potential score keeping state. The collision is still a work in progress and is being prepared as a package for easy toggling between active and inactive from state to state.
Known Issues (if any)
 
Issues: 
The collision detection code still does not quite work as intended. It is detecting collision constantly. This led to the state switching back and forth from the game state to the potential scoring state. As of now, we are still revising so that collision of the snake on itself works properly. Besides this, there are no known issues or bugs we did not resolve.
Possible Solutions: 
We are currently working out the logic required for collision detection. We have a few           promising approach that we will be trying to implement to our game. I may be a good idea to slightly revise the clock used for the collision detection as the current clock may be too fast that the comparison loops around and detect the current position and triggering the collision.
 
Intellectual Property
IP: The majority of the code was self developed by the group members. The only code taken from a third party was the vga_driver code downloaded from the YouTube video.
Merits: Ross Cortino told us how the vga_drive code for the FPGA works by telling us about the video on YouTube. Also, he also helped us check the code, and corrected some mistakes to make the VGA port on the Altera DE2-115 board work.
 
Conclusion
For us, this was a very challenging project, but in the end, we learned a lot from it. At the very beginning, we learn  how to write on VHDL by watching the tutorial video on Youtube, trying to understand what happens with each step. After that, we begin coding our game. However, problems appeared periodically one after another. We were able to resolve these issues one by one and got the game functioning to a certain extent. We figure out the VGA drive, how to control the direction for the game,  how to construct a simple FSM for the game to transit between two states, what happened with the clocks and so on. The most challenging part in the project is the collision and we still figuring out how to correct it.
 
Overall, we spend about roughly 72 hours working on this project. Both of us is happy with how the project turned out and we both enjoyed learning how coding works in VHDL.
 
 
References:
Anton. [Toni T800]. (Aug 31, 2013). FPGA Tutorial 4. VGA in VHDL on Altera DE1 Board.
https://www.youtube.com/watch?v=WK5FT5RD1sU
 
 [daxerz].(Dec 28, 2016).VGA driver for FPGA in VHDL.
https://www.youtube.com/watch?v=eJMYVLPX0no&t=315s
 
 
 
 
 
 
--------------------------------------------------------------------------------------------------------------------------

