# microScript cheatsheet

>
> **/!\ Work in progress!**
>

This is a cheatsheet for microScript 2.0

## Comments
```javascript
// this is a line comment
x = 1 // this is a line end comment

/* This is
  a block
  comment
  */

// below is an inline comment
if /*true*/ false then doSomething() end
```

## Local Variables

```lua
f = function()
  local count = 0
  while count < 100
    (...)
  end
end // visibility of the local variable stops here, when the "block" where it was created ends
```

> Tip: use local variables for temporary values in functions

## Global Variables
```lua
score = 0
level = 1
```

## Object Variables
Variables, set during the course of an object method call, are made properties of the current object:
```lua
player = object
  position_x = 0
  position_y = 0
  setPosition = function(x,y)
    position_x = x // sets player.position_x
    position_y = y // sets player.position_y
  end
end
```

> This is shown above on a plain object, but also applies to class instances

> Global variables can still be changed from an object's method by using the prefix `global.`
>
> ```
> player = object
>   update = function()
>     global.score += 1
>   end
> end
> ```

## Numbers

```javascript
a = 1
b = 1.2
c = -4.5e-5    // = -4.5*10^(-5)
```

### Hexadecimal numbers
```javascript
h = 0x7FFF
```

```javascript
x += 1
y -= 2
z *= 3
w /= 2
t %= 10
h &= 0xFF
```

## Strings

```
first_letter = word.charAt(0)
first_character_code = word.charCodeAt(0)
A = String.fromCharCode(65)
```

## Lists

|||
|-|-|
|```list = []```|Empty list|
|```list.length```|Length of the list|
|```list.push( element )```|Adds the element to the end of the list|
|```list += element```|Same|
|```list.insert( element )```|Inserts an element at the beginning of the list|
|```list.insertAt( element, index)```|Inserts an element at the given index in the list|
|```list.indexOf( element )```|Returns the position of the element in the list else -1|
|```list.contains( element )```|Returns 1 when ```element``` is in the list else 0|
|```list.removeAt( index )```|Removes from the list the element at position ```index```|
|```list.removeElement( element )```|Removes from the list ```element```, if it can be found in the list|
|```list1.concat( list2 )```|Returns a new list obtained by appending list2 to list1|
|```list1 += list2```|Same|
|```list3 = list1 + list2```|```list3``` becomes the concatenation of list1 and list2|
|```list.sortList( func )```|sorts the list using the comparison function passed|

## Objects

### Accessing object properties

### Object methods / apply

## Classes

* Definition
* Inheritance
* Constructor
* Calling methods

## Functions


### Default argument values

```lua
display = function( text="placeholder text" )
  print(text)
end

display("My text")
display()
```

### Implicit returns

```lua
square = function(x) x*x end
```

### Invoke function

## Loops

### For loops

#### Number range
```lua
for i=1 to 10
  print(i)
end

for i=10 to 0 by -1
  print("countdown: "+i)
end


// Iterate over elements in a list

list = [1,2,3,4,5]
for element in list
  print(element)
end


// Iterate over properties of an object

obj = object
  x = 1
  y = 2
  z = 3
end

for prop in obj
  print(prop + " = " + obj[prop])
end
```

### While loops

```
count = 0
while count < 1000
  print(count)
  count += 1
end
```

## Conditional statements

```lua
if x == 1 then
  print("one")
elsif x == 2 then
  print("two")
elsif x > 2 then
  print("more")
else
  print("less than one")
end

// conditionals are expressions and also return a value

sign_x = if x >= 0 then "positive" else "negative" end
```


## Random

```lua
// random number in the rangle [0 .. 1]
random.next()

// random integer in the range [0 .. 99]
random.nextInt(100)

// reseed the random number generator
random.seed(1234)

// clone the random number generator
r = random.clone()

// reseeded clone of a random number generator
r = random.clone(1234)

// use the clone as the original random object
r.next()
```


## Schedule
```lua
after 5 seconds do
  backToMainMenu()
end

every 200 milliseconds do
  score += 100
end

do     // the code enclosed will be executed in a new separate thread
  for i=1 to 100000000
    doHeavyWork(i)
  end
end
```

## Threads
```lua
thread = every 1000 do print(counter += 1) end

thread.pause()

thread.resume()

thread.stop()
```

### List secondary threads
```lua
for t in system.threads
  t.pause()
end
```

### Predefined functions


||||||
|-|-|-|-|-|
|round( x )|sin( x )|sind( x )|sqrt( x )|min( x, y )|
|floor( x )|cos( x )|cosd( x )|log( x )|max( x, y )|
|ceil( x )|tan( x )|tand( x )|exp( x )|
|abs( x )|acos( x )|asind( x )|pow( x, y )|
||asin( x )|acosd( x )|
||atan( x )|atand( x )|
||atan2( y, x )|atan2d( y, x )|

### Predefined constants

|constant|value|
|-|-|
|`PI`|Number Pi|
|`true`|Predefined to `1`|
|`false`|Predefined to `0`|
