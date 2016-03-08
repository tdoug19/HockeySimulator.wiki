
# Objective

The objective of this lab is to have the students test a hockey league simulator.  

## Hockey Simulator Details

The league will be composed of the original 6 NHL teams. The initial data for the rosters will come from text files. The roster for a team will be limited to:  
3 Centermen  
3 Right Wingers  
3 Left Wingers  
6 Defencemen  
1 Goaltender  
  
# Use Cases
  
The following use cases will be incorporated in the class HockeyLeague:
## HockeyLeague Contructor

The constructor will be responisble for creating the hockey teams and the rosters of each team. The rosters for the six teams will be read in from a text file. The rosters must adhere to the above rule after import.
playGame

To play a game, the teams must have their rosters set properly. This means the required positions and numbers are all set properly. If not, the game must not be executed and the user will be indicated with a message. The parameters are the visitingTeam and the homeTeam. The result will be a String of the winning team or error message.
addPlayer

The league must be able to add a new player to an existing team as long as there are no duplicates and the roster is not full.
deletePlayer

A player may be deleted from a roster as long as they are on that roster.
editPlayer

A player may have their position and rating edited.
getPlayer

The method shall return a reference to an existing player.
getTeam

The method shall return a reference to a team. I have created [JavaDocs](http://uregina.ca/~douglatr/ENSE%20475/Labs/HockeySimulation/doc/index.html)for the application. # Procedure

The application is already written, however the software engineer did not test much of their program. In fact, the rosters are not saved to disk at the moment (No Persistence). You will not be addressing this deficiency.
You, as the test engineer, are responsible for ensuring functionality of the application. If the program is incomplete, you are required to perform software fixes to ensure functionality. Track the bugs you find in a spreadsheet. Indicate the file you are changing, the line of code where the bug exists, and a description of its deficiency. Use JUnit and DJUnit as your testing tools.

 