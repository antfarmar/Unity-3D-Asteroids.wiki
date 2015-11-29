# Prefabs
An Asteroid is a fundamental game object, so it is clearly best implemented as a prefab.
  * It is instantiated/destroyed often.
  * Optimally, they should be pooled, but many instances will still exist.

## Prefabs for Everything?
* Should the only game objects in your scene be prefabs?
* Even unique/specialized objects that are used only once?

**YES**
* Makes it easier to quickly make changes in a scene.
* Quick drag-and-drop testing & prototyping of game objects.
* See more below.

**NO**
* Less manual prefab management (in code or the editor).
* Code-driven configurations/specializations are automated.

## Separate Prefabs for Specialization
* Do we specialize instances programatically in code or make separate prefabs?
  * e.g. If you have two asteroid types (e.g. big/small), and they only differ by their properties (e.g. mesh/scale/flags), should you make separate prefabs and configure them in the editor, or make separate prefabs for the properties only and link them in, or just do it in code?

**Specialize Instances**
* Less prefabs to fiddle with manually.
* Some things are easier done in the editor or in code.
* Smaller/quicker build sizes.

**Specialize Prefabs**
* This makes it possible to:
  * make changes easily to each type in one place
  * make changes easily without having to change the scene

Even if you have A LOT of entity types, perhaps specialization should still NOT be made in instances in the editor.
  * One alternative is to do it procedurally, or use a central file / prefab for all entities.
  * A single drop down could be used to differentiate entities, or an algorithm based on enemy position or player progress.

## These decisions are probably best made on a per-project basis, as it mostly hinges on project size and complexity.