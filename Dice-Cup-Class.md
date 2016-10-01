The dice cup class is dependent of the dice class (or a similar class).

When initialising the dice cup class, the `diceCount` variable has to be set, before instantiation:

```java
DiceCup.setDiceCount(2);
DiceCup diceCup = new DiceCup();
```

Upon instantiation of the dice cup, an array will be created with an array of die.