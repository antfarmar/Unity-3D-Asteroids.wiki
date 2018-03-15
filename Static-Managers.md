# Managers
#### Game/Sound/Level/Object/etc.
* usually singletons
* statically referenced
* persistent
* consistent

#### Managers are extremely helpful for:
* easy accessibility
* clean code management
* centralizing data/behaviour
* preventing component/referencing juggling
* being persistent in/across scenes (never disabled/destroyed)
* having consistent behaviour

#### Useful Manager Types
* **Game:** Centralized game management.

* **Sound:** Centralized audio handling.
  * Contains `AudioSource`s for sfx, music, etc.
  * Methods for playing, adjusting volume, pitch, etc.
  * Usage: other prefabs hold their own `AudioClip` references, then play through the Manager.
    * Set clip & play via static method calls to the Sound Manager.

* **Level:** Level building

* **Objects:** Pooling, De/Activating, Registering