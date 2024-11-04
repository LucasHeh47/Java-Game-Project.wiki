## Creating Event class and EventListener interface
_Example will be a entity death event_

### Event Class
```
public class EntityDeathEvent implements GameEvent {

   private Entity killer;
   private Entity entity;
	
   public EntityDeathEvent(Entity entity, Entity killer) {
      this.setEntity(entity);
      this.setKiller(killer);
   }

   // Getters & Setters

}
```
### EventListener Interface
```
public interface EntityDeathEventListener {
   void onEntityDeath(EntityDeathEvent e);
}
```

## Creating and dispatching an event
```
EntityDeathEvent e = new EntityDeathEvent(entity, killer);
game.getEventManager().dispatchEvent(e);
```

## Creating a Listener Class
```
public class Listener implements EntityDeathEventListener {

   private Game game;

   public Listener(Game game) {
      this.game = game;
      game.getEventManager.addListener(this, EntityDeathEvent.class());
   }

   @Override
   public void onEntityDeath(EntityDeathEvent e) {
      // Called whenever an entity dies
   }

}
```