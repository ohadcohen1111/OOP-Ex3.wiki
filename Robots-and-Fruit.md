## ****Robots****

**Object variables:**  
* private int id - the number of the Robot.  
*private double value - the value of the Robot.    
* private int src- the vertex that the robot place.  
* private int dest - the vertex that the Robot move to.  
* private double speed - the speed of the Robot.  
* private Point3D location - the location of the Robot.  

**Constructor**
* public Robot(int id, double value, int src, int dest, double speed, Point3D location) - creat new Robot with id, value, src, dest, speed, location.  
* public Robot(Robot r) - copy constructor.  
* public Robot() - empty constructor.  
* public Robot(int id) -  creat new Robot with id.  
* public Robot(String s) - initiate new robot from JSon file. 

**Method** 
* public void getInfoFromJson(JSONObject r) - take the information from Json file help for update the Robot while the game is running.  

**Gat/Set**
* public int getId() - return the Robot id.  
* public double getValue() - return the Robot value.
* public int getSrc() - return the Robot src.
* public int getDest() - return the Robot dest.
* public double getSpeed() - return the Robot speed.
* public Point3D getLocation() - return the Robot location.  
  
* public void setLocation(String p) - set the Robot location with String point.  
* public void setLocation(Point3D p) - set the Robot location.
* public void setValue(double value) - set the Robot value.
* public void setSrc(int src) - set the Robot src.  
* public void setDest(int dest) - set the Robot dest.  
* public void setSpeed(double speed) - set the Robot speed.

## ****Fruit****

**Object variables:**  
* private int type - the type of the fruit.  
* private double value - the value of the fruit.
* private Point3D location - the location of the fruit.  

**Constructor**
* public Fruit(int type, double value, Point3D location) -  creat new Fruit with type, value and location.  
* public Fruit(String s) - creat new Fruit from Json file

**Method** 
* public void update(String Json ) - take the information from Json file help for update the Robot while the game is running.

**Gat/Set**
* public int getType() - return the type of the fruit.
* public double getvValue() - return the value of the fruit.  
* public Point3D getLocation() - return the location of the fruit.


