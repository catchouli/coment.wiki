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
typename T | T* [[addSystem|coment::World::addSystem<T>]](args...) | Add a system to the World (one of system of each type can exist in the engine at once) and initiailise it with args...
typename T | T* [[getSystem|coment::World::getSystem<T>]]() | Retrieves a system
typename T | T* [[removeSystem|coment::World::getSystem<T>]]() | Retrieves a system

<h3>Manager functions</h3>
template parameters | prototype | description
--- | --- | ---
typename T | T* [[registerManager|coment::World::registerManager]](T& manager) | Register manager of type T (only one manager of each type can exist in the engine at once)
typename T | void [[getManager|coment::World::getManager]]() | Retrieves a manager

<h3>Tag functions</h3>
template parameters | prototype | description
--- | --- | ---
 | void [[setTag|coment::World::setTag]](const Entity& e, std::string tag) | Set an entity's tag. An entity's default tag is \"\"
 | std::string [[getTag|coment::World::getTag]](const Entity& e) | Get the tag of an entity
 | const std::vector<Entity>& getEntitiesByTag(std::string tag) | Get the entities with a tag

<h3>Group functions</h3>
template parameters | prototype | description
--- | --- | ---
 | void [[addGroup|coment::World::addGroup]](const Entity& e, std::string group) | Add a group to an entity
 | void [[removeGroup|coment::World::removeGroup]](const Entity& e, std::string group) | Remove a group from an entity
 | const std::vector\<std::string\>& [[getGroups|coment::World::getGroups]](const Entity& e) | Get the groups of an entity
 | const std::vector<Entity>& [[getEntitiesByGroup|coment::World::getEntitiesByGroup]](std::string group) | Get the entities in a group

<h3>Variable functions</h3>
template parameters | prototype | description
--- | --- | ---
template <typename T> | void [[setValue|coment::world::setValue]](std::string name, const T& value) | Set the value of name to value (these are stored per type so you can have different types with the same names)
template <typename T> | void [[getValue|coment::World::getValue]](std::string name) | Retrieve a value set by setValue