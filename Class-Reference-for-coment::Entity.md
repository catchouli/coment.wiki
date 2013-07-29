<h2>Header</h2>
```c++
#include <coment/Entity.h>
```
```c++
class Entity;
```
Entity is an integral type which stores the ID of an entity and allows you to compare entities to see if they have the same ID.

Most entity functions are available in coment::World, but may be added to this class at some point.
<h2>Example</h2>
```c++
coment::Entity entity = world.createEntity();
```
<h2>Public Functions</h2>
template parameters | prototype | description
--- | --- | ---
 | EntityId getId() | Returns the non-unique ID of the entity (they're reused)
 | EntityId getUniqueId() | Returns the unique ID of the entity
 | bool operator==(const Entity& other) const | Returns true if two entities are the same entity
 | bool operator==(const Entity& other) const | Returns true if two entities aren't the same entity