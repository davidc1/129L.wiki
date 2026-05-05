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
The `_` denotes a private function. One underscore doesn't actually make the function truly private (you can still call it externally). Two underscores are a bit more secure, but note that you can still call this function from outside the class with `_ClassName__update()`.


A special function, `__repr__`, allows you to decide how to print information for the object:

```
    def __repr__(self):
        return "particle propertyA: ",self.propertyA
```

And this can be called via `print(OBJECT)`. E.g.

```
o = A(pA,pB)
print(o)
```