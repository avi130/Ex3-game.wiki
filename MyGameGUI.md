**This class preform the Graph_Algo in picture**
**the MyGameGUI opens a window with a drawing of the game.**

**MyGameGUI operations:**

- public MyGameGUI()- Default constructor.
This method performs all the properties of the game. in this function selects the level in which the player wants to play, which game mode he wants to play (auto / manual), the robots selection and more.

- public void paint (Graphics g) - Draws the graph. Paint GUI, BufferedImage, Graphics2D- these variables are used for double buffering that disable frame flickering.

- public void paintComponents(Graphics g)- the method draws the whole game using the previous function and the fruits and robots using their coordinates.

- public void mousePressed(MouseEvent e) - this method is when the mode is manualed.The player clicks on a particular robot to move it in the game in manual mode and the function takes the id of this particular robot.

- public void mouseReleased(MouseEvent e) - this method is when the mode is manualed. When the player unleashes the mouse, it takes the x and y coordinates and moves the robot that we took its id in the previous function to his next node according to the coordinates.

- public void mouseClicked(MouseEvent e) - not used. 

- public void mouseEntered(MouseEvent arg0)- not used.
 
- public void mouseExited(MouseEvent arg0) - not used. 



## image examples from the game:


![](https://i.imgur.com/WcNIpgm.png)

![](https://i.imgur.com/8dsMn1o.png)

![](https://i.imgur.com/ksmT6I9.png)

![](https://i.imgur.com/6HJbxae.png)

![](https://i.imgur.com/6Ul5PNt.png)

![](https://i.imgur.com/ZJuNFky.png)

![](https://i.imgur.com/UMrWJT8.png)

![](https://i.imgur.com/fbKZVUE.png)





