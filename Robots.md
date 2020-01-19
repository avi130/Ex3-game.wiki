**Robot attributes:**

- id

- value- represent the sum of collecting fruit values in the game by paticular robot.

- src- the source node that the robot is on it.

- dest- the destination node that the robot is moving to.

- pos- (=position) 3D point.

- speed- robot's speed, increases during the game when the robot collects fruits.

**Robot operations:**

- public robots(int id, int speed, int src, int dest, Point3D pos, double value) - copy constructor according to the given values for id, speed, src, dest, pos and value.

- public robots(String jsonSTR)-Constructor init robots attributes from a JSON string input.

- public LinkedList<Integer> robotsInfo(game_service game, graph p)- The function gets a game and a graph and returns a linked list containing all the information about the robots. The function converts the coordinates of the x and y values ​​of the robots from STDraw to jframe and adds to the list according to the values ​​in the following order: first x, then y, and id.

- public int getID(robots x)-Getter for the id attribute of the robot.

- public Point3D getPos(robots x) -Getter for the position attribute of the robot.

- public int getDest(robots x) -Getter for the destination node attribute of the robot.

- public int getSrc(robots x) -Getter for the source node attribute of the robot.

- public double getValue(robots x) -Getter for the value attribute of the robot.

- public double getSpeed(robots x) -Getter for the speed attribute of the robot.

- public int setID(robots x)-setter for the id attribute of the robot.

- public Point3D setPos(robots x) -setter for the position attribute of the robot.

- public int setDest(robots x) -setter for the destination node attribute of the robot.

- public int setSrc(robots x) -setter for the source node attribute of the robot.

- public double setValue(robots x) -setter for the value attribute of the robot.

- public double getSpeed(robots x) -setter for the speed attribute of the robot.

- public void setGui_location(double x, double y) - setter for the gui location.


