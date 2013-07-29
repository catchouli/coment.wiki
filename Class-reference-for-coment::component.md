<h2>Header</h2>
```c++
#include <coment/Component.h>
```
```c++
struct Component;
```
Component is an empty tag class which was previously required to be inherited from when creating component structs/classes. For convenience, this is no technically longer required, as any class can now be added as a component.

<h2>Example</h2>
```c++
struct Position
    : public coment::Component
{
    int x, y;
};
```