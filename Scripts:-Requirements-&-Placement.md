## How to determine which objects get their own behavioural scripts?

**Example Problem:**

Does a Bullet require it's own script, or should the ShipShooter script handle them?
* Bullets originate from the ship's firing method.
* Should the ship then be responsible for repooling them after collisions or their lifetime expiry?
  * Ususally done with a delayed `Invoke` or `Coroutine`.
* How are timed `Invoke/Repeating` & `Coroutines` handled when deactivating objects?
  * Invokes continue executing.
  * Coroutines are cancelled.
  * [Unity Answers thread](http://answers.unity3d.com/questions/458780/if-you-disable-a-gameobject-does-an-invokerepeatin.html)

**Solution:**

One way to determine this is that if the behaviour of an object, however simple, is _completely independent_ of another object (even those that are producing or require them), then write a separate Monobehavior script for them. This overcomes many problems that would occur if they were statically coupled in the same script.

For instance, if we deactivate the ship or disable its shooting script, then the bullets themselves will become deactivated. This may seem desirable, but if the ship is killed and deactivated, then bullets that have already been fired and are still active in mid-flight will become deactivated and not pooled. We could still pool them mid-flight, but that is not the desired behaviour for bullets. Bullets should have their own behavioural scripts.

***Note: Be mindful of Parent-Child Transform relationships when activating/deactivating gameobjects!***