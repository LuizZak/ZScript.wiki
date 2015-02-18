# Closures

Closures are special language constructs that can be used to define quick in-lined callable function that capture the context of the function they are being executed on. Closures, like functions, can be passed around as a value and have a callable type signature.

In short, a closure functions exactly like a function, with the added bonus of capturing the local variables of the function it was created in.

Closure sample:

```csharp
// Function that returns a callable closure that multiplies values provided by a set amount
func createMultiplier(amount:int) : (int->int) // Define a callable return type
{
  return (i:int) : int => { return i * amount; }
}

var mult5 = createMultiplier(5);

// Multiply some values
print(mult5(2));
print(mult5(3));
print(mult5(4));
```

Prints
```
10
15
20
```


#### Definition

Closures are defined by the following syntax:

`( <parameter list> ) : <return type> => { statements }`

##### Parameters

The part containing the parameter list and return type have the same semantics of a normal function definition, meaning you can define multiple parameters, optional parameters and variadic parameters:

```csharp
// Parameterless closure
() : void => { print("I'm empty!"); }();

// Multiple-parametered closure
(n1:int, n2:int) : void => { print(n1 + n2); }(1, 2);

// Default parametered closure. Notice how the type of 'i' was omitted: it was inferred the type of 'int' because of its default value 
(i = 0) : void => { print("Value: " + i); }();

// Variadic-parametered closure
(items:int...) : void => {
  print("List size: " + items.Count);
  
  for(var i:int = 0; i < items.Count; i++)
  {
    print("Item " + (i + 1) + ": " + items[i]);
  }
}(0, 1);
```
*Note: You can call a closure immediately after defining it by appending a pair of parenthesis with matching arguments after its closing curly bracket (`}`)*

##### Parenthesis optionality

If the closure has a single parameter, the parenthesis around the parameter can be omitted:

```csharp
var printUpper = str:string => { print(str.ToUpper()); };
```
*Note: The curly brackets enclosing the body are always required*


##### Return type

Closures, having a callable type signature, can specify a return value on its definition. This is done with the `: <type>` bit, which is passed after the parameter list:

```csharp
() : int => { return 0; };
```
*Note: Just like functions, closures have their return type checked, and the same errors that apply to a function apply to a closure.*

And just like in a function, the return type can be omitted, assuming a void closure:

```csharp
// Spooky empty closure; What could have caused the rushed departure of the statements that once lived inside? Maybe we will never know... *spooky lightnings*
() => { }
```

## Local Variables Capturing

Closures are special in relation to normal functions because they can capture variables and use them as if they where local variables of the closure itself. This allows closures to maintain the state they where last executed on intact.

An example of closure capturing was displayed on the first sample in this file, but lets revisit it and inspect what is going on:

```csharp
func createMultiplier(amount:int) : (int->int)
{
  return (i:int) : int => { return i * amount; }
}
```

Notice the returned closure: it references the `amount` parameter, which was specified in the function it is on!

The variables captured are specific for each time the function containing the function is called, that is, by creating multiple closures with multiple calls of createMultiplier(), each closure will reference a different `amount` value:

```csharp
...

var mult5 = createMultiplier(5);
var mult7 = createMultiplier(5);

print(mult5(2));
print(mult7(2));
```

Prints
```csharp
10
14
```


Note that the values inside the closure do not reference a copy of the value, but the value itself. That means that if a closure modifies a captured value inside, it modifies the original value instead:

```csharp
var i = 0;
var increment = () => { i++; } // Increments the 'i' variable by one each time this closure is called

print(i);
increment();
print(i);
```

Prints
```
0
1
```

##### Nested Closures

Closures can be nested inside other closures, capturing variables in a nested manner, and they all ultimately capture the running function's locals.

This can allow for some interesting behaviors:

```csharp
var createMultiplier = (operand1:int):(int->int) => {
  return (operand2:int):int => {
    return operand1 * operand2;
  };
};

var mult1 = createMultiplier(2);
var mult2 = createMultiplier(3);

print(mult2(3));
print(mult2(3));
```

Prints:
```
6
9
```