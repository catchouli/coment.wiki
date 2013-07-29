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
 | World() | Constructor
 | ~World() | Destructor. Cleans up all memory allocated by the engine
 | void [[loopStart|coment::World::loopStart]]() | Must be called at the start of each game loop to update refreshed and deleted entities
 | void [[setDelta|coment::World::setDelta]]() | Sets the time delta for this update (so your systems know how much time has elapsed)
 | void [[getDelta|coment::World::getDelta]]() | Gets the time delta for this update
 | void [[update|coment::World::update]]() | Updates all systems

<h3>Entity functions</h3>
template parameters | prototype | description
--- | --- | ---
 | Entity [[createEntity|coment::World::createEntity]]() | Creates a new entity
 | bool [[isAlive|coment::World::isAlive]](const Entity& e) | Check if this entity is still alive
 | void [[remove|coment::World::remove]](const Entity& e) | Queue an entity for removal next loopStart()
 | void [[refresh|coment::World::refresh]](const Entity& e) | Queue an entity to be refreshed next loopStart() (it is no longer necessary to manually call this)

<h3>Component functions</h3>
template parameters | prototype | description
--- | --- | ---
typename T | T* [[addComponent|coment::World::addComponent]](const Entity& e) | Creates a component of type T, adds it to the entity and returns a pointer to it (Warning: this pointer may not be valid after this update, or after adding an entity)
typename T | T* [[getComponent|coment::World::getComponent]](const Entity& e) | Retrieve an entity's component (Warning: this pointer may not be valid after this update, or after adding an entity)
typename T | void [[removeComponent|coment::World::removeComponent]](const Entity& e) | Remove a component from an entity
 | void [[removeComponents|coment::World::removeComponents]](const Entity& e) | Remove all components from an entity

<h3>System functions</h3>
template parameters | prototype | description
--- | --- | ---
typename T | T* [[registerSystem|coment::World::registerSystem]](T& system) | Register a system to the World (one one system of each type can exist in the engine at once)
typename T | T* [[getSystem|coment::World::getSystem]]() | Retrieves a system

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