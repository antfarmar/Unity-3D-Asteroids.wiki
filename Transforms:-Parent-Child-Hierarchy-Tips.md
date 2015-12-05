`Transform` parent-child component relationship hierarchies:

* provide for a convenient way to logically organize the Hierarchy view.
* allow you to create and access iterable lists of children via the parent.
* Example: Asteroids are parented to an empty GameObject Transform called Asteroids.
  * They appear all in one place (Asteroids) in the Hierarchy View.
  * They can all be accessed via its variable `Transform m_AsteroidParent` in code.
  * It is like maintaining a list without creating a `List`.
  * Sample code to check if there exists any active asteroids in the Scene:

```csharp
bool AnyActiveAsteroid()
    {
        int count = m_AsteroidParent.childCount;
        for(int i = 0; i < count; i++)
        {
            GameObject obj = m_AsteroidParent.GetChild(i).gameObject;
            if(obj.activeSelf)
            {
                return true;
            }
        }
        return false;
    }
```


***Note:***
Be mindful of Parent-Child Transform relationships when activating/deactivating/destroying game objects: What is done to the parent is done to the children!