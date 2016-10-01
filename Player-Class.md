The player class is not dependent on any other class.

When instantiating a new Player object, a player name has to be specified:

```java
Player player = new Player("Player 1");
```

or for multiple players:

```java
int playerCount = 2;
Player players[] = new Player[playerCount];
for (int i = 0; i < playerCount; i++) 
    player = new Player("Player " + i);
```

Each player has their own score variable with the getters and setters:

```java
int playerScores[] = {10, 20};
for (int i = 0; i < players.length; i++) 
    players[i].setPlayerScore(playerScores[i]);

int totalScore = 0;
for (Player player : players)
    totalScore += player.getPlayerScore();
```

Additionally, there are getters for the player name and the player ID:

```java
String p1Name = players[0].getPlayerName();
int    p1ID   = players[0].getPlayerID();
```

Last method is the `findPlayer` method, which returns a Player by ID:

```java
int wantedPlayerID = 1;
Player wantedPlayer = Player.findPlayer(wantedPlayerID);
```