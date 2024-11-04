## Creating Enemies

### Creating the class
```
public class EnemyName extends Enemy {

   private final int WAVES_STARTING_ROUND = 0; // Wave in which enemy will start spawning
   private final int SPAWN_RATE = 3; // Rate in which enemy will spawn (higher the more frequent)

   public static void initializeClass() {
      registerEnemyType(this.class, new EnemyWavesData(WAVES_STARTING_ROUND, SPAWN_RATE);
   }

   @Override
   void setCashDrop() {
      this.cashDrop[0] = 25; // Minimum cash drop
      this.cashDrop[1] = 50; // Maximum cash drop
   }

}
```

### Initializing Enemies
`
game.referenceEnemy(EnemyName.class); // a public static void class named initializeClass is needed
`