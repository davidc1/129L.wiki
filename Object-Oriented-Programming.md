Classes are more complex structures that are defined through an initializer and a series of functions that describe how each instantiation of the class (an object) can be used / behave.

A class requires an initializer to instantiate ("create") the new object.
```
class A:
    def __init__(self, propertyA=0, propertyB="B"):
        self.propertyA = propertyA
        self.propertyB = propertyB
```

Functions within the class can then be used to update the properties of the object or have it "interact" with the outside world.

```
    def Update(self,propertyA):
        self.propertyA = propertyA
```

Private functions are a useful concept: these are meant to be functions used internally within the class, but that external users who actually create the object should not need. In python, "private" functions are more a convention than actually enforced.

```
    def update(self,x):
        ....

    def _update(self,x):
        ....

    def __update(self,x):
        ....
```
The `_` denotes a private function. One underscore 


A special function, 