# Event Creation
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


# Existing Events
## Entity
* EntityAggroEvent
> Called whenever an enemy becomes aggravated onto a player
* EntityCollisionEvent
> Called whenever an entity collides with another entity (Only called to the 2 entities)
* EntityDamagedEvent
> Called whenever an entity is damaged
* EntityDeathEvent
> Called whenever an entity dies

## Collectibles
* CoinCollectedEvent
> Called whenever a coin is picked up

## Player
* PlayerAttackEvent
> Called whenever a player starts an attack
* PlayerDamageEvent
> Called whenever a player deals damage to an entity
* PlayerMoveEvent
> Called whenever a player moves
* PlayerStaminaUseEvent
> Called whenever a players' stamina is used

## Waves
* WaveEndEvent
> Called whenever a wave ends