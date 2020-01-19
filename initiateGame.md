**Object variables:**  
* private DGraph g - the graph of the game.  

* private ArrayList<Fruit> Fruits = new ArrayList<Fruit>() - list of the fruits.  

* private ArrayList<Robot> Robots = new ArrayList<Robot>() - list of the robots.  

* final double EPSILON = 0.0001 - checks algebraic expressions within the epsilon range.  
  
**Constructor**  

* public InitiateGame(String graph) - initializes the graph from the json file.  
  
**Methods**  

* public void initGraphFromJSON(String s) - initializes the graph from the json file.  

* public void initFruitFromJSON(String s) - initializes the fruits from the json file.  

* public void initRobotFromJSON(String s) - initializes the robots from the json file.  

* public void placeRobot(ArrayList<Robot> robot, ArrayList<Fruit> fruit, game_service game) - position the robot in the optimal place.  

* public void initRobot(ArrayList<Robot> robot, int numOfRobots) - add robots to the list.  

* public String typeOfFruit(Fruit f) - returns the type of fruit - return the type of fruit.  

* public ArrayList<Fruit> Fruits() - return the fruits list.  

* public ArrayList<Robot> Robots() - return the robots list.  

* public DGraph graph() - return the graph.  

