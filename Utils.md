**Methods:**
	
* public static int getNumOfRobots(JSONObject json) - return the number of the robots in the game.  

* public static boolean existsRobot(ArrayList<Robot> robots, int src) - return if there is a robot on the vertex.  

* public static Range rangeX(Collection<node_data> V) - return the range of X scale.  
	
* public static Range rangeY(Collection<node_data> V) - return the range of Y scale.  

* public static double twoDigitsAfterPoint(double e) - display the number 2 digits after the decimal point.  

* public static void sortFruits(ArrayList<Fruit> fruit) - sorting the fruits from high value to low value.  

* public static int getNodeId(Collection<node_data> V, Point3D pressed) - checks whether there is a vertex in the clicked position.  

* public static edge_data matchFruitToEdge(graph g, Fruit fruit) - return the edge on which the fruit is.  

* public static edge_data closestFruit(ArrayList<Fruit> fruit, graph g, Graph_Algo ga, int robotSrc) - finding the fruit with the shortest way to the robot .  

* public static edge_data maxFruitValue(ArrayList<Robot> robot, ArrayList<Fruit> fruit, graph g) - find the fruit with the greatest value and return the edge of this fruit.  

* public static int getRobotId(graph g, ArrayList<Robot> robot, Point3D pressed) - return the id of the robot adjacent to the clicked vertex.  

* public static int getRobotIdHelp(ArrayList<Robot> robot, node_data n) - help getRobotId Function.  

* public static Robot getRobot(ArrayList<Robot> robot, int id) - return the robot according to the id.  

