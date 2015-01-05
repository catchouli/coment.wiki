<h2>Header</h2>
```c++
#include <coment/World.h>
```
```c++
class World;
```
World is coment's main public interface. Although the managers in which the underlying implementations of the following functions are available by calling getManager(), a requirement to do this usually indicates a flaw in coment.

<h2>Example</h2>
```c++
coment::World world;
```
<h2>Public functions</h2>
<h3>World functions</h3>
template parameters | prototype | description
--- | --- | ---
 | void [[update|coment::World::update]]() | Updates all systems

<h3>Entity functions</h3>
template parameters | prototype | description
--- | --- | ---
 | Entity [[createEntity|coment::World::createEntity]]() | Creates a new entity
 | bool [[isAlive|coment::World::isLiving]](const Entity& e) | Check if this entity is still alive

<h3>System functions</h3>
template parameters | prototype | description
--- | --- | ---
typename T, typename... Args | T* [[addSystem|coment::World::addSystem<T>]](Args... args) | Add a system to the World (one of system of each type can exist in the engine at once) and initialise it with args...
typename T | T* [[getSystem|coment::World::getSystem<T>]]() | Retrieves a system
typename T | T* [[removeSystem|coment::World::removeSystem<T>]]() | Removes a system

<h3>Manager functions</h3>
template parameters | prototype | description
--- | --- | ---
typename T, typename... Args | T* [[addManager|coment::World::addManager<T>]](Args... args) | Add a manager to the World (one of manager of each type can exist in the engine at once) and initialise it with args...
typename T | T* [[getManager|coment::World::getManager<T>]]() | Retrieves a manager
typename T | T* [[removeManager|coment::World::removeManager<T>]]() | Removes a manager