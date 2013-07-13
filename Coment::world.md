<h2>Class Reference</h2>
```c++
#include <coment/World.h>
```
```c++
class World;
```
World is the central class of coment. It must be created in order to use the engine, and ties together all the systems, components, entities and managers.
<h2>Example</h2>
```c++
coment::World world;
```
<h2>Public Functions</h2>
template parameters | prototype | description
--- | --- | ---
 | World() | Constructor
 | ~World() | Destructor. Cleans up all memory allocated by the engine
template \<typename T\> | T* [[addManager|coment::World::addManager()]](T& manager) | Add a manager of type T (only one manager of each type can exist in the engine at once)
template \<typename T\> | void [[getManager|coment::World::getManager()]]() | Retrieves a manager from the [[ManagerManager|coment::ManagerManager]]
 | Entity | [[createEntity|coment::World::createEntity()]]() | Creates a new entity in the [[EntityManager|coment::EntityManager]]
template \<typename T\> | T* [[addComponent|coment::World::addComponent]](Entity e) | Creates a component of type T, adds it to the entity and returns a pointer to it
template \<typename T\> | T* [[addSystem|coment::World::addSystem]](T& system) | Adds a system to the World (one one system of each type can exist in the engine at once)
template \<typename T\> | T* [[getSystem|coment::World::getSystem]]() | Retrieves a system from the [[SystemManager|coment::SystemManager]]
template \<typename T\> | T* [[getComponent|coment::World::getComponent]](Entity e) | Retrieve an entity's component from the [[ComponentManager|coment::ComponentManager]]
template \<typename T\> | void [[removeComponent|coment::World::removeComponent]](Entity e) | Remove a component from an entity
 | void [[removeComponents|coment::World::removeComponents]](Entity e) | Remove all components from an entity
 | void [[loopStart|coment::World::loopStart]]() | Must be called at the start of each game loop to update refreshed and deleted entities
 | void [[setDelta|coment::World::setDelta]]() | Sets the time delta for this update (so your systems know how much time has elapsed)
 | void [[getDelta|coment::World::getDelta]]() | Gets the time delta for this update
 | void [[update|coment::World::update]]() | Updates all systems
 | void [[remove|coment::World::remove]](Entity e) | Queue an entity for removal next loopStart()
 | void [[refresh|coment::World::refresh]](Entity e) | Queue an entity to be refreshed next loopStart()