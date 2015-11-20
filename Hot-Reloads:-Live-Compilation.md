## Problem:

When debugging and/or editing code while in playmode, if you save the changes and return to the Unity editor, Unity will hot-reload the code (also known as ‘live compilation’).

The process goes something like this:
* Unity notices that the code has changed and tries to recompile it.
  * It first calls `OnDisable`, recompiles, the calls `OnEnable` when finished.
* If the recompilation is successful, Unity does the hot-reload which:
  * Serializes everything it can.
  * Tears down the managed (Mono) runtime.
  * Starts a new managed (Mono) runtime with the new code.
  * De-serializes everything it can back into the new runtime.

There are tons of reasons why this might go wrong:
* Anything which can’t be serialized...won’t be. That data will be lost, leading to null-references.
* Static class members aren’t serialized, leading to null-references.
* Name changes to serialized fields won’t make it through to the new runtime either, leading to null-references.

##### Further Reading:
[Blog Post](http://blog.joolsadams.org/2012/11/23/unity3d-live-code-reloading/)

## Solution

* Limit your static types & singletons.
* Static types/singleton instances can be reassigned OnEnable.
  * It worked with my GameManager public instance.
* Be cognizant of what you place in OnDisable/OnEnable.
  * These Event Messages are called on recompilation start/end, respectively.
