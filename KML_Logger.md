**represent a KML_Logger object that creates a KML file for each game.**

**this class responsible to create 24 kml files. The file can be loaded to google earth and view the game course in a specific level. The kml relevant only for auto game.**

**KML attributes:**

- stage

- StringBuilder 

**KML operations:**

-  public kml(int level)- Constructor, initialize the object and concat the standard start of a KML file.

- public void kmlStartFile()- this method Concat the opening string for the KML file.
 Sets the elements of the game such as: node, fruit and robot that will be added as a placemark to the KML file.

-  public void addPlaceMark(String id, String location)- This function is used in "paint".it adds placemark to the KML file and each game element has a placemark id. . After painting each element the function enters the kml the location of each element.

- public void kmlEnd() - this method concat the closing string for the KML file and Creates a kml file name=stage.kml and save it to the data folder in this project.

-  public void kmlSave() - Save the kml string to a file.
