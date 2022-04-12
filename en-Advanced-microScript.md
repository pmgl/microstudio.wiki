# Advanced microScript


## Prototypes for the core types

microScript 2.0 introduces the `Object`, `List`, `String`, `Number` and `Function` prototypes. Such prototypes are collections of functions that you can define and then use on values of their corresponding types.

Example: we will create a function which, when applied to a string, returns the same string with the first letter capitalized:

```lua
String.capitalized = function()
  if this.length > 0 then
    this[0].toUpperCase() + this.substring(1)
  else
    ""
  end
end
```

> Note that in the course of the defined function, `this` refers to the string instance which the function is called on.

We can then use the function on any string value like this:
```lua
lastname = "doe".capitalized()
firstname = "john"
firstname = firstname.capitalized()
city = "paris"
print( firstname + " " + lastname + " " + city.capitalized() )
```
Note that string values are always constants. Any function that looks like transforming a string does not change the original string value,
it just returns a new string value holding the transformed string.

Another example:
```lua
List.modulo = function(mod)
  local result = []
  for i=0 to this.length-1 by mod
    result += this[i]
  end
  result
end
```

Once this is defined, you can call the function `modulo` on lists, which will return a subset of the elements in the list:

```lua
[1,2,3,4,5,6,7,8].modulo(2)
[1,3,5,7]
```


## Operator overloading

### For classes

When creating classes, you can define how the microScript operators `+ - * / % | &` should be applied to object instances of your class.

```lua
Vector3 = class
  constructor = function(x,y,z)
    this.x = x
    this.y = y
    this.z = z
  end
  
  "+" = function(a,b)
    new Vector3( a.x+b.x, a.y+b.y, a.z+b.z )
  end
end
```

> 

### For core types

```lua
String."*" = function(a,b)
  local result = a
  for i = 2 to b by 1
    result += a
  end
  result
end
```

## Manipulating classes / prototypes


