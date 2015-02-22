#### This part is still under construction

# Classes

In ZScript, it is possible to program in an [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming) manner by creating and manipulating classes.

Bellow is an example of a class implemented in ZScript

```csharp
class FriendlyClass
{
  var name:string;

  func FriendlyClass(n:string)
  {
    name = n;
  }
  
  func sayHello()
  {
    print("Hello, " + name + "!");
  }
}

...
var friendly = FriendlyClass(); // Note there's no 'new' before calling the constructor
friendly.sayHello();
```

Classes are defined with the following syntax:

```csharp
class <classname> [: <baseClass>]
{
    // Class contents...
}
```