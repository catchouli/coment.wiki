The sample program available in the project on Github is a simple but inclusive demonstration of the features and usage of coment. The following is a tour of key features and usage.

The World is an object through which you can access the entirety of the entity system. This should usually be created once in your program and then reused, as one cannot share entities or systems between worlds.
```c++
coment::World world;
```
Next, we have entities. Entities are instances within the world, and do not have any data or code directly associated with them, being represented simply by IDs. As they are simply IDs, entities are generally passed by value. Entities cannot be created directly, and should be created through the world:
```c++
coment::Entity e = _world->createEntity();
```
In order to attribute properties to an entity, a Component must be created. Components should generally be storage structs or classes with no associated logic beyond construction. Component classes are usually declared by inheriting from the comment::Component class, but this is not necessary so any type can be used. Once seen by the library, this type will be tracked automatically. For example:
```c++
struct Position : public coment::Component
{
    float x, y;
};
```
The user can then add this to an entity, and then next update the entity will be refreshed so that any necessary systems get notified of the changes to which components it has.
```c++
Position* position = world.addComponent<Position>(entity);
position->x = 50;
position->y = 50;
```
Note that pointers to components may become invalidated when an entity is added, as their memory may be reallocated to make space for new entities. This is due to the fact that components are all stored in contiguous memory to improve cache hits, as well as making accessing a component from an entity an O(1) operation (hopefully.) I'm thinking of solving this problem in the future by replacing component pointers with smart pointers, but this is not currently a priority.

Instead, entities can be stored. The component can then be retrieved by:
```c++
Position* position = world.getComponent<Position>(entity);
```
You should be careful to make sure that the entity has not been deleted since you obtained it, though, as the system will throw an exception if you try to modify a dead entity. You can check if an entity is still alive by calling World::isAlive(Entity). If you really need to modify an entity's components, it should probably be inside a system.

In order to manipulate components, one should use systems. Systems are logic classes which contain a list of components which decide what entities it should manage. A system will process only entities with all of the components in this list. There are a number of virtual functions that can be overridden (registered, initialise, begin, end, added, removed, process, processEntities.) See [[EntitySystem|Class reference for coment::EntitySystem]] for more details. An example of a system:
```c++
class MovementSystem
    : public coment::EntityProcessingSystem
{
public:
    void registered()
    {
        registerComponent<Position>();
        registerComponent<Velocity>();
    }

    void process(coment::Entity e)
    {
        Position* position = _world->getComponent<Position>(e);
        Velocity* velocity = _world->getComponent<Velocity>(e);

        position->x += velocity->x * _world->getDelta();
        position->y += velocity->y * _world->getDelta();
    }
};
```
This system can then be registered through the world, and will then automatically handle entities with both a Position and a Velocity.
```c++
MovementSystem movementSystem;
world.addSystem(movementSystem);
```
In the main loop of your program, you must notify the world of the start of the loop so that it may deal with the deletions or refreshes of any entities. Then, give the world a delta time (the time since last frame) if you wish to use it in any systems (see system above.)
```c++
world.loopStart();
world.setDelta(timeElapsedSinceLastFrame);
```
The systems can then be told to update, either automatically:
```c++
world.update();
```
Or manually for each one, so that you may have control over the order in which they update (e.g. for rendering.)
```c++
movementSystem.update();
renderingSystem.update();
```
Be sure not to use both, or your systems may be updated more than once per iteration.

That should be all that's necessary in order to use the library, but there's one more feature I've used in the sample game (perhaps superfluously.) The library also supports Manager classes, which are classes of which a single entity exists in the world, and can be used to store state for the world, or worldwide logic.

These are mainly used internally for implementation, but custom managers can also be added by using the ManagerManager. These are implemented using the same template wizardry as components, which allows the library to track them by type.

For an example, see the class <a href="http://www.acunliffe.com/wp-content/uploads/2013/01/ResourceManager.cpp" target="_blank">ResourceManager</a>. The class is a simple, flexible resource manager which can be extended simply by providing an implementation of the loadResource function, which returns a pointer for the requested resource, which will then be automatically cached.

In order to add this manager to the world, one can:
```c++
ResourceManager resourceManager;
world.addManager(resourceManager);
```
And then access it again from the world by:
```c++
ResourceManager* rm = world.getManager<ResourceManager>();
```