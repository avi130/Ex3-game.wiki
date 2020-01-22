**BD_Work operation:**

- **DB_Work()**- The function creates a linked list of the desired levels:0,1,3,5,9,11,13,16,19,20,23.

- **static String printLog(int id)** - The function prints to the screen the highest score the player can reach when the game is over.

-  **private static boolean underMaxMoves(int moves,int level)** - If a player chooses to play a game from the difficult stages.The function will print the score for it relative to the other players.

-  **static String ToughStages(int id)** - At each difficult level, the function checks if the resulting moves amount is less than the maximum moves amount for each stage.
level: At what level the player is currently playing
moves: The number of moves taken in the stage
The function returns true if the result is less than the maximum number of moves