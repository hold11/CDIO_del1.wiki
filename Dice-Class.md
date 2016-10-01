The dice class is the only class besides the GUI class, which is completely independant. 

To initialise the dice class, you firstly have to specify how many faces the dice shall have, and then make a new instance of it:

```java
Dice.setFaceCount(6);
Dice dice = new Dice();
```

The dice class mainly has one method, which is a method to _roll the dice_. This method returns an integer of the random value between `0` and `faceCount`:

```java
int value = dice.rollDice();
```