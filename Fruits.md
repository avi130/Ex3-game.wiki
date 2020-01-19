
**Fruit attributes:**

- pos(=Position) 3D point.

- Value

- Type(Apple/Banana) - represent by 1/-1

**Fruit operations:**

- public fruits(int type, double value, Point3D p) - copy constructor according to the given values for type,value and pos.

- public void init(String jsonString) - Constructor init fruit attributes from a JSON string input. Separates the different values ​​from jsonString and sets them to their respective values. Pos The function separates the x and y values ​​and creates the 3D point for pos.

- public int getID(fruits x) - Getter for the id attribute of the fruit.

- public void setID(int id)-Setter for the id attribute of the fruit.

- public Point3D getPos(fruits x)-Getter for the position attribute of the fruit.

- public void setPos(Point3D pos) -Setter for the position attribute of the fruit.

- public int getType(fruits x)- Getter for type attribute:terminate for each fruit by the game server.
can be Apple or Banana.

   - Apple - indicates that the fruit edge is from a source lower-key node to a higher destination node key.
   - Banana- indicates that the fruit edge is from a source higher key node to a lower destination node key.

- public void setType(int type) -Setter for type attribute:Apple or Banana.

- public double getValue(fruits x) - Getter for the value attribute of the fruit.

- public void setValue(double value) -Setter for the value attribute of the fruit.

- public fruits(String jsonSTR)- Constructor init fruit attributes from a JSON string input.

- public static LinkedList<Integer> FruitInfo(game_service game, graph p)- The function gets a game and a graph and returns a linked list containing all the information about the fruits.The function converts the coordinates of the x and y values ​​of the fruits from STDraw to jframe and adds to the list according to the values ​​in the following order: first x, then y, type and value.
