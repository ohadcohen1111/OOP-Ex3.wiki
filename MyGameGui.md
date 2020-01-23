**Object variables:**  

* private game_service game - the service of the game.  

* private InitiateGame gameGraph - object initgame.  

* private int numOfRobots = 0 - number of robots.  

* private int robotsOnGraph = 0 - number of robots on the graph.  

* final static int INFINITE = Integer.MAX_VALUE - a variable that is a substitute for infinity.  

* final static int MINUS_INFINITE = Integer.MIN_VALUE - a variable that is a substitute for minus infinity.  
  
* final static double EPSILON = 0.0001 - checks algebraic expressions within the epsilon range.   
   
**Constructor**  

* public MyGameGUI() - initiate the game.  
  
**Methods** 
* public void startGameAuto(int scenario_num) - starts auto game according to the chosen scenario.  

* public void startGameManual(int scenario_num) - starts auto game according to the chosen scenario.  

* public void initGraph() - set window size and set scales.  

* private void optionGame() - user Selection menu.  

* public void updateRobots(List<String> r) - update the robots while the game is running.  

* public void updateFruits() - update the fruits while the game is running.  

* private void moveRobot(game_service game, graph graph) - moving the robots in the auto game in the shortest way (use the functions shortestPath and shortestPathDist) 

* public void DrawGraph() - draw the graph.  

* private void DrawFruits() - draw the fruits.  

* private void DrawRobot() - draw the robots.  

* public void drawGradeTime() - displays game time , score, level and moves.  

* public ArrayList<Robot> robot() - return the list of the robots.  

* public ArrayList<Fruit> fruit() - return the list of the fruits.  

* public void runAuto() - run while auto game is running , uptade robots and fruit.  

* public void runManual() - run while manual game is running.  

* public int mouseClick() - returns the clicked vertex.  

* private void moveRobotsManual(game_service game, graph gg) - allows the user to move the robots by mouse click.  

* public void placeRobotManual(int node) - allows the user to place the robots by mouse click.  


