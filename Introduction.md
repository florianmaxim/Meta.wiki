Meta's architecture is defined by it's clear hierarchy and the possibility of
**recursive constructing**. Whenever you instantiate an object it goes all the way
through the necessary parent elements and creates them if do not exist yet.
Passing a true flag as a last parameter prevent Meta from doing so and returns
an instance of the object itself. 

To create a simple Cube, all you need in Meta is this:

[Example 1]
```javascript
new Cube()
```

What it actually returns is this:

[Example 2]
```javascript
new Space({

 mattter: new Matter({

   graphics: new Graphics({

      geometry: new Cube({}, true),

      physics: new Physics({}, true),

      existence: new Existence({}, true)

   }, true)

 }, true) 
 
})
```

According to the principle of recursive constructing what _Example 1_ actually pass itself so a new instance of Graphics, which passes itself to a new instance of Matter, which passes itself to a new instance of Space.
Simple as that. 

So, this would also be equivalent to _Example 2_:

[Example 3]:
```javascript
new Matter({

   graphics: new Graphics({

      geometry: new Cube({}, true),

      physics: new Physics({}, true),

      existence: new Existence({}, true)

   })
```

As well as this:

[Example 4]:
```javascript
new Matter({

   graphics: new Graphics({

      geometry: new Cube({}, true),

      physics: new Physics({}, true),

      existence: new Existence({}, true)

   }, true)

})
```
As well as:

[Example 5]:
```javascript
new Graphics({

      geometry: new Cube({}, true),

      physics: new Physics({}, true),

      existence: new Existence({}, true)

})
```
And finally:

[Example 6]:
```javascript
new Cube();
```

Welcome to space!

