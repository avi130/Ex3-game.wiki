**algoGame operations:**

- public  List<node_data> fruitLocation(game_service game, graph gg,int src) - this method goes over all the fruits one by one and by the distance knows which edge the fruit is located and the function will return the fruit that is on the closest edge.

- public void insertRobots(game_service game, graph gg, int NumOfRobots)- this method is when the mode is automated and this function responsible to make the insert of the robots. The function puts the robots close to the fruits, goes over all the fruits and checks what is the fruit with the highest value and next to it puts in a robot.Need to be protected from Exception.

- public int nextNode(game_service game,graph g, int src)- This method gets a game,graph and a starting point and helps direct a robot to his next destination with the use of fruitLocation method . 

- public void moveRobotsManual(game_service game, graph gg,Point3D location,int currentRobot)- this method is when the mode is manualed. In manual mode, the player enters which robot he wants to move with and presses the fruit he wants the robot to collect.

- public void moveRobots(game_service game, graph gg) - this method is when the mode is automated . The function relies on the nextNode function in order to move the robot to its next destination. Need to be protected from Exception. The function implements algorithm to direct the robot to his next destination. Analyze the jason given by the game_service, then extract the information of the robots:id, src, dest. For a specific robot if his dest=-1, calls privet function which return what will be the next node the robot will move to. The function named "nextNode". Need to be protected from Exception.

