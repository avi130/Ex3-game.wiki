
Fruit attributes:Location,Value,Type,Edge- which fruit is located on
Fruit operations:

public void init(String jsonString) - Constructor init fruit attributes from a JSON string input.

public Fruit() - Default constructor

public int getID(fruits x) - Getter for the id attribute of the fruit.

public Point3D getPos(fruits x)-Getter for the position attribute of the fruit.

public int getType(fruits x)- Getter for type attribute:terminate for each fruit by the game server.
can be Apple or Banana.

Apple - indicates that the fruit edge is from a source lower-key node to a higher destination node key.
Banana- indicates that the fruit edge is from a source higher key node to a lower destination node key.

public double getValue(fruits x) - Getter for the value attribute of the fruit.

public void setID(int id)-Setter for the id attribute of the fruit.

public void setPos(Point3D pos) -Setter for the position attribute of the fruit.

public void setType(int type) -Setter for type attribute:Apple or Banana.

public void setValue(double value) -Setter for the value attribute of the fruit.

public static LinkedList<Integer> FruitInfo(game_service game, graph p)- The function gets a game and a graph and returns a linked list containing all the information about the fruits.
