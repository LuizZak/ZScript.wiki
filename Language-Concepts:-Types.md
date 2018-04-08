# Types

ZScript is a typed language, meaning every value has a type associated with it, and that reflects in constructs that manipulate values: variables, constants, function parameters and function return values all have a type signature that describes their expected types. Type signatures are immutable (e.g. after creating a variable that contains integers, it cannot be changed to accept any type of value other than integers).

Types are checked when manipulating values, like assigning a variable or returning a value from a function, and any improper usage of types (say, assigning an integer when a string is expected) results in a compile-time error. This increases the confidence that the code will execute as expected, since you can be sure of the type something has from the type signature it exposes.

ZScript provides a few sets of basic types that can be used from the get-go:

#### Basic types

In ZScript, a basic type is any of the following types: ```int```, ```float```, ```bool```, ```string```, ```list```, ```object```, ```any```, ```void```, and a special ```callable``` type, and they can be used as a type for any required type signature (although with restrictions for ```void```, see in 'void' section bellow).

The next sections explain the types in depth.

##### Numeric types

ZScript understands two basic types of numbers: ```int```s and ```float```s.

```int``` is a 64-bit integer number (Equivalent to 'long' in C# or 'Int64' in Swift, for example).  
```float``` is a double precision floating point number (Equivalent to 'double' in C# or 'Double' in Swift, for example).

Numbers can be expressed as literals in the code, with integers defined with no decimal point, and floats with a decimal point:

```
10    // Literal integer value
10.0  // Literal floating-point value
```

Additionally, two syntaxes are available for creating hexadecimal and binary literal integer values:

```
0b110 // Literal binary integer values are specified by '0b' followed by a sequence of 0-1 digits
0xFFF // Literal hexadecimal integer values are specified by '0x' followed by a sequence of hex digits
```

Integers can be implicitly used in places that floats are expected, but not the other way around: Floats require casts to be converted to integers.

```csharp
// More about the syntax of variables is available in the next sections
var i:int   = 10; // Valid: Variable with type signature of 'int' receiving value of type 'int'
var f:float = i;  // Valid: Integer values can be implicitly assigned to variables of type float
i = f;            // Error: Cannot implicitly convert float type to int type
```

In order to perform the assignment `i = f`, a special construct called 'cast' is necessary:

```csharp
i = (int)f; // Valid: Floating point number is cast to an integer type
```

When casting a floating-point value to integer, the decimal places are lost, and the number is rounded down to the nearest integer.


##### Boolean type

ZScript provides a ```bool``` type for holding either of the two logical values `true` or `false`.

```csharp
var isSkyBlue:bool = true;
var canPigsFly:bool  = false;
var isThisValueFalse:bool = false; // Check out this sweet boolean paradox
```

Unlike in C/C++ (and like in C#, Swift or Java, for example), integers cannot be implicitly used in places a boolean is expected:

```csharp
var num:int = 10;
if(num) // Invalid: Condition contains an integer, but expects a boolean value.
...
```

Such cases require an operation that returns a boolean value to be made with the value:

```csharp
var num:int = 10;
if(num != 0) // Valid: Operator '!=' compares two operands for inequality and returns a true/false value
...
```

##### String type

Strings in ZScript are immutable sequences of characters that represent text. String literals can be created by wrapping text in either single or double quotes:

```csharp
"I'm a stringy-string type thingy!";
'Single quoted string';
```

Double quoted strings can use escape characters \n (newline feed), \r (carriage return) and \":

```csharp
"This is a haiku\nIt's snowing on mount fuji\nIsn't ZScript cool?";
```

The previous string internally represents the text:

```
This is a haiku
It's snowing on mount fuji
Isn't ZScript cool?
```
*(I lied about the haiku part, by the way)*

Single quoted strings ignore the \n, \r and \" escape characters, allowing only \' and \\ to be used:

```csharp
'I\'m another stringy-string type thingy!';
```

Strings can be concatenated by utilizing the '+' operator on two strings:

```csharp
"Hello, " + "World!"
```
Would result in:
```csharp
"Hello, World!"
```

Additionally, any value can be concatenated with a string:

```csharp
"Current year: " + 2015
```
Would result in:
```csharp
"Current year: 2015"
```

Single and double quoted string literals are simply two ways of representing a string, and can be used interchangeably:

```csharp
'Concatenate ' + "me";
```

Would result in the string:

```csharp
"Concatenate me"
```

Strings can be subscripted to fetch individual characters in the string:

```csharp
var bChar = "abc"[1]; // bChar now equals to char value 'b'
```
*Author note: The C#'s 'char' type has no equivalent type specified in ZScript yet, so there is no type checking of values returned by subscripting strings, meaning they will default to 'any'*

##### Lists

Lists represent typed, mutable collections of objects. List types are defined by enclosing a type of objects the list will contain within square brackets ('[' and ']'):

```csharp
[int]   // Type signature for list of integers
[float] // Type signature for list of floats
// List types can also contain list types in them:
[[int]] // Type signature for list of lists of integers
```
*Note: Lists map to C#'s `System.Collections.Generic.List<T>` underlying class, with `T` being the enclosing type. If the enclosing type is `any` or a callable type, `T` is `System.Object`.*

List literals can be created by wapping values in square brackets, separated by commas:

```csharp
var list:[int] = [0, 1, 2]; // List of integers containing values 0, 1 and 2
```

Values in a list can be accessed by subscription, that is, using square brackets around the list object, specifying the 0-based index of the value to fetch between the brackets:

```csharp
var list:[int] = [0, 1, 2];
var value:int = list[0];   // value now equals to 0
```

Lists are mutable, so values in a list can be changed with assignment operations:

```csharp
var list:[int] = [0, 1, 2];
list[0] = 1; // List now contains [1, 1, 2]
```

The count of items in a list can be accessed with the .Count member:

```csharp
var list:[int] = [0, 1, 2];
print(list.Count);
```

Prints
```csharp
3
```

##### Dictionaries

Dictionaries in ZScript are typed collections of values mapped by keys. When storing and retrieving values from a dictionary, a key must be specified which will uniquely identify that value in the dictionary.  
*Author's note: Currently, dictionaries map into a bare `System.Collections.Generic.Dictionary<TKey,TValue>` object*

A dictionary type is defined with a `[keyType: valueType]` syntax:

```csharp
var dict:[int: string]; // Dictionary of string values mapped by integers
```

Dictionary literals can be defined by specifying `key : value` entries separated by commas between square brackets ('[' and ']'), and values in a dictionary can be accessed with a subscript syntax (like lists):

```csharp
var dict:[int: string] = [2: "Steve", 3: "John"];

print(dict[2]);
print(dict[3]);
```
Prints:
```csharp
Steve
John
```

Empty dictionary literals can be specified with a lone colon between square brackets (`[:]`):

```csharp
var dict:[int: string] = [:];
```
*Note: When the type of an empty dictionary cannot be inferred, it defaults to `[any: any]`*

Dictionaries are mutable, and entries of a dictionary can be modified with an assignment to a subscripted key:

```csharp
var dict:[string: bool] = [:];

dict['entry1'] = true;
dict['entry2'] = false;
dict['entry1'] = true; // Assigning on the same key twice replaces the old value
```

Dictionaries, like arrays, are strongly typed, so trying to insert objects of different types into a dictionary or trying to subscript a dictionary with an invalid key type raises errors:

```csharp
var dict:[int: string];

dict[0] = 0;
// Invalid: Dictionary 'dict' expects values of type string

dict['sneakyString'] = '';
// Invalid: Dictionary 'dict' expects keys of type int 
```

Do note that trying to access a dictionary with a key that does not exists results in a runtime error.

To verify the existence of keys and values in a dictionary, use the `ContainsKey` and `ContainsValue` methods:

```csharp
var dict:[int: string] = [0: "apples", 1: "oranges"];

if(dict.ContainsKey(0))
  print(dict[0]);

if(dict.ContainsValue("pears"))
  print("Has pears!");
```

Prints:
```csharp
apples
```

##### Object type

Objects are another type of collections of items. Differently from lists and like dictionaries, the values are accessed by key, with the type of the key always being a string. The signature for an object is the 'object' type name.  
*Author's note: Currently, objects map into an encapsulated C#'s `System.Collections.Generic.Dictionary<string, object>` object*

Unlike dictionaries, values in objects are not typed, and any key can contain any type of value within it. The keys, however, must be a string type.  
*Note that although an entry can be specified without quotes (see bellow), it always resolves to a string internally.*

Object literals are defined by enclosing pairs of 'key : value' entries in curly brackets ('{' and '}'):

```csharp
// Creates an object with values 10 and 20, associated with keys entry1 and entry2, respectively
{ entry1: 10, entry2: 20 };
```

Objects differ from dictionaries because values in objects can be accessed either by subscription or by a member-like `.` access:

```csharp
var person:object = { name: "John Doe", age: 30 };

// Field access
var name = person.name;     // name now equals to "John Doe"

// Subscription; notice that the value between the brackets must be a string
var age = person["age"];    // age now equals to 30. Note that age is inferred an 'any' type from the operation, because objects always store 'any' values
```

Additionally, entry names in an object literal can be specified enclosed in a string

```csharp
var obj1:object = { "entry with spaces": 10 };


// Subscription; notice that the value between the brackets must be a string
var value = obj1["entry with spaces"];
```

Unlike with dictionaries, trying to access entries not present in an object will result in an optional value being returned, instead of a runtime error:

```csharp
var obj1:object = { existing: 10 };

var value1 = obj1.existing; // value1 now equals to 10
var value2 = obj1.unexisting; // 'unexisting' entry does not exists in the object, so null is returned; value2 now equals to an optional 'any' type
```

##### `any` type

ZScript is a typed language, but sometimes it is handy to make operations dynamically on values without having to worry about what the actual types of these values are. Since operations on values are checked on compile time, we need to use a special type signature to specify that the type is dynamic: that is the purpose of the `any` type.

`any` types are not checked in compilation time, and any operation can be performed on `any`-typed values:

```csharp
// Creates a function that takes two parameters of type 'any', and returns an 'any' type
func sum(num1: any, num2: any) : any
{
  return num1 + num2;
}

var value1:int   = sum(2, 2);     // value1 is now the integer number 2
var value2:float = sum(2.0, 2.0); // value2 is now the float number 2.0
```

Any place you can use a type name, you can use `any` to specify type indifference:

```csharp
var list:[any] = [0, "string", 1.0]; // Defines a variable containing list of assorted values
var num:int = list[0]; // The value at index 0 is converted at runtime to an integer
```

Careful has to be employed, though, because deliberate usage of `any` can lower the type safety of a program by enabling invalid operations to be performed at runtime:

```csharp
// Creates a function that takes two parameters of type 'any', and returns an 'any' type
func sum(num1: any, num2: any) : any
{
  return num1 + num2;
}

sum(true, true); // This causes a runtime error because boolean values cannot be summed, but the error is not catched at compile-time!
```

##### Mixing `any` and non-`any` in expressions

It's important to notice, though, that binary expressions cannot mix `any` and non-`any` types within them. In order to utilize `any`-typed values in these expressions, an explicit cast must be performed:

```csharp
var intValue:int = 5;
var anyValue:any = 6;

print(intValue + anyValue);      // Invalid: Cannot sum integer with 'any' values
print(intValue + (int)anyValue); // Valid!
```

Although you can assign `any` values to variables freely

```csharp
var intValue:int = 5;
var anyValue:any = 6;

intValue = anyValue; // Valid: value is implicitly cast to 'int'. Notice that if anyValue is not a valid integer, a runtime error is raised.
```

##### Void type

`void` is a special type that is used to mark function return values specifically. The only allowed place to use a void type is in function return type (more about functions is explained in the next sections). Trying to create value holders of type void, or assigning a void-typed value to any value holder is considered a compile-time error.

Void signals that a function does not return a value, and is used to avoid trying to perform invalid operations with functions, like assigning variables to the return of functions that do not return a value at all.


##### Callable type

Functions in ZScript are first-class, meaning they can be passed around as values that can be later called (i.e. they are a `callable` value). Still, ZScript is statically typed, so in order to statically analyse function calls to analyse parameter types and propagate the return values of these functions properly, a special type exists to describe the signature of a callable value: The Callable type

A callable type has a special syntax that defines traits about the basic type of the callable it describes: the argument list, and the return type of the callable.

An example of a callable signature that takes two integers and returns a float is as follows:

```csharp
// Everything before the '->' arrow is the argument list separated by comma, and the type after the arrow is the return type
(int,int -> float)
```

Notice that the callable type takes only types to describe the signature of the arguments and return type.

Other samples, with different callable types:

```csharp
// The arguments can be omitted to create a parameter-less callable like this:
(-> float)

// If the return value is omitted, void is assumed when used
(->)

// Variadic arguments (more about that in the Function section) are specified with '...' after the argument type
(bool, int...->int)
```

A callable type can be used in any place a normal type can:

```csharp
func larger(i1:int, i2:int) : bool
{
  return i1 > i2;
}

// Assignments of callable types are also type-checked: if the type signature of the variable
// and the type signature of the 'comp' function didn't match, an error would be raised here
var isFirstLarger:(int,int -> bool) = larger;

// Here, the function call is allowed because isFirstLarger has a callable type
var areEqual:bool = isFirstLarger(2, 3); // returns false, by the way
```

The same rules that apply to usage of function calls apply to callable values

```csharp
var someVoidFunc:(int->void) = ...;

var assign = someVoidFunc(); // Invalid: Callable 'someVoidFunc' returns void, which is not a valid type for a variable
```

### Tuples

Tuples are fixed anonymous structures that can be used to conveniently pass around multiple values as one structure.

Tuples are created by grouping values inside a parenthesis with a comma:

```csharp
var point = (5, 10); // Creates a tuple with two integer indexes
```

Tuple type signatures are created by grouping multiple types in parenthesis separated by commas, just like tuple values:

```csharp
var point:(int, int) = (0, 0);
```

Values in a tuple can be accessed by using a `.<index>` notation, where `<index>` is the index of the value to access:

```csharp
var point = (5, 10); // Creates a tuple with two integer indexes
print(point.0, point.1); // Prints the tuple indexes
```
Prints:
```
5 10
```

Tuple indexes can be labeled for better context when interacting with entries

```csharp
var name = (first: "John", last: "Doe");
print(name.first, name.last);
```
Prints:
```
John Doe
```

*Note: Tuples are strongly typed structures, and cannot have their field type changed once created*

Here, a sample of usage of tuples is showcased to allow multiple return values from a function

```csharp
func minMax(values:int...) : (min: int, max: int)?
{
  // No value to count
  if(((int)values.Count) == 0)
    return null;
  
  var min = values[0];
  var max = values[0];
  for(var i in values)
  {
    min = i < min ? i : min;
    max = i > max ? i : max;
  }
  return (min, max);
}

var result = minMax(0, 1, -5, 7);
print(result!.min);
print(result!.max);
```
Prints:
```
-5
7
```

Tuples compare value-wise, so when comparing tuples with the `==` operator, they compare each value for equality:

```csharp
var t1 = (0, 0);
var t2 = (0, 0);

print(t1 == t2); // Prints 'True'

t2 = (1, 0);

print(t1 == t2); // Prints 'False', the first index of the tuples no longer match
```

### Optionals

In ZScript, values cannot directly represent `null` to specify a lack of value, instead values that can be null need to be specified as an Optional type.

Optionals are created by appending a question mark `?` after a type specifier:

```csharp
var maybeInt:int? = null; // maybeInt is an optional integer type
var arrayMaybes:[float?] = [0.0, null]; // arrayMaybes is an array of optional float types
```
Any type can be made optional this way.

##### Unwrapping

Binary operations, function calls, field and array accesses cannot be directly executed on optionals; to perform operations on optional types, you need to `unwrap` the optional back into its primitive type. You can do this by appending `!` after an optional value;

```csharp
var n1:int? = 2;
var n2:int  = 3;

var n3 = n1! + n2; // The exclamation mark after n1 unwraps the optional and returns the containing value
```
***Note:*** *Be careful, though, as unwrapping an optional type that contains a null value during runtime results in an exception! To check whether a variable contains a null value, verify whether it equates it to null first (e.g. `if (n1 != null) { <n1 is not null...> }`)*

##### Null-conditional operations

Sometimes, it's desired to perform an operation on an optional value that can be ignored if the value contained within is null. In order to avoid long `if(value != null) { // do something... }` boilerplate, a special syntax is provided for dealing with optional resolving: Null-conditional operations.

```csharp
value?();     // Null-conditional direct function calling will call value if it's not null
value?.field; // Null-conditional field access will return the value of field if value is not null
value?[0];    // Null-conditional subscription will return the value on the list if value is not null
```

Null-conditionals provide a special syntax for function calls, field accesses and array accesses (or `subscription`) to values that are safely ignored if the underlying value is null

```csharp
// Define a simple chirping bird
class Bird {
  func chirp() {
    print("Tweet!");
  }
}

var birdie:Bird? = Bird(); // Optional bird value

birdie!.chirp(); // Unwrapping - it's dangerous to execute because null values result in runtime errors!
birdie?.chirp(); // Null-conditional - safely ignores if the value is null

birdie = null; // Let's nullify it and see what happens...
birdie?.chirp(); // No errors - the operation is null-conditional
```
Prints:
```
Tweet!
Tweet!
```

The last `chirp` call does not raises an error because of the special `?` operator used between the value and the function call.

Null-conditionals can be used to fetch values inside other values as well:

```csharp
var list:[int]? =  ...; // Create an optional list of integers
var n1:int? = list?[0]; // Fetch the first integer, if list is not null.
```

On the example above, the null-conditional in `list?[0]` returns an `int?`-typed value, because the operation may or may not succeed, depending on whether or not `list` contains a value.

*Note: Any operation that contains a null-conditional operator will return an optional type for the resulting type of the expression*