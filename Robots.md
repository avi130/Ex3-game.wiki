Robot attributes:
id

value- represent the sum of collecting fruit values in the game.

src- the source node that the robot is on it.

dest- the destination node that the robot is moving to.

pos- position.

speed- robot's speed, increases during the game when the robot collects fruits.

Robot operations:

public robots(int id, int speed, int src, int dest, Point3D pos, double value) - Constructor.

public LinkedList<Integer> robotsInfo(game_service game, graph p)- The function gets a game and a graph and returns a linked list containing all the information about the fruits.

public void locate(double xmin, double ymin, double ymax, double xmax, LinkedList<Integer> a, game_service game) -

public int getID(robots x)-Getter for the id attribute of the robot.

public Point3D getPos(robots x) -Getter for the position attribute of the robot.

public int getDest(robots x) -Getter for the destination node attribute of the robot.

public int getSrc(robots x) -Getter for the source node attribute of the robot.

public double getValue(robots x) -Getter for the value attribute of the robot.

public double getSpeed(robots x) -Getter for the speed attribute of the robot.

public int setID(robots x)-setter for the id attribute of the robot.

public Point3D setPos(robots x) -setter for the position attribute of the robot.

public int setDest(robots x) -setter for the destination node attribute of the robot.

public int setSrc(robots x) -setter for the source node attribute of the robot.

public double setValue(robots x) -setter for the value attribute of the robot.

public double getSpeed(robots x) -setter for the speed attribute of the robot.


