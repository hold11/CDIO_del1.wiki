The dice cup class is dependent of the dice class (or a similar class).

When initialising the dice cup class, the `diceCount` variable has to be set, before instantiation:

```java
DiceCup.setDiceCount(2);
DiceCup diceCup = new DiceCup();
```

Upon instantiation of the dice cup, an array will be created with an array of Dice objects.

When correctly instantiated, the die can be rolled:

```java
int results[] = diceCup.rollDie();
```

If you need a single result instead of an array, just put them all together with a loop:

```java
int resultTotal = 0;
for (int result : results)
    resultTotal += result;
```

Both the `Dice` class and the `DiceCup` class can easily be used in other projects as well.